# HARNESS.md — 하네스 운용 규칙

> 이 문서의 "플래너(팀장)"는 메인 에이전트 역할이다. 기본은 Claude이며, 다른 모델(GPT·Gemini 등)이 메인이면 그 모델이 플래너 규칙을 따른다.

## 하네스 파일 구조

| 파일 | 역할 |
|------|------|
| `AGENTS.md` | 에이전트 행동 규칙 (절대 규칙, 코딩 규칙, Task handoff). Cursor가 자동 인식. 원본은 이 파일 하나다 |
| `CLAUDE.md` | `@AGENTS.md`·`@HARNESS.md` import. Claude Code(팀장)가 두 파일을 매 세션 자동으로 읽게 한다 |
| `stacks/` | 스택별 규칙(tailwind·supabase·ai-api 등). 프로젝트가 쓰는 파일만 두고 CONVENTIONS.md에 나열한다 |
| `CONVENTIONS.md` | 프로젝트별 스택·DB·도메인 규칙, 적용 스택 규칙, 커밋 경로(챗 모드) |
| `TASK.json` | 현재 작업 지시 1건. 새 작업마다 덮어쓴다 |
| `HANDOFF.md` | 기기·에이전트 전환용 현재 상태 스냅샷(50~100줄). 갱신 때마다 통째로 덮어쓴다. 규칙은 AGENTS.md `세션 인계` |
| `docs/tasks/` | 지난 TASK.json 보관 ({id}.json). 보관 파일은 수정하지 않는다 |
| `docs/sql/` | 플래너가 실행한 SQL 전문 ({YYMMDD}_{task id}.sql) |
| `docs/decisions.tsv` | TASK가 생기지 않는 보류·거절·확정 결정 기록(standard). 열: `ID(D-001), 날짜, 내용, 출처, 결과(보류/거절/확정), 영향 대상` |
| `docs/RETROSPECTIVE.template.md` | 회고 빈 양식. 회고는 `docs/RETROSPECTIVE.md`로 쓴다 |
| `feature_list/` | 기능 스펙·검증 기준. 항목 삭제 금지. 기능이 바뀌면 steps 문구는 플래너가 고친다. `passes`는 플래너만 변경 |

### 필드 정의

- TASK.json `status`: `todo`(작성됨) → `in_progress`(착수) → `done`(done 항목 전부 충족) / `blocked`(충족 못 함, result에 이유)
- feature_list `category`: 기능 카테고리 소문자(`setup`, `book` 등). 버그는 `bug` 카테고리에 `BUG-001` 형식 id로 플래너가 추가한다. 항목 삭제 금지는 BUG에도 적용한다
- TASK.json `reason`: 변경 사유. `new`·`bug`·`spec-change`(요구 변경)·`rework`(우리 쪽 재작업)·`unknown`. 플래너가 TASK 작성 시 정한다. standard 프로젝트에서 필수
- TASK.json `origin`: 요청·피드백 출처 한 줄(선택)
- TASK.json `review`: `none`·`codex`·`antigravity`. 플래너가 TASK마다 판단해 적는다. 템플릿 기본값은 빈 값이며, 빈 채로 두면 훅이 경고한다. `none`이 아니면 "검수 단계"를 따른다
- BUG 항목(standard, 새 BUG부터): `cause`(`rule-missing`·`spec-change`·`impl-error`·`env-or-platform`·`unknown`), `same_as`(선택, 같은 원인의 선행 BUG id), `found_via`(선택, `jw`·`agent-result`·`regression`·`client`). 확신이 없으면 `unknown`을 쓰고 플래너가 검토 때 보정한다

---

## 운용 모드

플래너 환경에 따라 커밋 방식만 다르다. TASK.json 작성, feature_list·passes 변경, SQL 실행, 검토는 두 모드 모두 플래너가 직접 한다.

| | CLI 모드 (Claude Code·Codex CLI 등, Orca 포함) | 챗 모드 |
|---|---|---|
| 플래너의 git | 가능 | 불가 |
| TASK.json `auto_commit`·`commit_message` | 쓰지 않는다(필드 없음) | 쓴다 |
| 커밋·푸시 주체 | 플래너. 검토 후 직접, 사후 보고 | Cursor. `auto_commit` 기준 |
| Cursor·워커의 git | 금지 | `auto_commit`을 따른다 |

`auto_commit` 필드를 빠뜨리면 Cursor는 커밋하지 않는다. 아래 개발 흐름의 커밋 단계는 CLI 모드 기준이고, 챗 모드는 "챗 모드 커밋"을 따른다.

---

## 개발 흐름

```
JW 요청 → 플래너가 TASK.json 작성 → Cursor 구현 → "확인해줘"로 플래너가 result·diff 검토 → 플래너 커밋·푸시 후 JW에게 사후 보고 → JW 동작 확인 → 플래너가 passes 변경·커밋·푸시
```

1. **JW** — 요구사항을 말한다.
2. **플래너** — 레포의 TASK.json에 작업 지시를 쓴다. 새 기능이면 feature_list에도 항목을 추가한다. SQL이 필요하면 플래너가 작성·실행하고, 실행한 SQL 전문을 `docs/sql/{YYMMDD}_{task id}.sql`에 저장한다. 파괴적 SQL은 AGENTS.md 절대 규칙에 따라 JW 확인 후 실행한다.
3. **Cursor**(또는 플래너 직접, 아래 `직접 구현과 위임`) — "TASK.json 읽고 구현해" 요청으로 구현하고 status/result만 갱신한다.
4. **플래너** — result와 git diff를 검토한다. scope 이탈, 중복·불필요한 복잡도, 죽은 코드를 본다. 이상 없으면(CLI 모드) 직접 커밋·푸시하고 커밋 해시와 함께 JW에게 사후 보고한다.
5. **JW** — 브라우저에서 동작을 직접 확인한다. (에이전트의 브라우저 테스트는 AGENTS.md 절대 규칙을 따른다)
6. **플래너** — 확인된 feature의 passes를 변경하고 (CLI 모드) 커밋·푸시한다. 챗 모드의 passes 변경분은 다음 작업의 커밋에 함께 담긴다.

문제가 있으면 새 TASK.json(수정 작업)으로 넘긴다.

### 직접 구현과 위임

Cursor 위임은 비용 분산과 교차 검증(구현자와 검토자 분리)을 위한 것이다. 둘 다 얻을 게 없는 작은 작업은 플래너가 직접 한다.

- 플래너 직접 구현(CLI 모드만): 원인과 수정 위치가 이미 파악된 작업, 파일 2~3개 이내의 소규모 수정, 문구·스타일·옵션 추가. TASK.json(status·result)과 커밋 규칙은 그대로 따른다
- 직접 구현한 작업이 로직을 바꾸면 `review: codex`로 교차 검증한다. 문구·스타일·옵션만 바꿨으면 `none`이다
- 워커 위임: 새 feature, 여러 파일에 걸친 구현, 플래너 컨텍스트를 지키고 싶은 큰 조사, 다른 모델의 관점이 필요한 검수
- 위임할 때는 플래너가 이미 확인한 사실(원인·위치·결정)을 context에 적어 워커가 다시 조사하지 않게 한다

### 챗 모드 커밋 (auto_commit 기준)

- 플래너가 TASK.json 작성 시 `auto_commit`과 `commit_message`(`(type): 설명`)를 정하고 JW에게 한 줄로 알린다.
- `true`면 Cursor가 구현·검증 직후 커밋·푸시하고, 플래너 검토는 사후에 한다.
- `false`면 플래너가 검토 OK 후 result에 `커밋 승인: <메시지>`를 적고, JW가 "커밋해"라고 지시하면 Cursor가 커밋·푸시한다.
- `false`(사전 보고·검수 후 결정): 신규 기능(feature_id 있음)·규모 큰 작업, 스키마·SQL, 데이터 삭제·이관, 공용 요소, 규칙 문서 변경
- `true`(사후 보고): 그 외 간단한 작업(버그 수정, 문구·스타일·옵션 추가, 소규모 조정)

### 검수 단계 (Orca 사용 시, `review`가 none이 아닐 때)

```
TASK 작성(review 지정) → JW에게 한 줄 알림 → 워커 구현 → 검수맨 검수 → 플래너 최종 검수 → 커밋
```

- 붙이는 기준: 신규 기능·규모 큰 작업, 스키마·SQL, 데이터 삭제·이관, 공용 요소. 문서만 바꾸는 작업에는 붙이지 않는다. `review`가 `none`인데 SQL이 포함됐거나 코드 파일이 10개 이상 바뀌면 훅이 `Harness-Note`로 알린다. 알림은 승인 관문이 아니며 JW가 반대하면 중단한다.
- 코드 로직·버그는 `codex`, 화면 동작·외부 자료 확인은 `antigravity`가 맡는다.
- 검수맨은 읽기 전용이다. 파일 수정, git, dev 서버 조작을 하지 않고 지적마다 파일:라인 근거를 붙인다. UI 검수는 코드·스크린샷 기반이며, JW가 지시한 경우에만 에고 라이트로 화면을 확인한다.
- 플래너는 검수 보고서도 코드로 확인한다. 타당한 지적만 워커에게 수정을 요청하며 검수→수정은 1회(최대 2회)로 끝낸다.
- 플래너가 최종 검수 후 result에 `검수: 지적 N / 반영 M / 반박 K` 한 줄을 적고, 그 아래에 반영한 지적을 한 줄씩(요지·파일) 적는다. 반박·보류한 지적은 standard 프로젝트에서 같은 커밋에 `docs/decisions.tsv`로 남긴다(출처: `{검수맨} 검수 {TASK id}`, 결과: 거절·보류). 반박이 1건 이상인데 decisions.tsv가 커밋에 없으면 훅이 경고한다. Orca를 쓰지 않으면 `review`는 `none`이다.

---

## Orca 워커 운용 (Orca를 사용할 경우에만 적용)

Orca를 쓰지 않으면 위 개발 흐름(플래너 → Cursor 구현)을 그대로 따른다. Orca를 쓰면 플래너가 `orchestration worker-start`로 워커를 띄워 작업을 나눈다.

| 에이전트 | 역할 |
|----------|------|
| 플래너 (팀장, 기본 Claude) | TASK.json·feature_list 작성, Supabase SQL 작성·실행, 워커 호출, 워커 결과·diff 검토, scope 이탈 확인, passes 변경, 최종 검수, 커밋·푸시 |
| Cursor (구현) | TASK.json 스펙 기반 핵심 기능·코드 작성 |
| Codex (리뷰) | 작성된 코드의 로직·버그 검수(diff 리뷰), 디버깅, 복잡 로직 리팩토링. 조사·검수는 근거로 파일:라인을 붙인 보고서로 낸다 |
| Antigravity (조사·검증) | 외부 자료·레퍼런스 조사, UI·화면 동작 검수, README.md 등 문서화. 구현은 맡기지 않는다 |

위 분담은 기본값이다. 작업 성격이나 상황에 따라 예외가 있을 수 있고, 예외는 플래너가 판단해 JW에게 알린 뒤 적용한다.

- 워커는 작업 1건마다 새로 띄운다. 같은 TASK 안의 후속 지시는 같은 워커에 `send`로 보낸다.
- 예외: 같은 `feature_id`를 이어서 고치는 새 TASK는 직전 구현 워커에 `send`로 보낼 수 있다. 조건은 ① 직전 TASK가 커밋까지 끝났을 것 ② 새 TASK.json을 보관·작성한 뒤 "TASK.json을 새로 읽고, 이전 TASK의 scope·done은 잊고 시작하라"고 지시할 것. 다른 feature로 넘어가거나 워커가 이전 지시와 섞인 답을 내면 새로 띄운다. 검수 워커는 이 예외 없이 매번 새로 띄운다.
- 코드 구현이 아니고 서로 영향이 없는 작업(조사·검수·원고 작성·디자인 시안 등)은 개수 제한 없이 병렬로 돌린다. 파일을 만드는 워커는 지시문에 전용 출력 경로를 지정하고, 다른 워커의 경로나 공유 파일을 수정하지 않게 한다.
- 같은 작업 트리를 쓰므로 코드를 수정하는 워커는 동시에 1개만 돌린다. 빌드·타입·린트 검사 대상 파일로 만드는 시안도 코드 수정으로 본다.
- worktree는 만들지 않는다. `--worktree current`를 쓴다.
- 워커 지시문은 읽을 문서, 수정 가능 파일, 금지 사항(dev 서버·build·commit·push·브라우저 조작), 검증(`npx tsc --noEmit`, `npm run lint`), 보고 형식을 포함한다. JW가 브라우저 확인을 지시한 건은 지시문에 에고 라이트 허용과 확인 대상을 적는다.
- 워커 보고는 그대로 믿지 않는다. 플래너가 코드와 diff로 확인한 뒤 판단한다.
- 작은 작업의 직접 구현 기준은 `직접 구현과 위임`을 따른다.
- 워커의 `git commit`·`push`는 금지한다. 커밋·푸시는 플래너가 검토 후 하고 JW에게 사후 보고한다.
- 이미 열려 있는 채팅 창에는 지시를 넣을 수 없다. 터미널 창은 `worker-start --terminal <핸들>`로 이어붙일 수 있다.

---

## 세션 시작 절차 (공통)

AGENTS.md의 `필수 시작 절차`를 따른다. 이 문서에 같은 절차를 따로 적지 않는다.

---

## 구현 규칙 (Cursor)

- TASK.json 1건만 작업한다. 범위는 goal, context, scope에 한정한다.
- scope.out에 해당하는 수정이 필요해 보이면 변경하지 말고 result에 보고한다.
- 수정할 파일을 작업 전 한 줄로 요약한다.
- 작업 중 발견한 버그나 개선점은 즉시 고치지 않고 result에 보고한다. BUG 항목 추가는 플래너가 한다.
- passes는 변경하지 않는다.
- 커밋·푸시는 AGENTS.md `Task handoff`의 auto_commit 규칙을 따른다.
- 지시보다 나은 설계나 놓친 리스크가 보이면 반박하고 대안을 제안한다.

---

## 검증 규칙

- 플래너: TASK.json의 result와 git diff를 코드 품질 기준으로 검토한다. 기능 동작 테스트는 하지 않는다.
- tsc·lint 통과나 워커의 자기 보고는 완료 근거가 아니다. 플래너는 diff와 실제 값(바뀐 파일, 저장된 데이터, 출력)을 직접 확인한다.
- JW: feature_list steps를 브라우저에서 직접 확인한다.
- "잘 될 것 같다"는 passes: true 사유가 안 된다. steps 전체가 통과하고 JW가 확인한 경우에만 true로 바꾼다.
- 하나라도 실패하면 passes: false를 유지한다.
- passes 변경은 파일에 직접 저장하고, 커밋 diff에 해당 줄이 있는지로 확인한다.

---

## 테스트 루프

TASK.json의 done에 따른다. 로직이나 구조를 건드리는 작업은 기본으로 아래 둘을 실행한다.

1. `npx tsc --noEmit` — 타입 오류 확인
2. `npm run lint` — 린트 에러 확인

구조가 크게 바뀐 작업은 `npm run build:check`(.next-buildcheck, 실행 중 dev의 .next를 덮지 않음)를 추가한다.

실패 시: 스스로 수정 후 재시도(최대 3회). 같은 가정에 기댄 수정이 2번 실패하면 다음 수정 전에 그 가정을 한 문장으로 적고 먼저 검증한다. 3회 실패하면 result에 원인·시도 내용·검증한 가정을 적고 status를 blocked로 둔다.

---

## 세션 종료 절차

1. TASK.json의 status를 done으로, result에 변경 요약·건너뛴 항목과 이유·검증 결과·`git diff --stat` 요약을 기록한다.
2. 테스트 루프 통과를 확인한다.
3. 기능 단위 완료·기기/에이전트 전환 시점이면 HANDOFF.md를 덮어쓴다(TASK.json 갱신 후, AGENTS.md `세션 인계`). 작업 도중 중단이 아니면 매번 쓰지 않는다.
4. 커밋·푸시(HANDOFF.md 포함): AGENTS.md `Task handoff`의 auto_commit 규칙을 따른다.
5. 지식 아카이브 제출 대상인지 판단한다(AGENTS.md `지식 아카이브`). 볼트에만 쓰며 프로젝트 파일은 바꾸지 않는다.

---

## 규칙 문서 보강 (플래너)

검토 중 같은 종류의 실수가 docs/tasks/의 최근 result에서 2회 이상 반복되면 프로젝트에만 해당하는 규칙은 프로젝트의 `CONVENTIONS.md`에 보강하고, 공통 규칙이 필요하면 JW에게 harness-template 수정을 제안한다. 공통 파일(`HARNESS.md`·`AGENTS.md`·`CLAUDE.md`·`stacks/*.md`)은 프로젝트에서 직접 고치지 않는다.

- 특정 API 응답 구조 오해
- Supabase RLS·Auth 실수
- 컴포넌트 구조 반복 오해
- 같은 종류의 실수 (try/catch 누락, import 경로 오류 등)

보강할 때는 문구보다 훅·lint·스크립트처럼 자동으로 막는 방법을 먼저 검토한다. 자동화할 수 없는 규칙만 문서에 쓰고, 실패 예시를 함께 적는다.

패턴이 없으면 규칙 문서를 수정하지 않는다. 헌법 파일 변경은 JW의 명시적 지시가 있을 때만 하고, 변경 전에 요지를 보여준다.

---

## 회고 (플래너)

- 등급: CONVENTIONS.md에 `회고 등급: light | standard` 한 줄로 선언한다. 없으면 light다. 하네스 예외로 커밋 형식을 `type(T-NNN 또는 범위): 요약`으로 쓰는 프로젝트는 `커밋 형식: scoped` 한 줄을 함께 선언한다(훅이 그 형식으로 검사한다). light는 `git log`와 `docs/tasks/`만 쓰고 추가 의무가 없다.
- standard 기록: TASK `reason` 필수·`origin` 권장, 커밋 설명 앞에 task ID(`T-123`, `BUG-001` 등. chore·docs 제외), BUG `cause`, 결정은 `docs/decisions.tsv`. 새 작업부터 적용하고 소급하지 않는다. 기존 `*-progress.txt`는 보관만 하고 새로 쓰지 않는다.
- 검사: sync.sh가 설치하는 `commit-msg` 훅은 `회고 등급: standard`인 프로젝트에서만 동작하며, 커밋 시 위 항목을 점검한다. TASK 필드는 커밋 제목에 TASK.json의 id가 있을 때만 본다. 기본은 경고만 하고 커밋 메시지에 `Harness-Warning:` 트레일러를 남긴다(`HARNESS_HOOK_MODE=block`이면 차단). 플래너는 커밋 후 `git log -1`로 트레일러를 확인하고 다음 작업에서 보정한다. `--no-verify`로 우회하지 않는다.
- 시점: 프로젝트 종료, 큰 마일스톤 후, 같은 대상이 3회 이상 반복 수정되거나 같은 `cause`의 BUG가 2건 이상일 때.
- 방법: `docs/tasks/` 전체를 읽지 않고 `reason`·`origin`·`result` 첫 줄만 추출한다(대량 읽기는 AGENTS.md의 토큰 경고 규칙을 따른다). 양식은 `docs/RETROSPECTIVE.template.md`이고 "확인하지 못한 것" 절은 필수다.

---

## 회귀 테스트 (새 기능 추가 후 선택적 실행)

passes: true 항목 전체를 대상으로 steps 중 핵심 1~2개만 빠르게 확인한다. 깨진 항목은 BUG 항목으로 추가하고 새 TASK.json으로 수정한다.
