# fap-drivers: FAP 참조 구현

> 작성일: 2026-12-29
> 키워드: fap-drivers, FAP, driver, reducer, surface, runner, recovery, link, access ceiling, herdr-core

## 배경

[FAP 명세](./fap.md)를 실제로 돌리는 host가 어떻게 생겼는지 보려고 `sisyphuslabs/fap-drivers`(커밋 `171784a`)를 봤다.
Bun과 TypeScript로 되어 있고, 빌드 단계가 없으며 런타임 의존성도 0개다. 옛 이름은 `omo-harness`이다.
Claude Code, Codex, Antigravity, OpenCode, omo 등 11개 드라이버가 들어 있다.

```
            ┌─ faces/   CLI, MCP, ACP, HTTP   ← caller가 들어오는 입구
 caller ──▶ ├─ sdk.ts   TypeScript SDK
            ├─ ops/     모든 호출(op)의 단일 정의
 host   ──▶ ├─ core/    thread-store, turn-runner, events, receipts ...
            ├─ link/    다른 머신으로 가는 연결
 agent  ──▶ ├─ driver-kit/, drivers/, wire/acp/, bridges/
```

## 내용

### 1. op를 한 번 선언하고, 권한은 한 곳에서 검사한다 (`ops/define.ts`)

```ts
{ name: "thread_send", input: <스키마>,
  access: "read" | "operate" | "full",   // 필요한 권한
  retry:  "read" | "write",              // FAP의 "읽기만 자동 재시도" 규칙이 필드 하나로 들어감
  carries: "env" | ..., internal: boolean }
```

- 이 정의 하나에서 SDK 타입, CLI, MCP tool, ACP face가 모두 만들어진다.
- 모든 face는 `invoke` 하나를 거치고, **권한 상한 검사는 여기서만** 한다.
  - face마다 검사하면 새 face를 추가하다 빠뜨린 곳이 우회로가 된다. 관문(choke point)은 하나만 둔다.
- 이 약속을 **lint로 강제**한다. `faces-import-sdk-only` 규칙은 face가 `src/` 내부 모듈을 직접 import하면 에러를 낸다. 경로를 계산해서 import하는 것도 잡는다.
  - 아키텍처 원칙을 문서가 아니라 기계가 지키게 했다.
- 원격에서 link로 들어온 호출도 face로 취급한다. 권한의 기준은 **일을 실제로 수행하는 머신**이다.

### 2. surface 폴백과 고정

```
claude: sdk (Agent SDK) → print (claude -p) → terminal (TUI)
codex:  app-server(이미 떠 있는 것) → app-server(직접 띄움) → exec → terminal
```

- thread를 만들 때 쓸 수 있는 첫 surface를 고르고, **끝까지 바꾸지 않는다** (적합성 조항 C16-PIN).
- 고정하는 이유(내 추론):
  - session 열쇠를 해석하는 쪽이 surface라서, 바뀌면 열쇠는 있는데 맞는 자물쇠가 없을 수 있다
  - 기능이 surface마다 다르다 (claude의 steer는 sdk에서만 된다). 중간에 바뀌면 되던 steer가 갑자기 `unsupported`가 된다
- 같은 철학: spec이나 드라이버 파일이 바뀌면 `driver_changed`로 거절한다. **살아 있는 thread의 규칙은 바뀌지 않는다.**

### 3. Claude나 Codex는 FAP를 모른다: 드라이버가 번역한다

reduce는 agent가 아니라 **드라이버 안에** 있다. 벤더가 주는 기계용 출력을 읽어 FAP 이벤트로 바꾼다.

| 재료 | 예 |
|---|---|
| JSON 줄을 출력하는 print 모드 | `claude -p --output-format stream-json --verbose --resume <id> --permission-mode auto` |
| SDK | Claude Agent SDK의 `query()` (그래서 claude는 sdk surface에서만 steer가 됨) |
| 서버 프로토콜 | `codex app-server`(JSON-RPC), ACP agent |
| 아무것도 없음 | `bridges/hc-terminal.ts`: herdr-core 터미널에서 TUI를 띄우고, 입력을 넣고, 작업이 멈추면 화면 글자를 답으로 가져온다 (텍스트만) |

claude 드라이버의 reduce:

| Claude가 출력하는 줄 | reduce가 하는 일 |
|---|---|
| `system/init` (`session_id`) | session 저장 → 다음 turn의 `--resume` |
| `assistant` | 텍스트와 도구 호출을 이벤트로 |
| `user` (도구 결과) | 도구 종료 이벤트 |
| `result` (`usage`, `total_cost_usd`) | 최종 결과 저장 |

`outcome()`은 `result` 줄 없이 프로세스가 죽으면 error로 판정한다 (`claude exited with ... and no result`).

### 4. reducer라서 테스트할 수 있다

- 드라이버 = `reduce(지금 메모, 새 줄) → [새 메모, 이벤트]`. LangGraph의 reducer와 같은 개념이다.
- 메모와 새 줄 말고는 아무것도 보지 않는다(파일 쓰기, 네트워크, 시각 읽기 없음). 같은 줄을 넣으면 항상 같은 결과가 나온다.
- 로그 쓰기 같은 부수 효과는 바깥의 runner가 맡는다. **판단과 실행을 분리**한 것이다.
- 그래서 진짜 CLI가 출력했던 줄을 저장해 두고, 가짜 바이너리(`tests/support/fake-*.ts`)로 재생해서 테스트한다. `bun run verify`는 계정, 네트워크, 토큰 비용 없이 돌아간다.
- 예시 (`codex-app-frames.test.ts`): Codex가 우리 turn id를 알려 주기 전에 **이전 turn의 답("old")과 완료 신호**가 먼저 도착한다. 이 신호에 속아 turn을 끝내지 않고, 결과가 "new"인지 확인한다.
  - 진짜 Codex로는 재현하기 거의 불가능한 타이밍이지만, 줄을 원하는 순서로 넣으면 언제든 재현된다.
  - FAP TLA 모델 `ack-window`가 검증하는 규칙과 같다. **명세로 증명하고, 테스트로 지키는지 확인한다.**

### 5. turn 도중에 프로세스가 죽으면 (`turn-runner/recover.ts`)

- 성공으로 치지 않는다. `success`도 `error`도 아닌 **`lost`**("어떻게 됐는지 모른다")로 끝낸다.
- **자동으로 재실행하지 않는다.** 이미 파일을 고쳤거나 커밋했을 수 있다. 판단은 caller가 한다.
- 다만 agent가 남긴 기록(예: Claude 세션 파일)으로 끝까지 답했는지 확인되면 결과를 복원한다. 재실행이 아니라 이미 남은 기록을 읽는 것이다. 이전 프로세스가 아직 쓰고 있을 수 있으면 그 기록은 믿지 않는다.
- 좀비 정리: 죽은 runner가 띄운 agent는 계속 살아 있을 수 있다. 새 프로세스를 띄우기 전에 **이전 세대 전부**의 프로세스 그룹을 종료하고 기다린다.
- 빠진 이벤트 채우기: `result.json`을 쓴 직후 `turn_ended`를 쓰기 전에 죽으면 watch가 영원히 깨어나지 않는다. 복구 때 이 빠진 이벤트를 채운다 (두 번 돌려도 중복으로 쓰지 않음).

### 6. 누가 복구를 시작하나: 기다리는 watch가 직접 고친다

> 의문: runner가 죽으면 watch_command를 깨울 수 없는데, 누가 주기적으로 검사하나?

```
watch_command
  ① 깨어나는 계기: OS 파일 변경 알림(fs.watch) + 5초마다 재검사 (watch가 부족하면 1초)
  ② observeWork(): 살아 있는 runner가 없는데 남은 일이 있나?
       (큐의 turn / 결과 없이 시작된 turn / 처리 안 된 steer / 죽은 runner의 자식이 살아 있음)
  ③ 있으면 watch가 직접 ensureRunner()
  ④ 새 runner: endOrphan → recoverClaimed → announceEnded(빠진 turn_ended 채우기) → 큐 처리
```

- 중앙 감시 데몬이 없다. **상태를 읽는 쪽이 이상한 걸 발견하면 직접 고친다**(self-healing reader). 데몬을 두면 "그 데몬은 누가 살리나"라는 문제가 또 생긴다.
- 기다리는 사람이 있는 한 복구는 반드시 일어난다. 아무도 기다리지 않으면 다음 `thread_read`나 `thread_send` 때 복구된다.
- 여러 watch가 동시에 발견해도 seat 잠금으로 runner는 하나만 뜬다.
- 5초 재검사가 필요한 이유: 파일 알림은 플랫폼에 따라 빠질 수 있고, **runner가 죽는 사건 자체는 파일을 바꾸지 않는다**(내 추론).
- "폴링 금지"와의 차이: 금지 대상은 **caller(LLM)의 비싼 폴링**이다. watch 안의 재검사는 로컬 파일 몇 개를 읽는 정도라 싸다.

### 7. "5초 안에 결과가 없으면 죽은 걸로 보나?" → 아니다

> 의문: 결과 없는 turn은 그냥 작업 중이거나 모델 응답을 기다리는 중일 수도 있잖아?

- 5초는 **확인 주기**일 뿐 제한 시간이 아니다. 판단 기준은 시간이 아니라 **runner 프로세스가 살아 있는지**다.
- runner는 lock 파일에 **pid와 시작 시각**을 적는다. `isLive()`는 둘이 모두 맞아야 같은 프로세스로 인정한다(pid 재사용 대비).
- 40분째 모델을 기다리는 turn도 runner가 살아 있으면 running이다.
- **확실히 죽었을 때만** lock을 넘겨받는다("provably gone"). 확인할 수 없으면 살아 있는 것으로 친다. 막 시작해서 아직 pid를 적기 전의 runner에게는 launch grace를 준다.
  - 살아 있는데 죽었다고 판단하면 → 멀쩡한 runner를 죽이고 둘이 같은 대화에 쓴다 (되돌릴 수 없음)
  - 죽었는데 살아 있다고 판단하면 → 복구가 늦어질 뿐이다
  - 그래서 되돌릴 수 없는 쪽을 피한다.

### 8. 다른 머신: Link와 route (`references/link.md`)

- Link = `hello`, `call`, `subscribe`, `close` 네 함수. **로컬 호출도 local link를 지나간다.** `FAP_DRIVERS_LINK_STRICT=1`이면 로컬도 JSON으로 직렬화해서 원격처럼 검사한다.

| route | 방식 | 언제 |
|---|---|---|
| local | 같은 프로세스 안의 함수 호출 | 내 머신 |
| per-call | 호출마다 원격 명령 하나 | herdr-core로만 닿을 때 (명령이 끝나야 출력을 주니 파이프를 유지할 수 없음) |
| pipe | 오래 유지되는 JSON-RPC 파이프 (`cli.ts link serve`) | ssh, `links.json`의 명령(docker exec 등), 직접 넘긴 provider |

- route는 caller마다 처음 한 번 고르고 10분 동안 유지한다.
- **호출을 보내기 전에** 실패했을 때만 다른 route로 넘어간다. 보낸 뒤에 실패하면 다시 보내지 않는다(이미 실행됐을 수 있음).
- 원격 thread는 그 머신의 host가 관리한다. 주소는 `device/<전체 id>`. watch_command는 내 머신에서 돈다.
- `hc` = herdr-core의 CLI/소켓 API(herdr-core 0.1.23 OpenRPC 스키마 사용). 터미널 surface와 per-call route에 쓴다. `hc`가 없고 `ssh`가 있으면 ssh로 간다.
  - 이 머신에는 `herdr`는 있지만 `hc`는 PATH에 없다. herdr 앱과 herdr-core의 정확한 관계는 확인하지 못했다.

### 9. 권한: 머신 주인이 거는 두 개의 상한 (`core/env-secrets/access.ts`)

```json
// ~/.config/fap-drivers/access.json (그 머신에)
{ "access": "operate", "preset_ceiling": "auto" }
```

| 상한 | 제한하는 것 | 값 |
|---|---|---|
| `access` | 받아 줄 op | `read` < `operate`(install 제외) < `full` |
| `preset_ceiling` | 이 머신의 agent가 가질 최대 권한 | `read-only` < `accept-edits` < `auto` < `full-access` |

- **caller는 상한을 옮길 수 없다.** 설정 파일 경로는 host 자신의 환경 변수에서만 읽는다.
- **fail closed.** 파일이 깨져 있으면 가장 좁은 권한(`read`/`read-only`)이 된다.
- 매 호출마다 새로 읽는다. 고치면 바로 적용된다.
- caller 쪽도 원격 host의 `hello`를 보고, 거절될 호출은 보내기 전에 거절한다.

#### 우회로 차단
`preset_ceiling`이 full-access 미만이면 다음도 이름만 보고 거절한다.

| 우회로 | 위험 |
|---|---|
| `extra_args` | 명령줄 끝에 그대로 붙는다 → `--permission-mode auto --dangerously-skip-permissions` |
| `checks` | runner가 `/bin/sh -c`로 직접 실행한다. agent 권한과 무관하게 아무 셸 명령이나 돌릴 수 있다 |
| `CLAUDE_CONFIG_DIR`, `CODEX_HOME`, `FAP_PRESET`, 모델 오버라이드 | agent가 읽는 설정 폴더를 바꿔치기해서 플래그 없이 우회한다 |

- 환경 변수는 허용 목록이 아니라 **금지 목록**이다. 자격 증명은 이름이 제각각이라 허용 목록을 만들 수 없기 때문이다.
- 교훈: **보안 검사는 라벨(preset 이름)이 아니라, 최종 실행 결과에 영향을 주는 모든 입력을 봐야 한다.**

## 정리

- fap-drivers는 **제각각인 에이전트(CLI, SDK, 서버, TUI)를 하나의 thread API로 정규화하는 번역기 + 프로세스 관리자**다.
- 드라이버를 순수 reducer로 만들어서 판단과 부수 효과를 분리했고, 덕분에 진짜 에이전트 없이 까다로운 타이밍까지 결정적으로 테스트한다.
- 장애 처리의 일관된 원칙:
  - 모르는 건 모른다고 표시한다 (`lost`, `uncertain`, `unanswered`)
  - 쓰기는 자동으로 다시 하지 않는다
  - 애매하면 되돌릴 수 없는 실수를 피하는 쪽으로 판단한다 (살아 있다고 간주, 잠금 공백 방지, fail closed)
  - caller를 깨우는 신호는 절대 잃어버리지 않는다 (빠진 `turn_ended` 채우기)
- 아키텍처 원칙(관문 하나, 환경 변수는 경계에서만)을 **lint로 강제**하는 방식은 큰 TS 코드베이스에서 따라 할 만하다.

## 참고

- https://github.com/sisyphuslabs/fap-drivers
- 프로토콜 노트: [FAP](./fap.md)
- 저장소의 `references/sdk.md`, `references/link.md`, `references/harnesses.md`
