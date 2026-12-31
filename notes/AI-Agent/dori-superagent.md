# Dori: 메시지 전달, Dori mode, 메신저 연동

> 작성일: 2027-01-01
> 키워드: dori, dori-superagent, herdr, omo, harness, lane, inbox, at-most-once, at-least-once, outbox, WAL, sendVerified, persistent monitor, INBOUND, long polling, offset, backoff

## 배경

`sisyphuslabs/dori-superagent`를 봤다 (커밋 `d97d3e6`~`c529361`).
Dori는 Slack, Discord, Telegram에 사는 "24시간 엔지니어 봇"이다. 스레드에 일을 주면 일마다 코딩 에이전트(omo) 세션을 하나씩 열고, 끝났다는 증거(머지된 PR, 닫힌 이슈 등)가 확인되어야 보고한다.

저장소는 두 덩어리다.
- **harness** (`src/`): lead, duty loop, hourly loop, lane, 머지 게이트로 된 기계실. herdr(터미널 세션 런타임) 위에서 돈다.
- **Dori mode** (`skills/dori-mode/`): 사람이 대화하는 봇. 스킬(`SKILL.md`)과 별도 `dori` CLI로 되어 있다.

출발한 질문:
- 에이전트 세션에 메시지를 "보낸다"는 게 실제로 뭔가? 실패하면 어떻게 하나?
- Discord 같은 메신저 메시지는 그 경로로 들어오나?
- Dori mode는 harness를 쓰나, CLI만으로 도나?

done/머지 게이트, hourly loop, duty loop는 이번에 보지 않았다.

## 내용

### 1. 에이전트에게 메시지 보내기 = 터미널에 치기

에이전트는 herdr pane(터미널)에서 돈다. 메시지를 보낸다는 건 결국 그 pane에 글자를 치고 Enter를 누르는 것이다. 그래서 위험이 셋이다.

- 일하는 중인 에이전트에게 치면 작업을 방해한다.
- 에이전트가 죽고 쉘만 남은 pane에 치면 텍스트가 **명령어로 실행**된다.
- 전송이 중간에 실패하면 들어갔는지 모른다. 다시 보내면 **두 번 전달**된다.

**Enter는 어떻게 누르나**: computer use가 아니라 herdr CLI 명령이다 (`runtime/herdr/deliver.ts`).

```ts
cli.call(["agent", "prompt", paneId, text])     // 고수준 API
cli.call(["pane", "send-text", paneId, text])   // 텍스트 타이핑
cli.call(["pane", "send-keys", paneId, "enter"]) // Enter
```

- herdr는 tmux 같은 터미널 멀티플렉서라 pane의 PTY(가상 터미널)를 쥐고 있다. `send-keys`/`send-text`는 그 PTY 입력에 바이트를 직접 쓴다. `tmux send-keys`와 같다. 화면이 없어도 된다.
- 먼저 `agent prompt`를 시도한다. herdr가 직접 띄운 에이전트가 아니면 `agent_not_ready`로 거부되고, 그때 직접 타이핑으로 폴백한다.
- 폴백할 때: 치기 직전에 쉘이 앞에 있는지 다시 확인 → 한 줄로 만들어 `send-text` (여러 줄 붙여넣기는 뒤의 Enter를 먹는다) → 400ms 대기 (bracketed paste가 끝나기 전 Enter는 제출로 안 읽힌다) → Enter 최대 3번.

### 2. harness의 inbox: 세션마다 JSONL 큐 파일

- `~/.dori/inbox/w1_p3.jsonl`, 한 줄에 메시지 하나 `{at, from, text, attempt?}`. inbox는 이름이고 queue는 성격이다. 같은 것이다.
- **메모리가 아니라 파일**이다. 상주 서버가 없고 `dori send`, duty loop의 tick 등이 각자 짧은 프로세스라, 공유할 곳이 디스크뿐이다. 그래서 파일 락(`inbox-lock.ts`)이 필요하다. 재시작해도 큐가 남는다. 런타임 의존성은 Bun 하나.

| 상태 (`attempt.state`) | 의미 |
|---|---|
| 없음 → **queued** | 아직 안 보냄 |
| **typed** | 텍스트는 입력창에 들어갔고 Enter만 실패 |
| **ambiguous** → 목록에서 **held** | 들어갔는지 모름. 자동 재전송 안 함 |

**흐름** (`inbox.ts`)
1. `send()`는 무조건 먼저 큐에 적고(enqueue) 바로 flush를 시도한다.
2. `flushInbox`: 세션별 파일 락을 잡는다 (`wx`로 파일 생성, 같은 호스트면 락 주인 pid가 살아 있는지로 stale 판단). 락을 잡은 뒤 큐를 다시 읽는다.
3. pane 상태를 probe: `gone`이면 거부하고 메시지는 남김, `shell`이면 아무것도 안 침, `idle`/`done`이 아니면 그대로 둠 (나중에 duty loop가 다시 flush).
4. 보낼 수 있으면 쌓인 메시지를 한 덩어리로 묶어 보낸다 ("N messages arrived while you were busy: (1) ... (2) ...").
5. 끝나면 큐에서 지운다. 인덱스가 아니라 `(at, from, text)`로 찾는다. 보내는 사이 새 메시지가 append될 수 있어서다.

**애매한 실패 처리**
- **typed**: 다음 flush 때 Enter만 누르고 텍스트는 다시 안 친다. 단 처음 쳐 넣은 에이전트와 같은지(이름, foreground pgid) 확인하고, 바뀌었으면 held로 내린다.
- **ambiguous**: held로 두고 절대 자동 재전송하지 않는다. lead에게 `[DELIVERY-AMBIGUOUS <pane>]`를 한 번 보내고 사람이 정리한다.
  - `dori inbox ack`: 도착했다 → 지움
  - `dori inbox resend`: 안 갔다 → 다시 queued
  - `dori inbox drop`: 오래돼서 보내면 안 되는 queued 메시지를 버림 (held, typed는 못 버림)
- 그 알림 자체가 애매하게 실패해도 `from=dori-delivery`는 다시 알리지 않는다. 알림 무한 루프 방지.

**typed와 ambiguous를 다르게 다루는 이유**
- 처음엔 "ambiguous는 수행됐을 수도 있고 typed는 확실히 안 됐으니까"라고 생각했다. 맞는데, 더 정확한 기준은 **다음 동작이 안전하게 하나로 정해지는가**다.
- typed: 텍스트가 입력창에 있는 건 확실하고 에이전트는 아직 안 받았다. Enter를 다시 눌러도 이미 눌렸다면 빈 입력창에 들어갈 뿐이라 거의 무해하다. 텍스트를 다시 치면 확실히 중복된다. 그래서 멱등에 가까운 동작(Enter)만 재시도한다.
- ambiguous: 다시 보내면 중복, 안 보내면 유실. 안전한 다음 동작이 없으니 사람에게 넘긴다.
- 결제 API 타임아웃과 같다. 결과를 모르는데 재시도하면 이중 결제가 난다.

### 3. outbox 패턴과 WAL

둘 다 같은 발상이다. **바깥에 무언가를 하기 전에, 하려는 일을 먼저 디스크에 적는다.** 중간에 죽어도 기록을 보고 이어서 한다.

- **WAL (Write-Ahead Log)**: DB가 데이터 파일을 바꾸기 전에 "이렇게 바꿀 거다"라는 로그를 먼저 append하고 디스크에 확정한다. 쓰다가 전원이 나가도 로그를 재생해서 복구한다.
- **Outbox 패턴**: 주문 저장과 "주문 생성됨" Kafka 전송을 따로 하면 하나만 성공할 수 있다. 그래서 같은 DB 트랜잭션에 `outbox` 테이블로 "보낼 메시지"를 넣고, 별도 relay가 읽어서 Kafka로 보낸다. "보낼 것"을 먼저 내구성 있게 기록하고, 전송은 나중에 따로 재시도할 수 있게 분리하는 것이다.
- **Dori에 대응**: `send()`가 inbox 파일에 먼저 적는 것 = outbox에 쓰기. `flushInbox`/duty loop가 pane에 치는 것 = relay가 보내기.
- **차이**: 보통 outbox는 at-least-once이고 받는 쪽이 멱등하게 처리한다. Dori는 받는 쪽이 LLM이라 같은 지시를 두 번 받으면 두 번 일한다. 받는 쪽 멱등성을 기대할 수 없으니 애매한 건 held로 막는다 (at-most-once + 사람의 reconcile).

### 4. 메신저 메시지는 inbox로 가지 않는다

길이 둘로 나뉜다.
- **inbox(queue)**: harness 안에서 세션끼리 주고받는 내부 메시지 (lead → lane 지시, duty loop → lane nudge, lane → lead 보고).
- **메신저 메시지**: Dori mode 경로. **monitor**로 들어온다.

```
Discord/Slack/Telegram
   → inbound 폴러가 stdout에 INBOUND 줄 출력
   → omo persistent monitor가 ^INBOUND 필터로 Dori 세션을 깨움
   → Dori가 직접 답하거나 lane을 띄움
```

- Slack: `dori inbound slack --loop 1`, Telegram: `dori inbound telegram`.
- Discord: 이 저장소에 inbound가 없다. agent-messenger 같은 메신저 도구의 watch 명령을 쓴다.
- Telegram inbound는 at-least-once(줄을 찍은 뒤에 offset 저장, 중복은 update id로 알아봄)인데 pane 전달은 at-most-once다. 내 해석: INBOUND 줄은 id로 중복을 거를 수 있지만, 터미널 입력창에 친 텍스트는 id가 없어서 거를 수 없다.

### 5. Dori mode는 harness 없이 돈다. 단 런타임 계층은 공유한다

Dori mode는 `SKILL.md`와 `skills/dori-mode/scripts`의 `dori` CLI만으로 동작한다. harness의 lead/duty/hourly 구조는 안 쓴다.

| 역할 | harness (`src/`) | Dori mode |
|---|---|---|
| 사용자와 말하는 세션 | lead pane | Dori 에이전트 자신 |
| 메시지 전달 | inbox 큐 + duty loop flush | `sendVerified`로 바로, 큐 없음 |
| 감시 (nudge, 죽은 pane) | duty loop 프로세스 | 에이전트가 띄운 persistent monitor들 |
| done 판정 | `ready --evidence`, 리뷰 영수증, 머지 게이트 | `claim-done`, 5분 반박 창, `Done =` 신호 |
| 작업 기록 | backlog + hourly loop | worklog |

harness에서 별도 프로세스(loop)가 하던 일을 Dori mode는 에이전트가 monitor를 걸어서 한다. 그래서 스킬 하나 읽히면 Dori가 된다.

다만 README의 "harness imports nothing from it"은 한쪽 방향만 말한 것이다. Dori mode CLI는 `src/runtime/`을 직접 import한다.

```ts
// skills/dori-mode/scripts/src/sessions.ts
import type { Runtimes } from "../../../../src/runtime/registry.ts";
```

```
src/runtime/  (herdr/hc 추상화: probe, deliver, submitTyped)  ← 공용 기반
   ├── src/ 나머지       = harness (inbox, duty, loop, gate)
   └── skills/dori-mode = Dori mode CLI (registry, done-flow, messenger)
```

그래서 설치 스크립트가 저장소 전체를 `~/.dori/src`에 clone한다. 두 CLI 모두 이름이 `dori`라 기계 하나에 하나만 설치하라고 한다.

**Dori mode의 `sendVerified`** (`sessions.ts`)
1. 텍스트에 백틱이나 `$(`가 있으면 거부.
2. 상태 조회. 살아 있는 에이전트가 아니거나 조회 실패면 `failed`, 안 보냄.
3. 런타임 `deliver`로 한 번만 보냄 (harness와 같은 코드).
4. 0.7초 간격 6번 상태를 봐서 `idle` → `working`으로 바뀌면 `delivered`.
5. 이미 `working`이던 세션이나 ambiguous는 `unconfirmed`. 다시 안 보내고 호출한 에이전트가 판단.

harness는 코드(상태 기계)가 많이 책임지고, Dori mode는 LLM 에이전트의 판단에 더 많이 맡긴다. 둘 다 절대 두 번 보내지 않는다.

### 6. SKILL.md: 에이전트에게 주는 운영 계약서

- **셋업, 온보딩**: 이름을 정하고(ShipDori, WorkDori처럼 여러 개 가능), 메신저 봇을 만들고, 인바운드 monitor를 건다. 온보딩은 도구마다 따로 허락받고 읽기 전용, 결과는 메모리에 기록.
- **라우팅**: 질문, 상태 확인, 작은 수정은 직접. PR이 되는 코드나 긴 작업은 lane. `dori can-launch`가 HOLD면 열지 않고 이유를 알림.
- **goal은 요청을 따라감**: 요청마다 `Done =` 조건이 있는 goal 하나. 요청이 없으면 goal 없이 쉰다. "항상 대기" goal은 끝날 수 없어 금지. 깨우는 건 인바운드 monitor.
- **인바운드**: 오너 메시지만 지시. 인용, 전달된 글은 읽을 내용일 뿐 (prompt injection 방어). eyes 리액션, 1분 안에 답, 진행 중이면 15분마다.
- **글쓰기**: 이모지 금지, 오너 말투에 맞춤, 여러 부분은 짧은 메시지 여러 개, 바뀌는 상태는 한 메시지를 수정.
- **lane**: `dori launch`가 brief 끝에 footer(key, 스레드, `Done =`, 보고 방법)를 붙인다. registry가 진실의 원천. done은 주장이고 5분 안에 반박이 없으면 자동으로 닫힌다 (push 안 한 작업이 있거나 Done 신호가 실패하면 not-done).
- **고정 규칙**: 메시지는 argv로, 파괴적 동작은 재시도로 감싸지 않음, 돈 드는 일은 허락, 재시작이나 압축 후에는 기억이 아니라 `dori boot`와 worklog를 먼저 읽음.
- worklog는 WAL과 같은 발상이다. 요청이 오는 순간 기록하고 계획이 바뀔 때마다 `next`를 남긴다. LLM의 기억을 믿지 않는 설계.

### 7. Dori mode CLI 구성

`cli.ts`는 얇은 디스패처다. 설정을 읽고 `deps = { run, clock, registry, config }`를 만들어 그룹별 핸들러 테이블로 넘긴다. `run`과 `clock`을 주입받아 테스트는 가짜 herdr, git, gh, 시계로 돈다. `dori catalog <command>`는 명령 하나의 사용법만 보여 준다 (에이전트 컨텍스트 절약).

| 그룹 | 명령 |
|---|---|
| lane 생명주기 (`cli-lanes.ts`) | `launch`, `adopt`, `attach`, `claim-done`, `object-done`, `close`, `pause`/`resume` |
| 기록 (`cli-journal.ts`) | `report`(lane 진행 보고), `checkpoint(s)`(끝낸 단계와 외부 효과를 한 번만 기록, 같은 step 다른 내용은 거부 = 멱등 키), `worklog`(오너 요청 장부), `lesson`(repo별 규칙, launch가 brief 위에 붙임) |
| 운영, 감시 (`cli-ops.ts`) | `watch`(30초마다 `LANE_*`, 5분 지난 claim 정산), `freshness`, `dead-panes`, `guard`, `sync`, `boot`, `can-launch`, `heavy`, `verify-pr` |
| 메신저 (`cli-messenger.ts`) | `send`, `presence`, `inbound`, `transcribe` |
| memory (`cli-memory.ts`) | 대화 목적지별 메모. stage → 확정 흐름 |

사람보다 에이전트가 부르는 도구라 출력이 기계용이다.
- 오래 도는 명령은 줄 단위 이벤트를 stdout에 찍는다 (`INBOUND`, `LANE_*`, `DEAD_PANE`). 에이전트는 monitor 필터로 구독한다. harness의 duty loop를 "CLI가 이벤트를 찍고 에이전트가 구독한다"로 바꾼 셈.
- 짧은 명령은 exit code가 신호다 (`can-launch` 4, `pause` 3).
- 루프는 공통 `every(minutes, tick)`. tick이 실패해도 `WARN` 한 줄만 찍고 계속 돈다.

```
INBOUND → worklog add → can-launch → launch
  lane: report / checkpoint → claim-done
  watch: 5분 후 Done 신호 검증 → close 또는 not-done
  Dori: send로 스레드에 결과 → worklog close
```

### 8. 메신저 연동

플랫폼 클래스(`Slack`, `Discord`, `Telegram`)는 HTTP 함수와 시계를 생성자로 주입받는다. SDK 없이 REST API를 `fetch`로 직접 부른다.

**공통 HTTP** (`http.ts`)
- `withBackoff`: 429와 5xx를 최대 5번 재시도. 서버가 준 대기 시간(`Retry-After` 헤더, body의 `retry_after`) 우선, 없으면 1초부터 두 배씩 최대 60초.
- `guardText`: `$(`가 있으면 거부. 메시지는 데이터지 쉘 문자열이 아니다.

**보내기** (`dori send`)
- `--edit`으로 제자리 수정, `--thread`로 스레드 답장.
- 빈 플래그(`--thread "$UNSET"`)는 거부. 안 그러면 채널 최상단에 새 글이 올라간다.
- Telegram id는 양의 정수만. `NaN`이 되면 General 토픽에 올라간다.
- Discord는 `allowed_mentions: { parse: [] }`라 텍스트에 멘션이 있어도 아무도 알림을 안 받는다.
- `--draft`면 전송 결과(메시지 id)를 메모에 영수증으로 묶는다. 결과가 불확실하면 "목적지 확인, 다시 보내지 말 것".

**받기: Telegram** (`telegram-inbound.ts`)
- `getUpdates` long-poll (25초). 오너 DM만, 그룹은 설정된 하나만, 토픽까지 지정하면 그 토픽만. 봇 메시지는 버림.
- offset은 줄을 찍은 뒤에 저장 (at-least-once). 걸러서 버린 update는 즉시 넘김.
- update가 있었으면 안 자고 바로 다시 poll. 실시간 위치 공유의 좌표만 바뀐 edit는 버림. 음성, 파일은 `file=voice:<file_id>`로 id만 싣고 `dori transcribe`가 `hooks.transcribe` 명령으로 변환.

**받기: Slack** (`slack-inbound.ts`), 1분마다 세 군데
1. Threads 뷰 (`subscriptions.thread.getView`): 안 읽은 스레드 답장. user token 전용.
2. Dori가 글 쓴 스레드 (`thread-ledger` + `conversations.replies`): 스레드마다 `seenTs` 이후. 태그 안 해도 받는다. bot token도 된다.
3. 안 읽은 개수 (`client.counts`): DM과 멘션 개수만. 본문은 에이전트가 가서 읽는다.

- 한 poll 안에서 `channel:ts`로 중복 제거, 자기 메시지는 거름.
- bot token이면 1, 3이 `not_allowed_token_type`. 이 에러만 빈 결과로 보고 경고 한 번. 다른 에러는 던진다. 토큰이 취소됐는데 조용히 "새 메시지 없음"으로 보이면 안 되니까.
- `--rest-to FILE`: monitor는 출력이 많으면 묶고 자른다. 중요한 줄(unread)은 stdout에, 스레드 잡담은 파일로. 우선순위 큐를 따로 둔 것과 같다.
- ledger는 임시 파일에 쓰고 rename (원자적 쓰기).

**Discord**: inbound 없음. 보내기, 수정, 타이핑, 스레드 생성, 이름 변경, 보관은 있다.

**그 밖**
- presence: Slack은 user token + 쿠키로 WebSocket, Discord는 gateway identify + heartbeat로 online 유지.
- Telegram 초안 스트리밍: `sendMessageDraft`로 "Thinking…"을 띄우고 최대 800ms 간격으로 갱신, 끝나면 정식 메시지.
- Telegram 포럼 토픽 생성, 이름 변경, 닫기, 다시 열기. `[working]`, `[done]` 같은 스레드 이름이 여기서 온다.

## 정리

- 에이전트에게 보내기는 터미널 PTY에 치기라서, "바쁜 세션 방해", "쉘에 쳐서 명령 실행", "중복 전달"을 막는 게 핵심이다.
- harness는 outbox처럼 먼저 파일 큐에 적고 나중에 보낸다. 받는 쪽(LLM)이 멱등하지 않으니 at-most-once를 고르고, 애매한 건 사람이 reconcile한다. 재시도는 멱등에 가까운 Enter만.
- Dori mode는 큐 없이 한 번 보내고 상태 변화(idle → working)로 확인한다. 코드 대신 에이전트 판단에 더 맡긴다. 런타임 계층(`src/runtime/`)은 harness와 공유한다.
- 메신저 수신은 inbox가 아니라 "폴러가 INBOUND 줄을 찍고 에이전트 monitor가 구독"하는 구조다. 수신은 at-least-once(id로 중복 판별 가능), pane 전달은 at-most-once.
- 반복되는 원칙: 텍스트는 쉘을 거치지 않음, 기억 대신 디스크 기록(worklog, checkpoint, registry), 애매하면 다시 보내지 않음.
- 의문점 (내 해석): `withBackoff`는 POST `sendMessage`도 5xx면 재시도한다. 서버가 저장한 뒤 5xx를 줬다면 같은 메시지가 두 번 올라간다. pane 전달에서는 그렇게 지킨 "애매하면 안 보낸다"를 여기서는 429(확실히 미처리)와 5xx(처리됐을 수도 있음)로 구분하지 않는다. 채팅 중복은 덜 위험하다고 본 걸 수도 있지만 코드에 설명은 없다.

## 참고

- https://github.com/sisyphuslabs/dori-superagent (커밋 `d97d3e6`~`c529361`)
- `README.md`
- `src/inbox.ts`, `src/delivery.ts`, `src/inbox-files.ts`, `src/inbox-held.ts`, `src/inbox-lock.ts`
- `src/runtime/herdr/deliver.ts`
- `skills/dori-mode/SKILL.md`, `skills/dori-mode/references/sessions.md`, `references/scripts.md`
- `skills/dori-mode/scripts/src/cli.ts`, `cli-*.ts`, `sessions.ts` (`sendVerified`)
- `skills/dori-mode/scripts/src/messenger/`: `http.ts`, `slack-inbound.ts`, `telegram-inbound.ts`, `thread-ledger.ts`, `discord.ts`, `telegram.ts`
