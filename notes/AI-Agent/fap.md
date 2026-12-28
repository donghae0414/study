# FAP (For Agent Protocol)

> 작성일: 2026-12-29
> 키워드: FAP, coding agent, orchestration, thread, turn, receipt, idempotency, writes lock

## 배경

Claude Code나 Codex 같은 코딩 에이전트를 **사람이 보지 않는 백그라운드에서** 여러 개 돌리고, 끝나면 깨워 주는 표준이 있는지 궁금해서 `sisyphuslabs/fap`(v1 draft, 커밋 `2b7c5e7`)를 봤다.
에디터와 사람용 표준은 ACP(Agent Client Protocol)이고, FAP는 **프로그램(오케스트레이터)이 에이전트를 부리는 경우**를 위한 계약이다. 참조 구현은 `sisyphuslabs/fap-drivers`.

## 내용

### 1. 등장인물: 왜 중간에 host가 있나

```
 Caller ──(thread_* 호출)──▶ Host ──(JSON 한 줄씩, stdin/stdout)──▶ Agent
 (일 시키는 프로그램)         (중간 관리자)                          (Claude Code, Codex ...)
```

caller가 그냥 `claude -p "..."`를 subprocess로 띄우면 안 되나? → host가 하는 일이 세 가지 있다.

1. **에이전트마다 다른 호출 방식을 흡수한다**: Claude는 Agent SDK나 print 모드, Codex는 app-server, OpenCode는 ACP 등. caller는 `harness: "claude"`라는 이름만 알면 된다.
2. **caller와 수명을 분리한다**: thread마다 **runner**(백그라운드 프로세스)가 따로 돈다. caller가 죽거나 종료돼도 turn은 계속 진행된다.
3. **기록을 보관한다**: agent가 보고한 모든 것을 thread마다 **이벤트 로그**(append-only, 순번 `seq`)에 쌓는다.

### 2. Thread와 Turn

- **Thread** = 채팅방 하나 (세션). `thread_create`부터 `thread_close`까지 산다.
- **Turn** = 메시지 하나를 보내고 에이전트가 `turn_ended`를 보낼 때까지의 **주고받기 한 번**. `t0001`, `t0002` ...

> 내가 헷갈렸던 것: 처음에는 thread = 사용자 입력, turn = 모델 응답인 줄 알았다.
> 실제로는 thread가 **대화 전체**이고, turn이 **입력 하나와 그에 대한 답변 전체**다.
> turn 하나 안에서 에이전트는 생각하고, 도구를 쓰고, 다시 생각하는 루프를 여러 번 돈다. **turn ≠ 모델 호출 1번**이다.

| | Thread | Session (`sess-42`) |
|---|---|---|
| 관리 주체 | host | agent |
| 담는 것 | turn 목록, 이벤트 로그, 상태 | 모델이 기억하는 대화 내용 |

### 3. 끝난 걸 어떻게 아나: receipt

폴링은 금지다. 부하도 문제지만, caller가 **LLM 에이전트**이면 폴링 한 번이 곧 토큰과 턴 비용이고, 그동안 다른 일도 못 한다.
그렇다고 host가 caller를 직접 부르는(웹훅) 방식도 아니다. caller에게 받는 주소가 없고, 이미 떠났을 수도 있기 때문이다.

→ `thread_send`/`thread_create({prompt})`가 **receipt(영수증)** 를 돌려준다.

```js
const sent = await fap.thread_send({ thread: "fix-date", message: "테스트 돌려줘" })
// sent.watch_command : 이벤트마다 한 줄씩 출력하고, idle이 되면 스스로 종료하는 셸 명령
// sent.result_path   : turn이 끝날 때 한 번만 쓰이는 result.json
```

caller는 `watch_command`를 백그라운드 모니터로 걸고 자기 일을 계속한다. **push도 pull도 아니고, 구독 수단을 건네받아 caller가 스스로 거는 방식.**

#### lost wakeup 방지
receipt를 받은 뒤 모니터를 걸기까지의 짧은 틈에 turn이 이미 끝났을 수 있다.
→ 이벤트가 **로그(파일)** 에 남아 있으므로 watch는 "지금부터"가 아니라 **turn 시작 지점부터** 읽는다. 늦게 걸어도 끝 이벤트를 받고 바로 종료한다.
(link의 `subscribe`에 `from_seq`/`from_turn`/`replay`가 있고, 첫 이벤트는 항상 `{kind:"cursor", seq}`. Kafka offset과 같은 발상이다.)

### 4. Agent wire와 프로세스 수명

```text
host  > {"type":"hello","id":"h1","fap":1}
agent < {"type":"ready","id":"h1"}
host  > {"type":"prompt","id":"p1","turn_id":"t0001","message":"..."}
agent < {"type":"ack","id":"p1","status":"active"}
agent < {"type":"session","id":"sess-42"}      ← 대화를 이어 갈 열쇠
agent < {"type":"assistant","text":"..."}
agent < {"type":"turn_ended","status":"success"}
```

- 큐가 비면 host가 stdin을 닫고, **agent 프로세스는 종료된다.**
- 다음 turn에는 새 프로세스를 `FAP_SESSION=sess-42`로 띄운다. agent가 이 값으로 대화를 복원한다.
- 대화 내용 저장은 **agent의 책임**이다. host는 열쇠(session id)만 보관한다.
- 왜 죽였다 살리나:
  - 유휴 자원 절약
  - 상태가 프로세스 메모리가 아니라 파일에 있으니, 정상 종료와 크래시 모두 "session을 넣어 다시 띄우기" 하나로 복구된다 (stateless 서버와 같은 발상)
  - `claude -p`나 `codex exec`처럼 turn마다 프로세스 하나로 도는 CLI와 모양이 같아진다

### 5. 실행 중인 turn에 끼어들기

| `delivery` | 동작 |
|---|---|
| `steer` | 실행 중인 turn에 지침을 끼워 넣는다 (새 turn이 생기지 않음) |
| `follow_up` | 지금 **turn**이 끝나면 같은 thread의 다음 turn으로 처리한다 (thread가 끝나는 게 아님) |
| `auto` | 기본값 |

- steer를 지원하지 않는 agent면 **자동 interrupt가 아니라 `unsupported` 거절**이다. `next_action`에 "follow_up으로 보내거나 먼저 interrupt하라"는 안내가 온다.
  - interrupt는 진행 중이던 작업을 버리는 파괴적 동작이라 **판단을 caller에게 넘긴다.**
- 실행 중인 turn이 없을 때 보낸 steer는 그냥 follow_up turn이 된다.
- receipt의 `delivery: "uncertain"`은 steer가 들어갔는지 **모른다**는 뜻이다.
- 그 밖에 `thread_interrupt`(중단하고 `interrupted`로 종료), `thread_retract`(큐에 있는 메시지 회수, 이미 시작했으면 `too_late`)가 있다.

### 6. 원격 호출이 끊겼을 때

응답이 오기 전에 끊긴 `thread_send`를 다시 보내면 **turn이 중복될 수 있다** (첫 번째가 이미 도착했을 수 있으니까).

| `details.link.phase` | 뜻 | 재시도 |
|---|---|---|
| `not_reached` | 상대에 닿지도 못함 | 안전 |
| `unanswered` | 실행됐을 수도 있음 | 먼저 `thread_read`로 확인 |

- **읽기**: 응답을 못 받으면 새 파이프에서 한 번 자동 재시도한다.
- **쓰기**: 자동 재시도하지 않는다. "실행됐을 수도 있다"를 그대로 돌려준다.
- `idempotency_key`: 같은 키로 다시 보내면 첫 응답을 그대로 돌려준다. 인자가 다르거나 첫 호출이 아직 처리 중이면 `idempotency_conflict`. (Stripe의 `Idempotency-Key`와 같은 패턴)

### 7. 병렬 자식의 충돌 막기: `writes`

자식 둘이 같은 파일을 고치려 할 때.

- 내 첫 답: **worktree로 격리**한다 → 맞는 방법이고 `cwd`로 그대로 쓸 수 있다. (낙관적: 충돌은 머지할 때 드러난다)
- FAP의 장치: `thread_create({ writes: ["src/auth.ts", "owner/repo#12"] })`로 건드릴 자원을 미리 선언한다. 살아 있는 다른 thread가 잡고 있으면 `writes_held` + `details.holders`. (비관적: 생성 시점에 거절)
- 둘을 함께 쓴다. worktree로도 같은 **브랜치나 PR**의 충돌은 막지 못하니 그런 자원은 `writes`로 잠근다.
- 잠금은 `thread_close` 때 풀린다. 그래서 결과를 받았으면 thread를 바로 닫아야 한다.

> 의문: caller가 writes에 넣을 파일을 **미리 알아야** 하잖아?
> → 의도된 설계다. "계약(타입, 시그니처, **파일 목록**, 통과해야 할 명령)을 못 쓰겠으면 맡길 준비가 안 된 일"이라는 입장이다. 범위를 모르는 탐색형 작업은 caller가 직접 하거나 `read-only`로 조사만 시킨다.

fap-drivers 구현에서 확인한 한계 (`core/create/writes.ts`):
- **문자열 비교**다(공백, 앞의 `./`, 끝의 `/`만 정리). `"src/"`와 `"src/auth.ts"`는 충돌로 잡지 않는다.
- 같은 머신(state 폴더) 안에서만 검사한다.
- **advisory lock**이다. 파일 시스템 쓰기를 막지는 않는다.
- `writes_handoff`로 잠금을 다른 thread에 넘길 수 있다. 새 쪽이 먼저 얻고 옛 쪽이 나중에 놓기 때문에, 중간에 실패해도 **아무도 안 잡은 순간은 생기지 않는다.**

## 정리

- FAP의 핵심은 **"사람이 안 보는 에이전트"를 전제로 한 설계**다. 연결을 붙잡지 않고 receipt, 이벤트 로그, 파일로 상태를 주고받는다.
- 상태를 프로세스가 아니라 **로그와 파일**에 두니까 lost wakeup 방지, 크래시 복구, 나중에 읽기가 모두 같은 원리로 풀린다.
- 위험한 결정(interrupt, 쓰기 재시도)은 host가 대신 하지 않는다. **에러를 값으로 돌려주고 `next_action`으로 안내하며, 판단은 caller가 한다.**
- 분산 시스템의 기본(at-most-once, idempotency key, 읽기와 쓰기의 재시도 구분, 잠금 공백 방지)이 프로토콜 수준에 들어 있다.

## 참고

- https://github.com/sisyphuslabs/fap
- https://github.com/sisyphuslabs/fap-drivers (참조 구현)
- ACP: https://agentclientprotocol.com
