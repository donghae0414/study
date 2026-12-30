# TypeClaw 채널과 engagement

> 작성일: 2026-12-31
> 키워드: typeclaw, channel, engagement, sticky, observe, content-blind, peer-bot loop guard, channel_disengage, inbound journal, idempotency, obligation, at-most-once

## 배경

[TypeClaw 메모리 루프](./typeclaw-memory.md)에 이어서, 같은 저장소(`sisyphuslabs/typeclaw`, 커밋 `9aef3c9e`)로 채널 처리를 봤다.
TypeClaw는 Slack, Discord, Telegram, GitHub PR 같은 팀 채팅에 붙어서 일한다. 그룹 채팅에서는 메시지가 계속 들어오니, 모든 메시지에 대답하면 스팸이 된다.

출발한 질문:
- 메시지가 오면 봇이 대답할지 말지를 어떻게 정하나?
- 같은 메시지가 여러 번 오거나, 처리 도중 프로세스가 죽으면 어떻게 하나?

주로 본 곳은 `docs/content/docs/internals/engagement.mdx`이고, 코드는 `src/channels/engagement.ts`, `router.ts`, `inbound-journal.ts`다.

## 내용

### 0. 메시지가 들어오는 길: 구독 → adapter 정규화 → 판단

**구독 방식** (`reference/channel-adapters.mdx`의 Transport 열)

| 방식 | adapter |
|---|---|
| WebSocket (밖으로 연결해서 유지) | `slack-bot`(Socket Mode), `slack`(RTM), `discord-bot`과 `discord`(gateway), `webex-bot`과 `webex`(Mercury), `teams`(trouter) |
| Long polling | `telegram-bot` |
| Polling 또는 혼합 | `instagram` |
| 플랫폼 전용 프로토콜 | `line`(LINE protocol), `kakaotalk`(LOCO) |
| Webhook (플랫폼이 우리 쪽으로 HTTP 요청) | `github` |

- GitHub 빼고는 전부 **컨테이너가 플랫폼에 먼저 연결**한다. 그래서 공개 URL이 필요 없다. 내 맥의 Docker에서 돌아도 Slack 메시지를 받는다.
- GitHub만 webhook이라 공개 URL이 필요하고, 그래서 tunnel 기능과 짝을 이룬다.
- 구독 방식이라 생기는 문제와 대응:
  - 연결이 끊긴 사이의 메시지를 놓친다 → **catch-up**. Slack 봇과 Discord 봇은 재연결할 때 최근 15분 메시지를 훑어서 놓친 걸 `route()`로 다시 넣는다.
  - 같은 이벤트가 다시 온다 (재전송, catch-up이 이미 처리한 걸 또 주움) → 7절의 **중복 판단 키**가 거른다.
  - 정리하면 구독은 at-least-once로 받고, journal이 중복을 걸러 한 번만 처리한다. Kafka consumer가 idempotency key로 거르는 것과 같은 모양이다.

**adapter가 공통 모양으로 바꾼다**

```
Slack 이벤트    ─▶ slack-bot.ts + slack-bot-classify.ts       ┐
Discord 이벤트  ─▶ discord-bot.ts + discord-bot-classify.ts   ├─▶ InboundMessage ─▶ router ─▶ decideEngagement
Telegram 업데이트 ▶ telegram-bot.ts + telegram-bot-classify.ts┘    (공통 타입)
```

- adapter는 12개다 (Slack, Discord, Webex는 봇 계정과 개인 계정 두 가지씩).
- 플랫폼마다 `<플랫폼>.ts`(연결, 수신, 발신)와 `<플랫폼>-classify.ts`(분류)가 있다. classify가 원본 이벤트를 `InboundMessage`(`src/channels/types.ts`)로 바꾼다.
- `InboundMessage`의 핵심은 미리 계산된 불리언 값들이다: `isBotMention`, `replyToBotMessageId`, `mentionsOthers`, `authorIsBot`, `room`. 위치와 ID(`workspace`, `chat`, `thread`, `externalMessageId`)도 들어 있다.
- 플랫폼 차이를 흡수한 예:
  - 스레드 모델이 다르다. Slack은 `thread`에 thread ts가 들어가지만, Discord는 스레드가 별도 채널이라 `chat`에 들어가고 `thread`는 null이다. 그래서 "스레드 안인가"는 별도 필드 `room: { kind: 'thread' }`로 adapter가 알려 준다.
  - Telegram은 일부 멘션을 이름 텍스트로 보여 줘서, 멘션만 보낸 건지 본문으로 알 수 없다. adapter가 `isBotMentionOnly`로 알려 준다.
  - GitHub 리뷰 스레드는 명시적 멘션에만 반응해야 해서 adapter가 `suppressSticky: true`를 붙인다.
  - 멘션 목록을 제대로 못 뽑는 adapter는 `mentionsOthers`를 반드시 false로 둬야 한다(MUST). 모르면 안전한 쪽으로 기운다.
- 발신 쪽도 같다. `-format.ts`가 공통 답장을 각 플랫폼 문법으로 바꾼다.
- JDBC 드라이버나 Kafka Connect의 source connector와 같은 구조다. DDD 용어로는 anti-corruption layer. fap-drivers에서 드라이버가 벤더 출력을 FAP 이벤트로 번역하던 것과도 같다.

### 1. 판단은 순수 함수, 실행은 router

- `decideEngagement`(`engagement.ts`)는 순수 함수다. 입력을 받아 `engage` 또는 `observe`만 돌려준다. I/O와 부수 효과가 없다.
- 버퍼에 쌓기, 알리기, 큐에 넣기 같은 실행은 `router.ts`가 맡는다. 판단과 실행을 나눈 구조다.
- 입력은 `EngagementInput` = `{ message, config, key, ledger, now, participants, membership, selfAliases, botInThread }`.
  - I/O가 필요한 값은 router가 미리 계산해서 넣는다. 멤버 수 조회 결과는 `membership`, "이 스레드에 내가 말한 적 있나"는 `botInThread`로 넘긴다.
  - 현재 시각(`now`)까지 주입받아서 테스트에서 시간을 마음대로 정할 수 있다.
  - 엄밀히는 넘겨받은 `ledger`(sticky 장부)의 크레딧을 소비하는 변경이 하나 있다. I/O는 없고 주입받은 상태만 건드리는 "거의 순수"다.

들어온 메시지는 네 가지 중 하나로 분류된다.

| 결과 | 뜻 |
|---|---|
| `engage` | 대답한다. `promptQueue`에 들어간다 |
| `observe` | 대답하지 않지만 기억한다. `contextBuffer`에 들어간다 |
| `denied` | 권한 규칙(`channel.respond`)에서 막혔다 |
| `claim` | `claim-…` 역할 인증 코드라 따로 처리한다 |

`denied`와 `claim`은 engagement 판단 전에 걸러진다.

### 2. engage 사다리

위에서부터 보고, 처음 맞는 규칙이 이긴다.

1. **명시적 트리거**: DM, `@멘션`, 봇 메시지에 단 답글.
2. **sticky credit**: 봇이 누군가에게 답하면 그 사람에게 15분짜리 "대화 중" 크레딧을 준다. 15분 안에 다시 말하면 멘션 없이도 engage한다. 말할 때마다 만료가 15분씩 밀린다.
3. **별명 매칭**: 본문에 에이전트 이름이나 alias가 들어 있다 (부분 문자열, 대소문자 무시).
4. **suppressor**: "딴 데 하는 말" 신호가 있으면 observe한다. 다른 사람 태그, 남의 메시지에 단 답글, 다른 봇 이름이 여기에 해당한다.
5. **사람이 한 명뿐인 방**: 멘션 없이도 engage한다. 두 번째 사람이 말하면 바로 엄격 모드로 돌아간다.
6. 기본값은 observe.

### 3. 게이트는 내용을 보지 않는다 (content-blind)

- sticky는 "이 메시지가 대답할 가치가 있나"를 판단하지 않는다. "나는 지금 이 사람과 대화 중인가"만 본다.
- 불리언 규칙으로는 "어디로 보냈어?"(대답 필요)와 "ㅋㅋ ㅇㅋ"(잡담)를 구분할 수 없기 때문이다.
- 역할을 이렇게 나눴다.
  - 게이트(코드): 봇을 턴 안으로 들여보내는 것까지만 한다.
  - 모델: 말할지 말지를 정한다. 사람이 여럿인 방에서는 턴마다 "당신을 부른 게 아니면 `NO_REPLY`로 조용히 있어라"는 안내(group-chat nudge)를 붙인다.
- 예전에 "그룹방에서는 sticky를 통째로 끈다"를 시도했다가 되돌렸다. 진짜 후속 질문과 잡담을 구분하지 못해서 둘 다 버렸기 때문이다. 그래서 지금은 nudge가 보조 장치가 아니라 핵심(load-bearing)이다.

### 4. observe는 버리는 게 아니다

- observe된 메시지는 `contextBuffer`에 최대 20개까지 쌓인다.
- 다음에 engage할 때 프롬프트를 두 칸으로 나눠 넣는다.
  ```
  ## Recent context (not addressed to you, for awareness only)
  ## Current message(s) (addressed to you)
  ```
- 그래서 조용히 지켜보던 대화를 따라잡은 상태로 대답한다.
- 문서가 스스로 밝힌 한계: 버퍼를 개수로만 자르고 시간으로는 자르지 않는다. 몇 시간 observe만 하던 방에서 처음 engage하면 오래된 메시지 20개가 "최근 맥락"으로 들어갈 수 있다.

### 5. 봇끼리 무한 대화 막기

- 다른 봇도 사람과 같은 트리거(멘션, 답글, sticky)로 부를 수 있다. 봇끼리의 대화도 정상적인 사용 사례로 본다.
- 단, "사람이 한 명뿐인 방" 규칙은 봇에게 적용하지 않는다. 사람이 "얘들아" 한마디 했더니 봇들이 서로 자기소개를 여러 턴 주고받은 일이 있었다.
- 방 단위 loop guard: 마지막 사람 메시지 이후 봇에게 대답한 턴이 5번 연속이거나 60초 안에 5번이면 경고 모드가 켜진다.
- 경고 모드에서는 프롬프트에 "사람이 아니라 시스템 메시지다. `NO_REPLY`로 조용히 있어도 된다"는 블록이 붙는다. 강제로 막지 않고 모델에게 빠질 출구를 알려 준다.

### 6. `channel_disengage`: 같은 턴의 재발급 막기

- "너 좀 빠져"라고 하면 모델이 `channel_disengage` 도구를 불러 그 방의 sticky 크레딧을 지운다.
- 문제: 모델은 자연스럽게 "네, 빠질게요"라고 대답한다. 이 답장이 성공하면 sticky가 다시 발급돼서 방금 지운 게 무효가 된다.
- 해법은 턴 단위 플래그다.
  ```ts
  live.disengagedTurn = turnSeq                       // clearSticky에서 표시
  if (live.disengagedTurn !== turnSeq) grantSticky()  // send()의 후처리
  ```
  - 같은 턴의 답장은 크레딧을 다시 만들지 않는다. 다음 턴이 되면 플래그는 자연히 무효가 된다.
  - 영구 음소거가 아니다. 나중에 다시 부르면 평소대로 돌아간다. 메모리에만 두고 저장하지 않는다.
- 백엔드로 치면 요청 스코프(request-scoped) 플래그다. 같은 요청 안의 뒤쪽 후처리가 앞의 결정을 덮어쓰지 않게 한다. `skip_response`도 같은 모양(턴 단위 send-lock)이다.

### 7. 같은 메시지가 여러 번 오면: 복합 키로 중복 판단

Slack은 같은 메시지를 여러 번 보낼 수 있다 (재전송, 수정 이벤트, 멘션 이벤트와 메시지 이벤트가 따로 오는 경우).
Slack 메시지에는 채널 안에서 고유한 `ts`가 있지만, `ts`만으로는 부족해서 복합 키를 쓴다 (`inbound-journal.ts`).

```
(에이전트 폴더, 인증된 계정, adapter, workspace, chat, 메시지 ts, 이벤트 종류)
```

- `workspace + chat + ts`가 메시지를 식별한다. `ts`는 채널 안에서만 고유하다.
- thread와 revision은 일부러 뺐다. 멘션 스레드로 온 복사본이나 수정 이벤트를 같은 메시지로 묶기 위해서다.
- 그래서 Slack은 메시지 하나당 최대 한 번 engage한다. 다시 오면 `duplicate`와 함께 처음 처리 결과를 돌려준다.
- 예외: observe만 했던 메시지에 수정으로 멘션이 추가되면 한 번 engage할 수 있다. 오타 수정 같은 다른 수정은 무시한다.
- 다른 adapter는 revision까지 키에 넣는다. GitHub PR은 리뷰 라운드마다 별개의 요청이기 때문이다.
- Stripe의 idempotency key와 같은 발상이다. 다만 Slack이 키를 주지 않으니 메시지 속성에서 직접 조립한다.

### 8. 받았다는 기록은 언제 쓰나: 처리 전에

| 선택 | 처리 도중 죽으면 |
|---|---|
| (A) 대답을 다 보낸 후에 기록 | 재시작 후 다시 처리해서 대답과 작업이 두 번 일어난다 |
| (B) 큐, 리액션보다 먼저 기록 (fsync) | 작업이나 대답이 중간에 끊길 수 있다 |

TypeClaw는 B를 고르고 끊기는 문제를 따로 관리한다.

- 기록하는 순간 "이 요청에 응답을 빚지고 있다(obligation)"가 된다. 기록은 `channels/inbound-continuity.jsonl`에 한 줄씩 append한다.
- 빚이 청산되는 경우:
  - 최종 답장이 나감 → 청산
  - 모델이 일부러 `NO_REPLY` → 의도적 침묵으로 청산
  - 사용자가 `/stop` → 취소로 청산
  - "진행 중입니다" 같은 중간 메시지 → 청산 안 됨 (약속만 한 것)
  - 답장은 나갔는데 청산 기록 쓰기가 실패 → 빚은 남기지만 답장을 다시 보내지는 않는다
- 재시작했는데 청산 안 된 빚이 있으면 `channels/recovery-outbox/`로 옮겨 정확히 한 번 닫는다. **작업은 다시 돌리지 않는다.**
- 보장:
  - 실행은 최대 한 번(at-most-once) → A의 중복 문제를 피한다.
  - 빚 청산은 정확히 한 번(exactly-once) → 받은 요청이 기록 없이 사라지지는 않는다.

### 9. 왜 끊긴 턴을 재실행하지 않나

보통 메시지 큐 소비자는 죽었다 살아나면 재처리한다. 에이전트 턴은 다르다.

- 도구의 부수 효과(`git push`, PR 리뷰 게시, `channel_send`, 파일 수정)는 멱등하지 않다. 도구마다 idempotency key를 붙일 수 없다.
- 어디까지 했는지 정확히 모른다. 도구를 호출했는지, 호출은 했는데 결과를 기록하기 전에 죽었는지 알 수 없다.
- LLM은 같은 입력에도 다른 경로를 탈 수 있다. 반쯤 한 작업 위에 다른 방식의 작업이 섞인다.
- 그사이 대화가 진행됐을 수 있다. 몇 분 전 요청에 지금 답하면 엉뚱해진다 (catch-up도 15분 이내 메시지만 다시 본다).

그래서 "다시 하지 말고, 요청이 기록 없이 사라지지 않았다는 것만 보장한다". 다시 할지는 사람이 정한다.

### 10. 그럼 사용자는 끊긴 걸 어떻게 아나

| 상황 | 사용자에게 보이는 것 |
|---|---|
| provider 일시 장애 (네트워크, 5xx, 과부하) | 요청 메시지에 ⚠️ 리액션 |
| 인증, 결제, 할당량, rate limit | 텍스트 알림 (누군가 조치해야 하므로) |
| 모델이 빈 응답만 내다 포기 | ⚠️ 리액션 (못 달면 "I got stuck…" 텍스트) |
| "더 하겠다"고 약속한 턴이 실패 | 알림을 반드시 올림 |
| 컨테이너 재시작이나 프로세스 사망 | 채널에는 아무것도 안 올림. 운영자 로그만 |

- 같은 프로세스 안에서 실패하면 신호가 있고, 프로세스가 죽으면 신호가 없다.
- 재시작 때 이전 실행이 달아 둔 👀 리액션을 정리하므로, 사용자에게는 👀가 대답 없이 사라지는 것이 유일한 단서일 것이다 (내 추론).
- 원래는 "재시작돼서 답을 못 드렸어요, 다시 요청해 주세요" 안내를 채널에 올렸다. `e540a929`(2026-10-15) "channels: never post recovery notices to users"에서 운영자 로그로만 남기게 바뀌었다. 커밋 메시지에도 문서에도 이유는 "Runtime state is not user-facing" 정도뿐이다.
- 내 생각: 빚을 정확히 한 번 닫는 것은 내부 회계로는 완벽하다. 하지만 닫는 방법이 운영자 로그 한 줄이면, 요청한 사람에게는 조용히 사라진 것과 구분이 안 된다. provider 장애 때처럼 원래 메시지에 ⚠️ 리액션만 다는 절충안도 있었을 것 같다.

## 정리

- 플랫폼 12개의 차이는 adapter가 `InboundMessage`로 정규화하면서 흡수하고, 판단 함수는 공통 입력만 본다.
- 메모리와 같은 원칙이 채널에도 있다. **결정적인 부분은 코드가**(사다리, 중복 키, 턴 플래그, 빚 회계), **의미 판단은 모델이**(대답할지, 빠질지) 한다.
- 게이트를 똑똑하게 만들려다 실패한 경험(그룹방 sticky 끄기)에서, 게이트는 단순하게 두고 판단을 모델에게 넘기는 쪽으로 갔다.
- 중복 처리는 idempotency key, 장애 처리는 "처리 전에 먼저 기록 + 재실행 금지 + 정확히 한 번 닫기"다. 분산 시스템의 outbox 패턴과 같은 모양이다.
- 에이전트 턴은 부수 효과가 크고 비결정적이라 at-least-once(재시도)가 아니라 at-most-once를 골랐다. 그 대가로 프로세스가 죽었을 때 사용자 쪽 신호가 약하다.

## 참고

- https://github.com/sisyphuslabs/typeclaw (커밋 `9aef3c9e`)
- `docs/content/docs/internals/engagement.mdx`
- `docs/content/docs/reference/channel-adapters.mdx`
- `src/channels/types.ts`: `InboundMessage`
- `src/channels/adapters/`: 플랫폼별 adapter와 classify
- `src/channels/engagement.ts`: `decideEngagement`
- `src/channels/router.ts`: sticky, loop guard, `clearSticky`
- `src/channels/inbound-journal.ts`: 중복 판단 키, 처리 전 기록
- 커밋 `e540a929`: channels: never post recovery notices to users
