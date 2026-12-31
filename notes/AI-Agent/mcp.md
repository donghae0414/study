# MCP (Model Context Protocol)와 MCP Apps

> 작성일: 2027-01-01
> 키워드: MCP, JSON-RPC, stdio, Streamable HTTP, MCP Apps, MCP-UI, ui://, _meta, iframe, postMessage

## 배경

[FAP](./fap.md)를 공부한 뒤 에이전트 관련 프로토콜에 또 뭐가 있는지 훑어봤다.
누가 누구와 통신하는지로 나누면 MCP는 **에이전트 ↔ 도구/데이터** 자리다 (FAP는 오케스트레이터 ↔ 에이전트, ACP는 에디터 ↔ 에이전트, A2A는 에이전트 ↔ 에이전트).
그중 MCP를 먼저 봤다. "JSON-RPC 위에서 stdio, HTTP로 동작한다"는 말이 무슨 뜻인지, 채팅창에 UI를 띄우는 MCP Apps가 어떻게 동작하는지가 질문이었다.

## 내용

### 1. 두 층: 메시지 형식과 전송 방식

MCP 명세는 **무슨 말을 주고받는지**(JSON-RPC)와 **그 말을 어떻게 전달하는지**(stdio, HTTP)를 나눠서 정한다.

#### JSON-RPC: 메시지 형식

원격 함수 호출을 JSON으로 적는 규칙이다.

```json
// 요청
{"jsonrpc":"2.0", "id":1, "method":"tools/call", "params":{"name":"get_weather","arguments":{"city":"Seoul"}}}

// 응답
{"jsonrpc":"2.0", "id":1, "result":{"content":[{"type":"text","text":"맑음 3도"}]}}
```

| | REST | JSON-RPC |
|---|---|---|
| 무엇을 할지 | URL + HTTP 메서드 (`POST /tools/get_weather`) | 본문의 `method` 필드 (`"tools/call"`) |
| 요청과 응답 짝 맞추기 | HTTP 연결 하나가 요청 하나에 대응 | `id` 필드 |
| 에러 | HTTP 상태 코드 | 본문의 `error` 객체 |

메시지 안에 필요한 정보가 다 들어 있어서 **HTTP가 없어도 된다.** JSON 한 줄을 보낼 수 있는 통로면 어디로든 보낼 수 있다.

#### 전송 방식

- **stdio**: 클라이언트가 MCP 서버를 **자식 프로세스로 실행**하고, stdin에 JSON 한 줄을 쓰면 요청, stdout에 찍힌 JSON 한 줄이 응답이다. 포트, 네트워크, 인증이 없고 같은 머신에서만 동작한다. Claude Code 설정에서 `"command": "npx", "args": [...]`로 적는 MCP 서버가 이 방식이다.
- **HTTP (Streamable HTTP)**: 원격 웹 서버다. 같은 JSON-RPC 메시지를 `POST /mcp` 본문에 담는다. 엔드포인트는 하나이고, 할 일은 URL이 아니라 `method`가 정한다. 서버가 계속 보내야 하면 응답을 SSE 스트림으로 연다. 원격이라 OAuth 인증이 붙는다.

> Kafka에서 메시지 스키마와 전송 수단이 분리된 것과 같다. 서버 로직은 `tools/call` 처리 하나로 두고 앞단의 전송 방식만 갈아 끼운다.
> FAP의 `{"type":"hello","id":"h1","fap":1}`도 JSON을 줄 단위로 stdio에 흘리는 같은 패턴이었다.

### 2. MCP Apps: 도구 결과를 채팅창 안에 화면으로

기본 MCP 도구는 텍스트나 JSON만 돌려주고 에이전트가 그걸 글로 설명한다. 항공편 비교표나 좌석 배치도처럼 화면이 나은 경우를 위해 **도구가 화면(HTML)까지 제공해서 채팅창 안에 띄우는** 확장이 나왔다.

흐름: MCP-UI(커뮤니티) → OpenAI Apps SDK(MCP 위에 같은 아이디어) → **MCP Apps**(MCP 공식 확장으로 표준화).

#### 일반 도구 정의에 `_meta`가 붙은 모양

```json
{
  "name": "get_flights",
  "description": "출발지, 도착지, 날짜로 항공편을 검색한다",
  "inputSchema": { "type": "object", "properties": { "from": {"type":"string"}, "to": {"type":"string"}, "date": {"type":"string"} } },
  "_meta": { "ui": { "resourceUri": "ui://flights/table" } }
}
```

- `name`, `description`, `inputSchema`는 일반 도구와 같다. 모델은 이 세 개로 도구를 고른다.
- `_meta`는 MCP가 원래 마련해 둔 확장용 빈칸이다. HTTP 커스텀 헤더처럼 이해하는 쪽만 읽는다. UI를 모르는 호스트(예: 터미널 CLI)는 무시하고 평범한 도구로 쓴다.
- 새 메시지를 크게 만들지 않고 **기존 도구 + 기존 리소스(`resources/read`) + `_meta` 연결고리**로 얹은 확장이다.

#### HTML은 MCP 서버가 직접 준다

`ui://`는 웹 주소가 아니라 **MCP 서버 안의 리소스 이름**이다. 별도 웹 서버에 올릴 필요가 없다. stdio 로컬 서버여도 된다.

```json
// 호스트 → 서버
{"jsonrpc":"2.0","id":5,"method":"resources/read","params":{"uri":"ui://flights/table"}}
// 서버 → 호스트
{"jsonrpc":"2.0","id":5,"result":{"contents":[{"uri":"ui://flights/table","mimeType":"text/html...","text":"<html>...</html>"}]}}
```

호스트는 샌드박스 iframe에서 외부 접속을 막기 때문에, JS/CSS는 HTML 하나에 번들링해서 넣는 게 흔하다. 아니면 허용할 도메인을 메타데이터로 선언한다.

#### 전체 흐름

```
[연결 시]
client → server: tools/list
server → client: get_flights { ..., _meta.ui.resourceUri: "ui://flights/table" }
                 ← 결과가 아니라 "정의"에서 화면 URI를 알게 됨

[미리 받기 (선택)]
client → server: resources/read ui://flights/table → HTML 캐시

[도구 호출 시]
client → server: tools/call get_flights {...}
server → client: result (data만)
client: HTML을 iframe에 띄움 → postMessage(JSON-RPC)로 data 전달 → iframe 안의 JS가 그림
```

- 화면을 받아 오고 띄우는 건 전부 **클라이언트(호스트)** 의 일이다. 서버는 URI를 적어 두고 HTML을 내주기만 한다.
- URI가 정의에 있어서 호출 전에 HTML을 미리 받아 **검사, 캐시**할 수 있다.
- 데이터를 채우는 건 호스트(템플릿 엔진)가 아니라 **HTML 안의 JS**다. 버튼을 누르면 이 JS가 호스트를 거쳐 도구를 다시 호출하고 스스로 갱신한다.
- iframe 샌드박스 덕분에 남의 코드가 채팅 앱의 쿠키나 화면을 건드리지 못한다. 화면은 호스트에게 **요청만** 할 수 있다 (API 게이트웨이를 거쳐서만 백엔드에 접근하는 구조).
- JSON-RPC 형식은 그대로 두고 통로만 `postMessage`로 바뀐다. 1번의 "형식과 전송의 분리"가 여기서도 반복된다.

| | 웹 서비스 | MCP Apps |
|---|---|---|
| 화면 코드 | 미리 배포된 HTML/JS | `ui://` 리소스 |
| 데이터 | API 응답 JSON | 도구 결과 |
| 버튼 클릭 → | API 호출 | 호스트를 거친 도구 호출 |

#### 에이전트는 "보여 주기"용 도구를 고르는 게 아니다

에이전트는 평소처럼 **처리 목적**(검색, 계산)으로 도구를 고르고, 화면을 띄울지는 호스트가 `_meta`를 보고 정한다. 결과는 두 갈래로 간다.

| 받는 쪽 | 받는 것 | 용도 |
|---|---|---|
| 모델 | 데이터 | 추론, 다음 행동 결정 |
| 사람 | `ui://` 화면 + 같은 데이터 | 보기, 클릭 |

응용으로 보여 주기 자체가 목적인 도구(`show_route_map`)나, 화면 안에서만 호출되고 모델에게는 숨기는 화면 전용 도구(가시성 설정)도 만들 수 있다.

#### MCP-UI (초기 방식)와의 차이

MCP-UI는 도구 **결과 안에** UI 리소스를 직접 담았다: HTML 코드(`text/html`), 외부 URL(`text/uri-list`), 또는 remote-dom(호스트가 자기 컴포넌트로 그림).

| | 결과에 담기는 것 | HTML의 위치 |
|---|---|---|
| MCP-UI | HTML 코드 또는 외부 URL | 결과 안 / 외부 웹 |
| MCP Apps | 데이터만 | 도구 정의에 미리 선언된 `ui://` 리소스 |

결과마다 화면이 달라야 하면(에이전트가 그때그때 생성) MCP-UI 방식이 유연하지만, 호스트가 미리 검사하거나 캐시하기 어렵다.

## 정리

- MCP는 **메시지 형식(JSON-RPC)** 과 **전송(stdio, HTTP)** 을 분리했다. 같은 서버 로직을 로컬 자식 프로세스로도, 원격 웹 서버로도 쓸 수 있다.
- MCP Apps는 "프론트엔드 앱을 미리 배포해 두고 API로 데이터를 받아 그리는" 평범한 웹 구조를 MCP 안으로 옮긴 것이다. API 서버 자리에 MCP 서버, 브라우저 자리에 채팅 앱 안의 iframe이 있다.
- 도구 정의에 화면을 고정해 두는 대신 검사와 캐시가 가능해지고, UI를 모르는 호스트에서도 같은 도구가 그대로 동작한다.

> 확인 안 된 부분: 이번 공부는 에이전트의 기존 지식으로 대화했고 공식 명세를 직접 읽지 않았다. `_meta.ui.resourceUri` 필드 이름, MIME 타입, CSP/가시성 필드 이름, MCP Apps가 정식 명세에 들어갔는지는 최신 문서로 확인해야 한다. (OpenAI Apps SDK는 같은 역할을 `_meta["openai/outputTemplate"]`로 썼던 것으로 안다.)

## 참고

- https://modelcontextprotocol.io
- https://mcpui.dev
