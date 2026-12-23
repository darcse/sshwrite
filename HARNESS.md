# HARNESS.md — 하네스 운용 규칙

> 이 문서의 "플래너(팀장)"는 메인 에이전트 역할이다. 기본은 Claude이며, 다른 모델(GPT·Gemini 등)이 메인이면 그 모델이 플래너 규칙을 따른다. 워커 지시문(dispatch)을 받은 세션은 Claude라도 플래너가 아니다.

## 하네스 파일 구조

| 파일 | 역할 |
|------|------|
| `AGENTS.md` | 에이전트 행동 규칙 원본 |
| `CLAUDE.md` | `@AGENTS.md`·`@HARNESS.md` import. Claude Code가 두 파일을 매 세션 자동으로 읽게 한다 |
| `stacks/` | 스택별 규칙(tailwind·supabase·ai-api 등). 프로젝트가 쓰는 파일만 두고 CONVENTIONS.md에 나열한다 |
| `CONVENTIONS.md` | 프로젝트별 스택·DB·도메인 규칙, 적용 스택 규칙 |
| `TASK.json` | 현재 작업 지시 1건 |
| `HANDOFF.md` | 기기·에이전트 전환용 현재 상태 스냅샷. 규칙은 AGENTS.md `세션 인계` |
| `docs/ORCA.md` | Orca 워커 운용·검수 절차. 워커를 띄우기 전에 읽는다 |
| `docs/tasks/` | 지난 TASK.json 보관 ({id}.json) |
| `docs/sql/` | 플래너가 실행한 SQL 전문 ({YYMMDD}_{task id}.sql) |
| `docs/decisions.tsv` | TASK가 생기지 않는 보류·거절·확정 결정 기록(standard). 열: `ID(D-001), 날짜, 내용, 출처, 결과(보류/거절/확정), 영향 대상` |
| `docs/RETROSPECTIVE.template.md` | 회고 방법과 빈 양식. 회고는 `docs/RETROSPECTIVE.md`로 쓴다 |
| `feature_list/` | 기능 스펙·검증 기준. 항목 삭제 금지. 기능이 바뀌면 steps 문구는 플래너가 고친다. `passes`는 플래너만 변경 |

### 필드 정의

- TASK.json `status`: `todo`(작성됨) → `in_progress`(착수) → `done`(done 항목 전부 충족) / `blocked`(충족 못 함, result에 이유)
- feature_list `category`: 기능 카테고리 소문자(`setup`, `book` 등). 버그는 `bug` 카테고리에 `BUG-001` 형식 id로 플래너가 추가한다. 항목 삭제 금지는 BUG에도 적용한다
- TASK.json `reason`: 변경 사유. `new`·`bug`·`spec-change`(요구 변경)·`rework`(우리 쪽 재작업)·`unknown`. 플래너가 TASK 작성 시 정한다. standard 프로젝트에서 필수
- TASK.json `origin`: 요청·피드백 출처 한 줄(선택)
- TASK.json `review`: `none`·`codex`·`antigravity`. 플래너가 TASK마다 판단해 적는다. 템플릿 기본값은 빈 값이며, 빈 채로 두면 훅이 경고한다. `none`이 아니면 "검수 단계"를 따른다
- BUG 항목(standard, 새 BUG부터): `cause`(`rule-missing`·`spec-change`·`impl-error`·`env-or-platform`·`unknown`), `same_as`(선택, 같은 원인의 선행 BUG id), `found_via`(선택, `jw`·`agent-result`·`regression`·`client`). 확신이 없으면 `unknown`을 쓰고 플래너가 검토 때 보정한다

---

## 개발 흐름

1. **JW** — 요구사항을 말한다.
2. **플래너** — 레포의 TASK.json에 작업 지시를 쓴다. 새 기능이면 feature_list에도 항목을 추가한다. SQL이 필요하면 플래너가 작성·실행하고, 실행한 SQL 전문을 `docs/sql/`에 저장한다.
3. **구현 워커**(또는 플래너 직접, 아래 `직접 구현과 위임`) — "TASK.json 읽고 구현해" 요청으로 구현하고 status/result만 갱신한다.
4. **플래너** — 워커가 끝나거나 JW가 "확인해줘"라고 하면 result와 git diff를 검토한다. scope 이탈, 중복·불필요한 복잡도, 죽은 코드를 본다. tsc·lint 통과나 워커의 자기 보고는 완료 근거가 아니므로 diff와 실제 값(바뀐 파일, 저장된 데이터, 출력)을 직접 확인한다. 기능 동작 테스트는 하지 않는다. 이상 없으면 직접 커밋하고 커밋 해시와 함께 JW에게 사후 보고한다.
5. **JW** — feature_list steps를 브라우저에서 직접 확인한다. 플래너의 검증 제안에서 승인한 steps는 플래너의 에고 라이트 확인 결과로 갈음한다.
6. **플래너** — steps 전체가 통과하고 JW가 확인한 feature만 passes를 true로 바꾸고, 커밋 diff에 그 줄이 있는지 확인한 뒤 커밋·푸시한다.

문제가 있으면 새 TASK.json(수정 작업)으로 넘긴다.

입력·권한이 있는 기능의 feature_list steps에는 막혀야 하는 경우(잘못된 입력, 권한 없음 등)를 1개 이상 넣는다.

### 직접 구현과 위임

워커 위임은 플래너 컨텍스트 보호와 구현·검토 분리를 위한 것이다. 둘 다 얻을 게 없는 작은 작업은 플래너가 직접 한다.

- 플래너 직접 구현: 원인과 수정 위치가 이미 파악된 작업, 파일 2~3개 이내의 소규모 수정, 문구·스타일·옵션 추가. TASK.json(status·result)과 커밋 규칙은 그대로 따른다
- 로직을 바꾼 작업은 구현자와 다른 계열의 모델이 검수한다. 플래너와 구현 워커가 모두 Claude면 `review: codex`로 한다. 문구·스타일·옵션만 바꿨으면 `none`이다
- 워커 위임: 새 feature, 여러 파일에 걸친 구현, 플래너 컨텍스트를 지키고 싶은 큰 조사, 다른 모델의 관점이 필요한 검수
- 위임할 때는 플래너가 이미 확인한 사실(원인·위치·결정)을 context에 적어 워커가 다시 조사하지 않게 한다

### 검수 단계 (Orca 사용 시, `review`가 none이 아닐 때)

- 붙이는 기준: 로직을 바꾼 작업, 신규 기능·규모 큰 작업, 스키마·SQL, 데이터 삭제·이관, 공용 요소. 문서만 바꾸는 작업에는 붙이지 않는다. Orca를 쓰지 않으면 `review`는 `none`이다.
- 코드 로직·버그는 `codex`, 화면 동작·외부 자료 확인은 `antigravity`가 맡는다.
- 플래너가 최종 검수 후 result에 `검수: 지적 N / 반영 M / 반박 K` 한 줄을 적는다. 진행 순서와 반박 기록 방법은 `docs/ORCA.md`를 따른다.

---

## Orca 워커 운용 (Orca를 사용할 경우에만 적용)

Orca를 쓰지 않으면 위 개발 흐름을 그대로 따른다. Orca를 쓰면 플래너가 `orchestration worker-start`로 워커를 띄워 작업을 나눈다. **플래너는 워커를 띄우거나 검수를 붙이기 전에 `docs/ORCA.md`를 읽는다**(이번 세션에서 이미 읽었으면 생략).

- 구현 워커는 TASK.json 구현, Codex는 로직·버그 검수와 디버깅, Antigravity는 조사·화면 검수·문서화를 맡는다. Antigravity에 구현은 맡기지 않는다.
- 같은 작업 트리를 쓰므로 코드를 수정하는 워커는 동시에 1개만 돌린다.
- worktree는 만들지 않는다. `--worktree current`를 쓴다.
- 워커 보고는 그대로 믿지 않는다. 플래너가 코드와 diff로 확인한 뒤 판단한다.

---

## 테스트 루프

TASK.json의 done에 따른다. 로직이나 구조를 건드리는 작업은 기본으로 아래 둘을 실행한다.

1. `npx tsc --noEmit` — 타입 오류 확인
2. `npm run lint` — 린트 에러 확인

구조가 크게 바뀐 작업은 `npm run build:check`(.next-buildcheck, 실행 중 dev의 .next를 덮지 않음)를 추가한다.

tsc·lint는 구현을 마친 뒤 한 번 돌린다. 통과한 검사는 코드가 바뀌지 않았으면 다시 돌리지 않는다. 재현이 어려운 버그, 스키마·데이터 변경은 필요한 만큼 확인한다.

실패 시: 스스로 수정 후 재시도(최대 3회). 같은 가정에 기댄 수정이 2번 실패하면 다음 수정 전에 그 가정을 한 문장으로 적고 먼저 검증한다. 3회 실패하면 result에 원인·시도 내용·검증한 가정을 적고 status를 blocked로 둔다.

---

## 규칙 문서 보강 (플래너)

- 검토 중 같은 종류의 실수가 docs/tasks/의 최근 result에서 2회 이상 반복될 때만 보강한다. 1회 사건은 result나 decisions.tsv에 관찰로만 남긴다.
- 훅·lint·스크립트처럼 자동으로 막는 방법을 먼저 검토한다. 자동화할 수 없는 규칙만 실패 예시와 함께 문서에 쓰고, 그 전에 기존 규칙을 지우거나 합칠 수 있는지 본다.
- 프로젝트에만 해당하는 규칙은 `CONVENTIONS.md`에 쓴다. 공통 규칙은 JW에게 harness-template 수정을 제안만 하며, 공통 파일은 JW의 명시적 지시가 있을 때 변경 요지를 먼저 보여주고 바꾼다.

---

## 회고 (플래너)

- 등급: CONVENTIONS.md에 `회고 등급: light | standard` 한 줄로 선언한다. 없으면 light이고, `git log`와 `docs/tasks/`만 쓰며 추가 의무가 없다. 하네스 예외로 커밋 형식을 `type(T-NNN 또는 범위): 요약`으로 쓰는 프로젝트는 `커밋 형식: scoped` 한 줄을 함께 선언한다.
- standard 기록: TASK `reason` 필수·`origin` 권장, 커밋 설명 앞에 task ID(`T-123`, `BUG-001` 등. chore·docs 제외), BUG `cause`, 결정은 `docs/decisions.tsv`. 새 작업부터 적용하고 소급하지 않는다.
- standard에서는 `commit-msg` 훅이 위 항목을 점검한다. 커밋 후 `git log -1`로 `Harness-Warning:` 트레일러를 확인하고 다음 작업에서 보정한다. `--no-verify`로 우회하지 않는다.
- 시점: 프로젝트 종료, 큰 마일스톤 후, 같은 대상이 3회 이상 반복 수정되거나 같은 `cause`의 BUG가 2건 이상일 때. 방법과 양식은 `docs/RETROSPECTIVE.template.md`를 따른다.

---

## 회귀 테스트 (새 기능 추가 후 선택적 실행)

passes: true 항목 전체를 대상으로 steps 중 핵심 1~2개만 빠르게 확인한다. 깨진 항목은 BUG 항목으로 추가하고 새 TASK.json으로 수정한다.
