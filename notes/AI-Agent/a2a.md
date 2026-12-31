# 에이전트 프로토콜: ACP, AG-UI, A2A

> 작성일: 2027-01-01
> 키워드: ACP, AG-UI, A2A, Agent Card, Task, Artifact, contextId, AgentExecutor, LangGraph Agent Server, protocol binding, JSON-RPC, gRPC, HTTP/2

## 배경

[FAP](./fap.md)를 공부한 뒤 에이전트 관련 프로토콜에 또 뭐가 있는지 훑어봤다. [MCP](./mcp.md)는 따로 정리했고, 여기서는 그다음에 본 것들을 묶는다.
에디터/사람 ↔ 에이전트 쪽의 ACP와 AG-UI를 짧게 보고, 에이전트 ↔ 에이전트 쪽의 A2A는 v1.0.1 명세(`a2aproject/A2A` 태그 `v1.0.1`)를 직접 읽었다.
A2A 바인딩 이야기에서 gRPC와 HTTP/2까지 이어졌다.

누가 누구와 통신하는지로 나눈 지도:

| | 호출자 | 사람이 보나 | 핵심 관심사 |
|---|---|---|---|
| MCP | 에이전트 → 도구 | 상관없음 | 도구 노출 |
| ACP (Zed) | 에디터 → 코딩 에이전트 | 봄 | 대화형 UX, 권한 승인 |
| AG-UI | 에이전트 백엔드 → 내 웹 프론트 | 봄 | 이벤트 스트리밍, 상태 동기화 |
| FAP | 오케스트레이터 → 코딩 에이전트 | 안 봄 | receipt, 복구, writes lock |
| A2A | 에이전트 → 에이전트 (조직 간) | 안 봄 | 발견, Task 위임 |

> ACP라는 약어가 셋이다: Agent Client Protocol(Zed), Agent Communication Protocol(IBM, A2A로 합쳐졌다고 알고 있음), Agentic Commerce Protocol(OpenAI+Stripe). 여기서 ACP는 Zed 것.

## 내용

### 1. ACP (Agent Client Protocol): 에디터 ↔ 코딩 에이전트

**LSP의 에이전트 버전.** 에디터 하나가 코딩 에이전트 여럿(Claude Code, Gemini CLI, Codex)을 같은 방식으로 붙인다. JSON-RPC over stdio로 에디터가 에이전트를 자식 프로세스로 띄우고, **양쪽이 서로를 호출한다.**

```
에디터 → 에이전트   initialize, session/new, session/prompt, session/cancel
에이전트 → 에디터   session/update               (메시지 조각, tool call 진행, 계획)
                    session/request_permission   ← "이 파일 수정해도 될까요?"
                    fs/read_text_file, fs/write_text_file
```

`request_permission`이 핵심이다. **사람이 화면 앞에 있다는 전제**가 프로토콜에 들어 있다. FAP와 대상(코딩 에이전트)은 같고 전제가 반대다.

| | ACP | FAP |
|---|---|---|
| 부리는 쪽 | 에디터 + 사람 | 오케스트레이터 프로그램 |
| 연결 | 붙잡고 스트리밍 | 끊고 receipt, 로그, 파일로 |
| 위험한 작업 | 사람에게 승인 요청 | 미리 선언(`writes`), 판단은 caller |

#### 의문: Read를 `fs/read_text_file`로 바꾸려면 Claude Code를 고쳐야 하지 않나?

→ 아니다. 어댑터(`agentclientprotocol/claude-agent-acp`, 커밋 `02127c5`) 코드를 확인했다.

- `fs/*`는 **의무가 아니라 에디터가 `clientCapabilities`로 제공하는 선택 기능**이다. ACP가 요구하는 건 "무엇을 하는지 보고하라(`session/update`)"와 "위험하면 물어봐라(`request_permission`)"다.
- 실제로 지금 어댑터는 Read/Write를 바꾸지 않는다. `readTextFile`/`writeTextFile`은 단순 패스스루 래퍼뿐이고, `disallowedTools`로 끄는 건 `AskUserQuestion`(에디터가 폼을 지원하지 않을 때)뿐이다. **Claude Code는 평소처럼 디스크를 직접 읽고 쓴다.**
- 수정 없이 되는 이유는 **Claude Agent SDK의 확장 지점** 때문이다.

| SDK 확장 지점 | 어댑터가 하는 일 |
|---|---|
| `canUseTool` 콜백 | 권한이 필요한 도구 → ACP `requestPermission` (`src/v2/permissions.ts`) |
| `hooks` (PreToolUse) | Edit/Write 직전에 patch를 계산해 diff 미리보기로 보냄, 결정은 안 함 (`src/v2/file-preview.ts`) |
| 스트리밍 메시지 | SDK 메시지 → `session/update` (`src/sdk-to-acp.ts`) |
| `tools`, `disallowedTools` | 내장 도구 켜고 끄기 |

- 터미널도 에이전트가 직접 실행하고 에디터에는 출력만 보여 주는 display-only terminal로 보고한다 (`src/v2/terminal.ts`).
- 정말 바꾸고 싶다면: `disallowedTools`로 내장 Read를 끄고, 같은 역할의 도구를 인프로세스 MCP 서버로 등록해 그 안에서 `fs/read_text_file`을 부르면 된다.
- 반대로 **SDK 없이 CLI 바이너리만 있는 에이전트**라면 가로챌 구멍이 없으니 에이전트를 고쳐야 한다 (Gemini CLI처럼 ACP를 내장하는 이유).

> fap-drivers 드라이버와 같은 구조다. 본체는 그대로 두고 공식 SDK가 열어 준 구멍(콜백, 훅, 이벤트 스트림)에서 번역만 한다.

### 2. AG-UI: 에이전트 백엔드 ↔ 내 웹 프론트

CopilotKit이 만들었다. 프론트가 HTTP POST로 실행을 요청하면 SSE 이벤트 스트림이 온다.

```
POST /agent  { threadId, runId, messages, tools, state }
← RUN_STARTED
← TEXT_MESSAGE_START / TEXT_MESSAGE_CONTENT / TEXT_MESSAGE_END
← TOOL_CALL_START / TOOL_CALL_ARGS / TOOL_CALL_END
← STATE_DELTA  [{"op":"replace","path":"/cart/count","value":3}]   ← JSON Patch
← RUN_FINISHED
```

- 이벤트 종류가 정해져 있어서 백엔드 프레임워크(LangGraph, CrewAI ...)가 달라도 프론트 코드는 같다.
- 상태는 `STATE_SNAPSHOT` + `STATE_DELTA`. 이벤트 소싱의 스냅샷 + 이벤트와 같다.
- 프론트가 "브라우저에서 실행할 도구"를 넘기면 에이전트가 그걸 부를 수 있다 (승인 모달 등).

| | 화면은 누구 것 | 통신 대상 |
|---|---|---|
| MCP Apps | 남의 채팅 앱 안의 내 위젯 | 호스트 ↔ 내 MCP 서버 |
| AG-UI | 내 웹앱 자체 | 내 프론트 ↔ 내 에이전트 백엔드 |
| ACP | 에디터 | 에디터 ↔ 로컬 코딩 에이전트 |

### 3. A2A: 에이전트 ↔ 에이전트

서로 다른 프레임워크, 언어, 회사의 에이전트가 **상대의 내부 상태, 메모리, 도구를 몰라도**(Opaque Execution) 일을 맡기고 받는다. 오래 걸리는 작업과 중간에 사람이 끼는 상황이 기본 가정이다(Async First).
MCP 도구가 **함수**라면 A2A 상대는 **동료**다: 자연어로 맡기고, 오래 걸리고, 되묻기도 한다.

#### 명세의 3층 구조 (1.3장)

```
Layer 1  데이터 모델     Task, Message, Part, Artifact, AgentCard, Extension
Layer 2  추상 동작       SendMessage, GetTask, ListTasks, CancelTask, SubscribeToTask ...
Layer 3  프로토콜 바인딩  JSON-RPC / gRPC / HTTP+REST / 커스텀
```

- 정본은 **`a2a.proto` 하나**다. 문서와 JSON 스키마는 파생물이고 SDK는 proto에서 생성해야 한다(1.4장).
- MCP의 "메시지 형식과 전송 분리"를 한 층 더 나눈 것이다.

| 동작 | JSON-RPC / gRPC | REST |
|---|---|---|
| 메시지 보내기 | `SendMessage` | `POST /message:send` |
| 스트리밍 | `SendStreamingMessage` | `POST /message:stream` |
| Task 조회 / 목록 | `GetTask` / `ListTasks` | `GET /tasks/{id}` / `GET /tasks` |
| 취소 | `CancelTask` | `POST /tasks/{id}:cancel` |
| 다시 구독 | `SubscribeToTask` | `POST /tasks/{id}:subscribe` |
| 웹훅 설정 CRUD | `*TaskPushNotificationConfig` | `/tasks/{id}/pushNotificationConfigs` |

> v0.3에서는 `message/send`, `tasks/resubscribe` 같은 이름이었다. v1.0에서 PascalCase로 바뀌고 `ListTasks`가 생겼다.

#### 핵심 개념과 FAP 대응

| 개념 | 뜻 | FAP에서 비슷한 것 |
|---|---|---|
| Agent Card | 자기소개 JSON. `https://{도메인}/.well-known/agent-card.json` | `harness` 이름 + 설정 |
| Message | 대화 한 번. `role`, Part 여러 개 | `thread_send`의 message |
| Task | 일의 단위. 상태 머신 | turn |
| Part | 텍스트, 파일 참조, 구조화 데이터 | |
| Artifact | **산출물**. 대화와 분리 | result.json |
| Context (`contextId`) | 관련 Task를 묶음 | thread |
| Streaming / Push Notification | SSE / 웹훅 POST | watch_command / (없음) |

#### Task 상태 (proto `enum TaskState`)

```
SUBMITTED → WORKING → COMPLETED / FAILED / CANCELED / REJECTED   종료: 더 이상 메시지를 못 받음
                    → INPUT_REQUIRED / AUTH_REQUIRED             중단: 답을 보내면 재개
```

`SendMessage`는 **즉시 반환**해야 한다(MUST). 응답은 Task일 수도, 가벼운 답이면 Task 없이 Message일 수도 있다. FAP `thread_send`가 receipt를 즉시 주는 것과 같은 발상이지만, FAP는 항상 turn을 만든다.

#### 예제 (6장, REST 바인딩)

기본 실행:
```json
// 요청 POST /message:send
{ "message": { "role": "ROLE_USER", "parts": [{"text": "What is the weather today?"}], "messageId": "msg-uuid" } }
// 응답
{ "task": { "id": "task-uuid", "contextId": "context-uuid",
            "status": {"state": "TASK_STATE_COMPLETED"},
            "artifacts": [{ "artifactId": "artifact-uuid", "name": "Weather Report",
                            "parts": [{"text": "Today will be sunny with a high of 75°F"}] }] } }
```
- Part에 `type` 필드가 없다. 어떤 키(`text`, ...)가 있느냐로 종류가 정해진다 (proto `oneof`).
- `messageId`는 클라이언트가, Task `id`와 `contextId`는 서버가 만든다.
- 답은 Message가 아니라 **Artifact**에 담긴다. `status.message`는 "진행 중" 같은 대화용.

스트리밍 (`POST /message:stream`, SSE):
```
data: {"task": {"id": "task-uuid", "status": {"state": "TASK_STATE_WORKING"}}}
data: {"artifactUpdate": {"taskId": "task-uuid", "artifact": {"parts": [{"text": "# Climate Change Report\n\n"}]}}}
data: {"statusUpdate": {"taskId": "task-uuid", "status": {"state": "TASK_STATE_COMPLETED"}}}
```
Task가 먼저, 그다음 업데이트. 산출물은 조각으로 온다. 종료 상태면 서버가 스트림을 닫는다.

멀티턴:
```
① client: "Book me a flight"                    (messageId: msg-1)
② server: Task { state: INPUT_REQUIRED, status.message: "어디서 어디로 가세요?" }
③ client: "From San Francisco to New York"      (messageId: msg-2, taskId: task-uuid)
```
- 되물을 때 Task를 끝내지 않고 **멈춘다.** 같은 `taskId`로 답하면 이어진다.
- 끝난 Task에 보내면 에러다. 후속 작업은 같은 `contextId`로 **새 Task**.

| | FAP | A2A |
|---|---|---|
| 에이전트가 되묻기 | turn이 끝나고 질문이 결과에 담김 → 다음 turn | Task가 `INPUT_REQUIRED`로 멈춘 채 → 같은 Task로 답 |
| 단위 | turn = 주고받기 | Task = 일 |
| 끝난 걸 아는 방법 | receipt + watch, 웹훅 없음 | 스트림, 폴링(`GetTask`), **웹훅 push** |

FAP는 "caller에게 받을 주소가 없고 이미 떠났을 수 있다"고 웹훅을 뺐다. A2A는 caller도 서버로 떠 있는 서비스라고 전제하니 웹훅이 자연스럽다. 같은 "오래 걸리는 위임" 문제를 로컬 CLI냐 인터넷 서비스냐에 따라 다르게 풀었다.

#### SDK의 정체

SDK를 붙인다고 에이전트끼리 알아서 대화하지 않는다. **SDK는 배관(HTTP 서버/클라이언트, 직렬화, Task 저장, SSE, 웹훅)만 한다.** gRPC 라이브러리가 서버 뼈대와 stub은 주지만 비즈니스 로직은 내가 채우는 것과 같다.

```
HTTP 요청 ─▶ [SDK] 라우트: agent-card.json 제공, JSON-RPC/REST 파싱
            ─▶ [SDK] DefaultRequestHandler: capability 확인, TaskStore, 스트리밍/재구독
            ─▶ [내 코드] AgentExecutor.execute(context, event_queue) / cancel(...)
```

| | 하는 일 |
|---|---|
| 명세 | 메시지 모양과 Task 규칙 |
| SDK | 규칙대로 HTTP를 주고받는 배관 |
| 내 코드 | 상대 찾기, 언제 맡길지(A2A 클라이언트를 LLM 도구로 감싸기), 받은 일 처리(`AgentExecutor`) |

공식 구현은 `github.com/a2aproject`에 있다: SDK(`a2a-python`, `a2a-js`, `a2a-go`, `a2a-java`, `a2a-dotnet`, `a2a-rs`), `a2a-samples`, `a2a-inspector`/`a2a-cli`(디버깅), `a2a-tck`(적합성 테스트). FAP처럼 host 프로그램 하나가 아니라 **각 에이전트가 가져다 쓰는 라이브러리**다. 중간 관리자 없이 서로 직접 부르기 때문이다.

#### 예: LangChain `create_agent`를 AgentExecutor로 감싸기

공식 helloworld 샘플(v1 SDK API)을 따라 쓴 예시 (실행해 보지는 않았다):

```python
from a2a.helpers import get_message_text, new_task_from_user_message, new_text_message, new_text_part
from a2a.server.agent_execution import AgentExecutor, RequestContext
from a2a.server.events import EventQueue
from a2a.server.tasks import TaskUpdater
from a2a.types import TaskState
from langchain.agents import create_agent
from langgraph.checkpoint.memory import MemorySaver

agent = create_agent(model="openai:gpt-4.1-mini", tools=[...], checkpointer=MemorySaver())

class LangChainAgentExecutor(AgentExecutor):
    async def execute(self, context: RequestContext, event_queue: EventQueue) -> None:
        task = context.current_task
        if not task:
            task = new_task_from_user_message(context.message)
            await event_queue.enqueue_event(task)
        updater = TaskUpdater(event_queue=event_queue, task_id=task.id, context_id=task.context_id)
        await updater.update_status(state=TaskState.TASK_STATE_WORKING, message=new_text_message("처리 중..."))

        result = await agent.ainvoke(
            {"messages": [{"role": "user", "content": get_message_text(context.message)}]},
            config={"configurable": {"thread_id": task.context_id}},   # contextId = thread_id
        )
        await updater.add_artifact(parts=[new_text_part(text=result["messages"][-1].content, media_type="text/plain")])
        await updater.update_status(state=TaskState.TASK_STATE_COMPLETED)

    async def cancel(self, context, event_queue) -> None:
        raise NotImplementedError
```

- 내가 짠 건 사실상 **A2A Message → LangChain 입력, LangChain 출력 → Artifact** 두 줄이다.
- **`contextId`를 LangGraph `thread_id`로** 쓰는 게 연결 고리다.
- LangChain 에이전트에는 "되묻는 중"이라는 개념이 없다. 공식 langgraph 샘플은 `response_format`으로 `{status: input_required | completed | error}`를 모델이 직접 말하게 해서 `INPUT_REQUIRED`를 만든다.
- 공식 langgraph 샘플은 아직 v0.3 API(`TaskState.working`, `a2a.utils`)이고 helloworld는 v1 API(`TaskState.TASK_STATE_WORKING`, `a2a.helpers`)다. 섞어 보면 헷갈린다.

#### LangGraph API로 서빙 중이면: 이미 A2A 에이전트다

LangGraph Agent Server(`langgraph-api >= 0.4.21`)에 A2A 엔드포인트가 **내장**돼 있다. handler나 route를 추가할 필요가 없다.

- `POST /a2a/{assistant_id}`, 카드는 `GET /.well-known/agent-card.json?assistant_id=...`로 자동 생성
- 서버가 위 AgentExecutor 역할을 한다: `contextId` → `thread_id`(그래서 UUID여야 함), Part → state `messages`(그래서 state에 `messages` 키 필수)
- 그래프의 **`interrupt()` → `INPUT_REQUIRED`** 로 자동 연결되고, 같은 `taskId`로 답하면 재개된다
- v1.0 JSON-RPC + v0.3 메서드 이름 일부. `A2A-Version: 1.0` 헤더로 v1 응답 형식 선택
- 아직 안 되는 것: `SubscribeToTask`, 웹훅 push, gRPC/REST 바인딩. `SendMessage`는 기본이 blocking이고 `returnImmediately: true`면 즉시 받고 `GetTask`로 폴링
- 끄기: `langgraph.json`의 `"http": {"disable_a2a": true}`

### 4. 바인딩, gRPC, HTTP/2

#### 바인딩 = 같은 동작을 어떤 모양의 요청으로 보내느냐

```http
# JSON-RPC: 엔드포인트 하나, 할 일은 본문 method
POST /a2a/abc
{"jsonrpc":"2.0","id":1,"method":"SendMessage","params":{"message":{...}}}

# REST: 할 일은 URL + HTTP 메서드
POST /message:send
{"message":{...}}
```
```python
# gRPC: .proto에서 생성한 함수 호출
stub.SendMessage(SendMessageRequest(message=Message(...)))
```

| | JSON-RPC | REST | gRPC |
|---|---|---|---|
| 동작 구분 | 본문 `method` | URL + HTTP 메서드 | 생성된 함수 이름 |
| 데이터 | JSON | JSON | protobuf 바이너리 |
| 스트리밍 | SSE | SSE | gRPC 서버 스트리밍 |

내용과 의미는 같고 봉투만 다르다(5.1장 기능 동등성). 클라이언트는 Agent Card의 `supportedInterfaces`를 보고 고른다. LangGraph가 JSON-RPC만 지원한다는 건 **입구가 하나라는 뜻**이고, SDK 클라이언트는 카드를 보고 알아서 맞춘다. gRPC/REST만 말하는 클라이언트만 못 붙는다.

#### gRPC

결국 **호스트:포트로 TCP 연결을 맺고 HTTP/2 POST를 보내는 것**이다. 겉은 함수 호출, 속은 이렇다.

```
POST /a2a.v1.A2AService/SendMessage
content-type: application/grpc
body: [5바이트 길이 헤더][protobuf 바이너리]
결과 상태는 응답 끝의 trailer 헤더 grpc-status
```

- `.proto` 계약에서 클라이언트 stub과 서버 뼈대를 생성한다. 오타나 타입 불일치가 컴파일 때 잡힌다.
- 채널(연결)을 한 번 열어 두고 그 위에서 호출 여러 개를 동시에 보낸다.
- 스트리밍 4종: 단방향, 서버 스트리밍(A2A `SendStreamingMessage`), 클라이언트 스트리밍, 양방향.
- 바이너리라 작고 빠르지만 curl로 못 찌른다(`grpcurl` 필요). 브라우저에서 직접 쓰기 어려워 **서버끼리 내부 통신**에 주로 쓴다.
- 클라이언트에 이름 해석과 로드밸런싱이 내장돼 있다 (`dns:///agent.internal:50051`).

#### HTTP/2는 REST가 아니다

- **HTTP/1.1, HTTP/2** = 선 위에서 바이트를 어떻게 보내느냐(전송 규격).
- **REST** = URL을 자원으로 보고 메서드로 다루자는 **API 설계 스타일**.
- 그래서 조합 가능하다: REST는 HTTP/1.1이든 HTTP/2든 올라간다. gRPC는 HTTP/2를 필수로 쓰지만 REST 스타일은 아니다.

HTTP/2에서 바뀐 것(의미는 HTTP/1.1과 같고 포장만 다름):
- 텍스트 대신 **바이너리 프레임**(헤더 프레임, 데이터 프레임)
- 프레임마다 **스트림 번호** → 연결 하나에 요청 여러 개를 섞어 보냄(멀티플렉싱). HTTP/1.1은 연결 하나에 한 번에 요청 하나라 브라우저가 연결을 여러 개 연다.
- 헤더 압축(HPACK), 응답 끝 헤더(trailer)

#### 내 코드부터 TCP까지 전부 보내는 쪽에서 일어난다

```
[보내는 쪽]
① 내 코드          stub.SendMessage(req)         ← 내가 쓰는 건 이것뿐
② 생성된 stub      protobuf 직렬화
③ gRPC 라이브러리  길이 헤더, 경로/헤더
④ HTTP/2           프레임으로 쪼개고 스트림 번호
⑤ TLS              암호화
⑥ OS 커널 TCP      패킷, 순서 번호, 재전송
⑦ 네트워크 카드
        ──── 인터넷 ────
[받는 쪽] ⑦ → ① 역순으로 벗겨 내고 서버의 SendMessage 함수 호출
```

①~⑤는 내 프로세스 안의 라이브러리, ⑥~⑦은 OS와 하드웨어. 각 층은 바로 위아래만 안다. REST(`requests.post`)도 같은 층을 지나고 ②~④의 내용물만 다르다.

## 정리

- 에이전트 프로토콜은 **누가 누구를 부르고, 사람이 보고 있느냐**로 갈린다. ACP와 AG-UI는 사람이 보는 쪽(승인, 스트리밍 UI), FAP와 A2A는 안 보는 쪽(위임, 비동기).
- ACP 어댑터, fap-drivers 드라이버, A2A의 AgentExecutor, LangGraph의 내장 A2A 엔드포인트는 모두 같은 일을 한다: **본체는 그대로 두고 프로토콜 사이를 번역한다.** 차이는 그 번역을 누가 짜느냐다(벤더, 프레임워크, 나).
- A2A는 Task를 "일"의 단위로 본다. 되물어도 일은 안 끝났고(`INPUT_REQUIRED`), 결과는 대화가 아닌 Artifact로 분리한다.
- MCP의 stdio/HTTP 분리, A2A의 바인딩 분리, gRPC 아래의 HTTP/2/TCP까지 전부 **층을 나눠서 한 층만 갈아 끼우는** 같은 발상이다.

> 확인 범위: A2A 명세(v1.0.1), a2a-samples, claude-agent-acp 코드, LangGraph A2A 문서는 직접 읽었다. AG-UI 이벤트 이름과 ACP 메서드 목록, gRPC/HTTP/2 설명은 에이전트의 기존 지식이고 이번에 따로 확인하지 않았다.

## 참고

- A2A 명세 v1.0.1: https://github.com/a2aproject/A2A/blob/v1.0.1/docs/specification.md
- A2A 샘플: https://github.com/a2aproject/a2a-samples
- LangGraph Agent Server A2A: https://docs.langchain.com/langsmith/server-a2a
- Claude ACP 어댑터: https://github.com/agentclientprotocol/claude-agent-acp
- ACP: https://agentclientprotocol.com
- AG-UI: https://docs.ag-ui.com
