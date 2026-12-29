# TypeClaw 메모리 루프

> 작성일: 2026-12-30
> 키워드: typeclaw, memory, memory-logger, dreaming, fragment, watermark, topic shard, citation-superset, muscle memory, prompt cache

## 배경

에이전트의 메모리와 채널 처리 방식을 공부하려고 `sisyphuslabs/typeclaw`(커밋 `9aef3c9e`)를 봤다. 이 노트는 그중 메모리 부분이다.
TypeClaw는 팀 채팅(Slack, Discord, GitHub PR 등)에 붙어서 일하는 에이전트다. 에이전트 하나에 Docker 컨테이너와 폴더(git 저장소)가 하나씩 있다.
sisyphuslabs 저장소는 원본 `typeclaw/typeclaw`의 fork다. fork에서 한 일은 주로 provider 추가와 failover라서, 메모리 코드는 원본 0.55.0과 같다.

출발한 질문: "프롬프트를 사람이 고치지 않고, 에이전트가 자기 작업에서 배우게 하려면 어떻게 해야 하나?"
쓸모 있는 지식(이 팀의 리뷰 관례, 저 저장소의 배포 버릇)은 너무 상황마다 달라서 시스템 프롬프트에 미리 써 넣을 수 없다.

## 내용

### 1. Observe → Dream → Apply

```
대화 transcript
   │ memory-logger (Observe, 턴이 끝나 idle이 될 때마다)
   ▼
memory/streams/yyyy-MM-dd.jsonl   ← 이벤트 한 줄씩 append
   │ dreaming (Dream, cron 기본 */30 * * * *)
   ▼
memory/topics/<slug>.md           ← topic shard (주제당 파일 하나) + git commit
memory/skills/<name>/SKILL.md     ← muscle memory
   │ Apply (매 턴 자동)
   ▼
다음 프롬프트의 사용자 턴에 주입
```

- 세 단계 모두 서브에이전트나 런타임이 하고, 사람은 끼지 않는다.
- 백엔드로 비유하면 Observe는 append-only 로그(Kafka, WAL), Dream은 compaction, Apply는 정리된 결과를 다음 요청이 읽는 것이다.
- 모든 결과가 git에 커밋되므로 `git log memory/`로 언제 무엇을 배웠는지 볼 수 있고, revert할 수 있다.
- 출처도 남는다. memory-logger는 관찰하는 세션의 역할(role)을 물려받고, dreaming은 cron의 `scheduledByRole`(기본 owner)을 물려받는다.

### 2. stream 한 줄 = 이벤트 하나 (`stream-events.ts`)

한 줄에 들어갈 수 있는 이벤트는 세 종류다 (`type`으로 구분한다).

| type | 뜻 |
|---|---|
| `fragment` | 기억할 만한 사실 한 조각 |
| `watermark` | "이 세션 transcript를 여기까지 읽었다" = consumer offset |
| `legacy_prose` | 옛 버전 메모리를 옮길 때 남은 텍스트 |

fragment의 필드:

```json
{"type":"fragment", "id":"<UUIDv7>", "ts":"...",
 "source":"<세션 id>", "entry":"<transcript 메시지 id>",
 "topic":"...", "body":"...",
 "who":"말한 사람",          // LLM이 채움 (화자가 여럿이라 판단이 필요함)
 "where":{"adapter":"slack", ...}, // 런타임이 채움 (실행 중에 안 바뀜)
 "kind":"explicit",          // memory_remember로 일부러 저장한 경우
 "references":["..."]}
```

- id는 UUIDv7이다. 앞쪽 48비트가 밀리초 타임스탬프라서 **id를 문자열로 정렬하면 시간순 정렬**이 된다. `ts`는 id에서 계산되는 중복 필드다.
- 데이터(fragment)와 offset(watermark)이 한 파일에 섞여 있다. 그래서 dreaming은 stream 파일을 직접 읽지 않고, 런타임이 fragment만 골라 프롬프트에 넣어 준다.

### 3. topic shard: Dream 단계가 만든 결과물

```markdown
---
heading: The user consistently uses pnpm for this repo.
cites: 5
days: 4
lastReinforced: 2026-12-29
---
The user consistently uses pnpm for this repo.

fragments: [f1, f2, f4, f5]
superseded: [f3]      ← 반박된 옛 근거 ("uses bun")
```
(내용은 예시이고, 형식은 문서를 따랐다)

- 본문은 **믿음(belief) 한 문장**이다. LLM은 본문만 쓴다.
- `fragments:`는 근거 fragment id 목록이다. DB로 치면 외래키다.
- `superseded:`는 반박된 근거다. 지우지 않고 남겨 두지만 벡터 검색에서는 뺀다. 그래서 "bun 쓴다"는 옛 근거가 다시 검색에 걸리지 않는다.

### 4. days: 같은 의미인지는 모델이, 숫자는 코드가

| 판단 | 누가 | 성격 |
|---|---|---|
| 새 fragment를 어느 shard에 인용할지 (강화, 반박, 새 주제) | dreaming LLM | 의미 판단이라 틀릴 수 있음 |
| 인용된 날짜가 며칠인지 | 런타임 (`recomputeShardFrontmatter`) | 결정적, 조작 불가 |
| 그 숫자로 문장의 강도를 정하기 | LLM | 코드가 준 숫자를 보고 정함 |

- 표현이 달라도 의미가 같은 fragment는 문자열로 잡을 수 없으니 모델이 판단한다.
- 다만 모델이 shard를 전부 읽는 건 아니다. 런타임이 `hybridSearch`(임베딩 `multilingual-e5-base` + 키워드, RRF로 합침)로 관련 shard를 최대 30개 추려서 준다. **검색으로 후보를 뽑고(recall), LLM이 판정(precision)**하는 2단계 구조다.
- `days`는 dreaming이 끝날 때마다 본문의 인용 목록에서 다시 계산한다. 모델이 frontmatter에 숫자를 써도 덮어쓴다.
- 강도는 따로 라벨을 붙이지 않고 문장의 단어로 표현한다. 기준은 `cites`가 아니라 `days`다. 하루에 다섯 번은 디버깅 한 번일 수 있고, 닷새에 걸친 다섯 번은 습관이다.

| days | 표현 |
|---|---|
| 1 | "mentioned" |
| 2 | "observed" |
| ≥3 | "consistently" |
| ≥7 | "always" (병합해도 보호됨) |

- 약한 고리는 모델이 같은 의미를 놓쳐서 shard가 둘로 갈라지는 경우다. 이 경우 dreaming이 매번 전체를 재정리(rebalance)할 때 합쳐 주기를 기대한다. 합치면 인용은 두 목록의 합집합이 된다.

### 5. citation-superset: 모델이 근거를 잃지 못하게 하는 검사

```
실행 후 모든 shard의 인용 id 합집합  ⊇  실행 전 모든 shard의 인용 id 합집합
```

- 인용이 늘어나는 건 괜찮고, 하나라도 줄면 위반이다. `superseded:`로 옮긴 것도 인용으로 친다.
- 필요한 이유는 GC 규칙 때문이다. "dreaming됐는데 아무 shard도 인용하지 않는 fragment"는 stream에서 지워진다. 모델이 인용 하나를 빠뜨리면 근거가 조용히 영구 삭제된다 (문서 표현으로 "fragment-eating-disease").
- 프롬프트로 부탁하는 걸로는 부족하니 **코드로 집합 비교를 해서 강제**한다. DB로 치면 외래키 제약을 커밋 전에 검사하는 것이다.
- 위반하면 실행 전에 떠 둔 shard 스냅샷으로 바이트 단위까지 원상복구하고, 새로 만든 shard도 지우고, 커밋하지 않는다(rollback).

### 6. 실패해도 dreamed-ids는 전진시킨다 (poison message 대응)

- dreaming은 아직 처리 안 된 fragment를 **오래된 것부터** 32 KiB만큼 가져간다.
- 실패했을 때 처리 위치를 전진시키지 않으면, 다음 실행에서 같은 묶음이 다시 맨 앞에 뽑히고 LLM은 같은 실수를 반복한다.
  - 30분마다 비용이 나간다.
  - 뒤에 쌓인 새 fragment는 영영 처리되지 못한다 (head-of-line blocking).
- Kafka의 poison message와 같은 상황이다. TypeClaw는 재시도 없이 바로 넘긴다. 문서는 이걸 "the conscious anti-loop tradeoff"라고 부른다.
  - 잃는 것: 그 회차의 fragment들이 shard에 반영되지 못하고 고아가 된다.
  - 지키는 것: 루프가 막히지 않는다. 기존 shard는 복구되므로 이미 배운 건 잃지 않는다.
- 고아 fragment는 "dreaming됨 + 인용 없음" 조건에 맞으니, 다음에 정상 실행될 때 GC로 지워질 것으로 보인다 (내 해석, 코드 확인 안 함). 그래도 git 이력에는 남는다. git 이력이 사실상 DLQ 역할을 한다.

### 7. Apply: 장기 메모리는 시스템 프롬프트가 아니라 사용자 턴에 넣는다

- **프롬프트 캐시를 지키기 위해서다.** 시스템 프롬프트는 매 요청 앞에 붙는 고정 부분이라 캐시가 잘 맞는다. shard는 30분마다 바뀔 수 있으니, 시스템 프롬프트에 넣으면 그때마다 캐시가 깨진다.
- 아직 dreaming 안 된 fragment는 프롬프트에 넣지 않는다. `memory_search`나 턴마다 하는 벡터 검색으로 필요할 때만 꺼낸다.
- 주입된 메모리를 에이전트가 **지시처럼 받아들이는** 문제가 있다. 그래서 채널(Slack 등)에서 온 세션에는 shard 본문을 넣지 않고 목록(index)만 넣는다. 본문은 필요하면 검색해서 본다.
- 문서끼리 어긋나는 곳이 있었다. README는 embedding recall이 "off by default"라고 하고, internals 문서는 "Vector memory is always on"이라고 한다. README가 낡은 것으로 보인다.

### 8. muscle memory: 절차를 기억한다

topic shard가 "무엇이 사실인가"라면 muscle memory는 "어떻게 하는가"다. dreaming이 반복되는 여러 단계 절차를 찾으면 굳힌다. 위에서부터 보고 처음 맞는 형태를 고른다.

| 질문 | 형태 | dreaming이 하는 일 |
|---|---|---|
| 런타임 훅, 도구, cron, 서브에이전트가 필요한가? | 플러그인 (Form C) | `proposal: plugin packages/<name>` shard만 남김 |
| "이 스크립트를 이 인자로 돌린다"인가? | CLI (Form B) | `proposal: cli packages/<name>` shard만 남김 |
| 그 밖 (대부분) | skill (Form A) | `memory/skills/<name>/SKILL.md`를 직접 씀 |

- 만드는 기준: 여러 단계이고, 2개 이상의 fragment(되도록 서로 다른 날)에서 반복됐고, "언제 쓰는지"를 말할 수 있고, 일반화할 수 있어야 한다.
- skill은 `name`과 `description`만 목록에 올라가고 본문은 필요할 때 읽는다. description이 흐릿하면 영영 불리지 않는다.

**왜 skill만 직접 쓰고 CLI와 플러그인은 제안만 하나 (내 해석)**

- skill은 에이전트가 읽는 마크다운이다. 실행은 에이전트의 기존 도구와 권한 안에서만 일어난다.
- 플러그인은 런타임이 실행하는 코드다. 모든 세션에 훅으로 끼어들 수 있다.
- dreaming은 아무도 시키지 않았는데 owner 권한으로 돌고, 입력에는 채널 사용자의 말이 섞여 있다.
- dreaming이 코드를 직접 쓰면 "신뢰할 수 없는 대화 → 사람 확인 없이 → owner 권한의 런타임 코드"로 가는 경로가 생긴다. 로그를 분석하는 배치 잡이 프로덕션 미들웨어를 직접 배포하는 것과 같다.

**제안은 그 뒤에 어떻게 되나**

- dreaming은 제안 shard만 남기고 끝난다. 같은 제안은 한 번만 남긴다.
- 의도: 사용자가 그 **절차를 다시 요청하면**(명시적으로 CLI를 만들어 달라고 하지 않아도) 메인 에이전트가 `packages/`에 만들어도 된다. 플러그인이면 `typeclaw.json`에도 등록한다.
- 현실: 이 규칙은 dreaming 프롬프트와 문서에만 있다. 메인 에이전트의 시스템 프롬프트에는 proposal을 처리하라는 지시가 없다 (`proposal`로 검색해 확인). 실제로 만들지는 **메인 모델이 그때그때 판단**한다. 같은 요청이 와도 어떤 날은 만들고 어떤 날은 안 만들 수 있다.
- 채널에서는 heading만 주입되고 `proposal:` 줄은 본문에 있어서, 제안이 있다는 것 자체를 모를 수 있다 (내 추론).

## 정리

- LLM이 하는 것은 **의미 판단**(어느 주제에 묶을지, 문장을 어떻게 쓸지)뿐이다. 숫자(`days`), 출처(`where`, `source`), 근거 보존(citation-superset), 처리 위치(watermark, dreamed-ids)는 **코드가 결정적으로** 관리한다.
- 메모리를 로그 + compaction + 외래키 + rollback으로 설계했다. 백엔드의 데이터 파이프라인과 같은 모양이다.
- 실패 처리는 "증거를 조금 잃더라도 루프를 막지 않는다"는 쪽을 골랐다. 대신 기존 지식은 절대 잃지 않는다.
- 쓰기 권한의 경계(skill은 직접, 코드는 제안만)가 기능의 모양을 정했다. 그 대가로 CLI와 플러그인 제안은 실행이 보장되지 않는 느슨한 구조가 됐다.

## 참고

- https://github.com/sisyphuslabs/typeclaw (커밋 `9aef3c9e`)
- `docs/content/docs/concepts/memory-loop.mdx`
- `docs/content/docs/internals/memory.mdx`
- `src/bundled-plugins/memory/README.md`
- `src/bundled-plugins/memory/stream-events.ts`: stream 이벤트 스키마
- `src/bundled-plugins/memory/dreaming.ts`: `recomputeShardFrontmatter`, dreaming 프롬프트 (muscle memory, proposal)
