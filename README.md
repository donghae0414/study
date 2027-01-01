## study

공부하고 분석한 내용을 쌓아 두는 개인 기록 저장소

### 구조

```
notes/
  <분야>/              # 예: Back-End, DataBase, DevOps, Linux, Network ...
    <주제>.md
    <하위분야>/<주제>.md
    Image/             # 해당 분야 글에서 쓰는 이미지
templates/
  note.md              # 새 글을 쓸 때 복사해서 쓰는 템플릿
```

### 기록 규칙

- 글은 `notes/<분야>/` 아래에 둡니다. 주제가 커지면 하위 폴더로 나눕니다 (예: `notes/DataBase/nosql/redis/`).
- 파일 이름은 짧은 영문 소문자로 씁니다 (예: `b+tree.md`, `isr.md`). 한글 이름도 됩니다.
- 이미지는 같은 분야의 `Image/` 폴더에 두고 상대 경로로 겁니다: `![btree](./Image/btree.png)`
- 새 글을 쓰면 아래 목차에 링크를 한 줄 추가합니다.
- 새 글은 `templates/note.md`를 복사해서 시작합니다.

---

### 목차

#### AI-Agent
- [FAP (For Agent Protocol)](./notes/AI-Agent/fap.md)
- [fap-drivers: FAP 참조 구현](./notes/AI-Agent/fap-drivers.md)
- [TypeClaw 메모리 루프](./notes/AI-Agent/typeclaw-memory.md)
- [TypeClaw 채널과 engagement](./notes/AI-Agent/typeclaw-channel.md)
- [개인 agent 서비스 아키텍처와 microVM 격리](./notes/AI-Agent/personal-agent-architecture.md)
- [Dori: 메시지 전달, Dori mode, 메신저 연동](./notes/AI-Agent/dori-superagent.md)
- [MCP와 MCP Apps](./notes/AI-Agent/mcp.md)
- [에이전트 프로토콜: ACP, AG-UI, A2A](./notes/AI-Agent/a2a.md)

#### Reading
- [로지컬 씽킹](./notes/Reading/logical-thinking.md)

<!-- 분야별로 섹션을 추가하세요. 예:

#### DataBase
- [B+Tree 인덱스 구조](./notes/DataBase/b+tree.md)

-->
