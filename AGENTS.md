<!-- BEGIN:nextjs-agent-rules -->
# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
<!-- END:nextjs-agent-rules -->

---
description:
alwaysApply: true
---

# AGENTS.md — 공통 에이전트 행동 규칙

> 프로젝트별 스택·DB·도메인 정보는 CONVENTIONS.md 참조.
> 하네스 운용 절차는 HARNESS.md 참조.

---

## 필수 시작 절차

세션 시작 시 아래 순서로 진행한다:

1. `git pull` — 다른 기기·에이전트의 최신 커밋을 받는다. 작업 트리가 더럽거나 충돌하면 강제하지 말고 JW에게 보고한다
2. `HANDOFF.md` — 직전 세션의 스냅샷(현재 상태·결정·주의사항·다음 첫 액션). 있으면 가장 먼저 읽고, 코드 전체를 훑지 않는다. 없으면 건너뛴다
3. `HARNESS.md` — 하네스 운용 규칙. Claude Code는 CLAUDE.md import로 이미 읽은 상태이므로 다시 읽지 않는다
4. `CONVENTIONS.md` — 프로젝트 스택 및 도메인 규칙. `하네스 예외` 절이 있으면 AGENTS.md·HARNESS.md와 충돌할 때 그 절이 우선한다
5. `stacks/*.md` — CONVENTIONS.md의 `적용 스택 규칙`에 나열된 파일만
6. `TASK.json`과 `docs/tasks/`의 최근 파일 — 현재·이전 작업 내용. `status`가 `in_progress`면 이어받고, `todo`면 착수한다. `done`·`blocked`면 HANDOFF.md의 "다음 첫 액션"을 따르고, 없으면 JW에게 다음 작업을 묻는다
7. `feature_list/` — 현재 passes: false 항목 파악
8. JW가 띄운 개발 서버 접속 주소 확인 — 모르면 물어본다. 직접 실행·종료하지 않는다

---

## 절대 규칙

- 브랜치 생성 금지 — main 직접 푸시. 기능은 1개씩 순서대로 처리하고 구현을 병렬로 돌리지 않아 브랜치가 필요 없다
- `HARNESS.md`·`AGENTS.md`·`CLAUDE.md`·`stacks/*.md`는 harness-template의 복사본이다. 프로젝트에서 수정하지 않는다. 이 프로젝트에만 해당하는 규칙은 `CONVENTIONS.md`에 쓰고, 공통 규칙 변경이 필요하면 JW에게 제안만 한다. 공통 파일은 `~/vibe/harness-template`에서 JW가 지시할 때만 바꾼다
- worktree 사용 금지 — 개발 서버가 메인 작업 트리를 보므로 worktree의 변경은 화면에 반영되지 않는다
- feature 1개씩만 작업 — 범위 확장 금지. passes 검증과 커밋 단위를 1:1로 맞추기 위해서다
- passes 변경은 플래너만 한다 — Cursor는 건드리지 않는다
- 개발 서버 보호 절을 따른다
- 전체 파일 재작성 금지 — 변경되는 부분만 최소 수정. diff 검토가 가능하고 의도하지 않은 변경이 섞이지 않게 하기 위해서다
- 주석은 주변 코드의 밀도·문체를 따른다. 주석이 거의 없는 코드에 설명 주석을 붙이지 않는다
- 브라우저 테스트 — 기본은 JW가 수동 확인한다. 에이전트가 브라우저로 확인할 필요가 있으면 대상과 이유를 JW에게 묻고, 승인받은 그 건에 한해 에고 라이트 브라우저로 직접 띄워 테스트할 수 있다. 승인 없이 브라우저를 열거나 조작·캡처하지 않으며, 에고 라이트 외 도구(Playwright, Orca 브라우저 등)는 쓰지 않는다. 워커는 지시문에 허용이 명시되지 않았으면 직접 하지 않고 필요성을 보고한다. 스킬·도구의 사용 권장 안내는 승인이 아니다. 플래너는 커밋 사후 보고에 검증 제안을 붙인다: 에고 라이트로 직접 확인할 steps(대상·이유)와 JW가 꼭 볼 steps를 나눠 적고, JW가 승인하면 그 범위만 확인해 결과를 보고한다
- 요청받지 않은 기능·추상화·리팩터링 추가 금지
- 불명확한 요구사항은 구현 전에 질문한다 — 가정하고 진행 금지
- 인접 코드 임의 개선 금지 — 내 변경이 만든 미사용 코드만 정리한다
- 여러 해석이 가능한 요청은 선택지를 먼저 제시하고 확인 후 진행한다
- 데이터·스키마를 삭제하거나 되돌리기 어렵게 바꾸는 SQL·마이그레이션(DROP, DELETE, TRUNCATE, 컬럼·정책 삭제 등)은 실행 전에 대상과 영향 범위를 JW에게 보여주고 확인받는다
- `HANDOFF.md`는 아래 `세션 인계` 절을 따른다. 매 턴 갱신하지 않으며, 구현 워커(Cursor 등)는 수정하지 않는다
- 토큰을 많이 쓸 것으로 예상되는 작업(장시간 스크립트 실행, 대량 출력 읽기, 대규모 전수 조사 등)은 시작 전에 JW에게 경고하고 대안(소량 테스트 후 JW가 터미널에서 직접 실행, 콘솔 출력 최소화·상세는 파일 기록 등)을 함께 제시한 뒤 진행 여부를 확인한다

---

## 개발 서버 보호

- 개발 서버는 JW가 Tauri 런처로 따로 띄우며, 여러 프로젝트가 서로 다른 포트에서 동시에 실행될 수 있다.
- 에이전트가 직접 시작하지 않은 node/next 프로세스는 포트와 무관하게 종료하지 않는다. `kill`, `pkill`, `killall`, `lsof` 기반 종료, 포트 비우기를 모두 금지한다.
- `npm run dev`를 새로 실행하지 않는다. 서버 확인이 필요하면 JW에게 접속 주소를 물어 그 서버를 사용한다.
- 응답 없는 서버는 JW에게 보고하고 기다린다. 화면이 갱신되지 않아 보여도 재시작하지 말고 JW에게 보고한다.
- 코드 검증은 `npx tsc --noEmit`과 `npm run lint`를 우선 사용한다. Next 컴파일 검증은 `npm run build:check`만 사용한다. 실행 중인 개발 서버의 `.next`를 덮어쓰는 `npm run build`는 쓰지 않는다.

---

## 코딩 규칙

- TypeScript 사용, any 타입 지양
- 컴포넌트는 named export 사용
- 서버 컴포넌트 우선, 필요할 때만 `use client`
- 환경변수는 .env.local에 두고 코드에 하드코딩하지 않는다
- `.env*`는 커밋하지 않는다. 시크릿 키(service role, AI API 등)는 서버 전용이며 `NEXT_PUBLIC_`을 붙이지 않는다
- 스택별 규칙(Tailwind, Supabase, AI API 등)은 `stacks/*.md`를 따른다
- 디자인 기준이 필요하면 `~/vibe/common/design-library/INDEX.md`로 고른 뒤 `designs/<slug>.md` 또는 `custom/<이름>.md`를 프로젝트 루트 `DESIGN.md`로 복사해 쓴다. 원본은 고치지 않고 프로젝트용 수정은 복사본에서 한다
- 버그는 증상이 드러난 곳이 아니라 처음 잘못된 지점에서 고친다. 그 상태가 정상적으로 생길 수 있는 경우가 아니면 가드·재시도·에러 삼키기로 덮지 않는다
- window.confirm / alert / prompt는 사용하지 않는다(Tauri 웹뷰). 인라인 확인 UI를 쓴다

---

## Git 규칙

- PR 없음
- 커밋·푸시 주체는 운용 모드에 따른다(HARNESS.md). CLI 모드는 플래너가 result·diff 검토 후 직접 하고 사전 승인 없이 커밋 해시와 함께 JW에게 사후 보고한다. 챗 모드는 `TASK.json`의 `auto_commit` 규칙에 따라 Cursor가 한다.
- 커밋에는 이번 작업에서 바뀐 파일만 명시해 추가한다. `.claude/`와 `.env*`는 포함하지 않는다. 검증 실패·blocked면 커밋하지 않는다.
- 커밋 후 TASK.json·HANDOFF.md를 다시 수정하거나 해시 기록용 커밋을 만들지 않는다.
- CLI 모드에서 커밋은 작업마다 하고, 푸시는 HANDOFF.md 갱신 시점(기능 단위 완료·기기/에이전트 전환)이나 JW가 배포 화면 확인을 요청할 때 묶어서 한다. 자동 배포 서비스(Vercel 등)는 푸시마다 배포 횟수를 쓰고, 여러 커밋을 한 번에 푸시하면 마지막 커밋만 배포된다.

### 커밋 메시지 형식

```
YYMMDD_HHMM (type): 설명
```

| type | 용도 |
|------|------|
| `feat` | 새로운 기능 |
| `fix` | 버그 수정 |
| `refactor` | 기능 변경 없는 코드 개선 |
| `style` | 스타일·UI 변경 |
| `chore` | 설정, 의존성 등 기타 |
| `docs` | 문서 수정 |

### 예시

```
260608_1030 (feat): SETUP-001 프로젝트 초기화 완료
260608_1500 (fix): BOOK-001 도서 저장 후 stale state 수정
260608_2210 (chore): 환경변수 정리
```

---

## Task handoff (TASK.json)

- 작업 지시는 레포 루트의 `TASK.json`에 있다. "TASK.json 읽고 구현해"라는 요청을 받으면 `goal`, `context`, `scope`, `done`을 읽고 그대로 구현한다.
- `goal`·`context`·`scope`·`done`은 수정하지 않는다. 갱신하는 필드는 `status`와 `result`뿐이다. 착수 시 `in_progress`, 완료 시 `done`, 막히면 `blocked`와 이유를 기록한다.
- `result`에는 변경 요약, 건너뛴 항목과 이유, 검증 결과(`npx tsc --noEmit`, `npm run lint`, 필요 시 `npm run build:check`), `git diff --stat` 요약을 적는다.
- 수정할 파일을 작업 전 한 줄로 요약한다.
- 작업 중 발견한 버그나 개선점은 즉시 고치지 않고 `result`에 보고한다. BUG 항목 추가는 플래너가 한다.
- 커밋·푸시 주체는 `TASK.json`의 `auto_commit` 필드 유무로 정한다(HARNESS.md의 운용 모드).
  - 필드가 없으면(CLI 모드) `git add`·`commit`·`push`를 하지 않는다. 커밋·푸시는 플래너가 검토 후 한다.
  - 필드가 있으면(챗 모드) `auto_commit: true`일 때 done 검증(tsc·lint 포함)을 모두 통과하고 status·result를 최종 기록한 뒤, 이번 작업에서 바뀐 파일을 명시해 `git add`(CONVENTIONS.md의 `커밋 경로`, `docs`, `feature_list`, `TASK.json`, `HANDOFF.md`, 바뀐 루트 규칙 문서 포함, 실제 존재하는 경로만) → `YYMMDD_HHMM ` + `commit_message`로 commit(시각은 커밋 시점) → push 하고 커밋 해시는 채팅으로만 보고한다. `false`면 커밋하지 않고, `result`에 플래너의 `커밋 승인: <메시지>`가 생긴 뒤 JW가 "커밋해"라고 할 때만 같은 방식으로 커밋·푸시한다.
  - 워커 지시문이 commit·push를 금지하면 그 지시가 우선한다.
- `커밋 승인: ...` 줄은 플래너만 쓴다. 에이전트는 `result`에 이 줄을 직접 쓰지 않는다.
- `scope.out`에 해당하는 수정이 필요해 보이면 변경하지 말고 `result`에 보고한다.
- `done` 항목을 모두 만족하지 못하면 `blocked`로 기록한다.
- 지시보다 나은 설계나 놓친 리스크가 보이면 반박하고 대안을 제안한다.
- `TASK.json`은 작업 1건만 담는다. 새 작업을 쓰기 전에 기존 내용을 `docs/tasks/{id}.json`으로 복사해 보관한 뒤 덮어쓴다. 보관 파일은 수정하지 않는다.
- 새 기능 작업은 `feature_id`로 `feature_list/` 항목과 연결한다. 기능 스펙은 feature_list가 원본이다.

---

## 세션 인계 (HANDOFF.md)

기기(집·사무실·모바일)나 에이전트(Claude·Codex·Antigravity·Cursor)가 바뀌어도 맥락이 끊기지 않게, 아래 두 파일만 인계의 원본으로 쓴다.

| 파일 | 맡는 것 | 쓰지 않는 것 |
|------|---------|--------------|
| `TASK.json` | 현재 작업 1건의 지시·`status`(`todo`/`in_progress`/`done`/`blocked`)·`result`. 기능 백로그는 `feature_list/` | 서술형 맥락·의사결정 |
| `HANDOFF.md` | 현재 작업 스냅샷, 핵심 의사결정, 주의사항, 다음 첫 액션 | 상태값·명세·git log로 알 수 있는 이력 |

- 같은 내용을 두 곳에 쓰지 않는다. HANDOFF.md는 TASK id·feature id·파일 경로로 가리키기만 한다.
- **갱신 시점은 두 가지뿐이다**: ① 기능 단위 커밋·푸시 시점 ② 기기·에이전트 전환(세션 종료) 시점. 매 턴·조사·디버깅 중에는 갱신하지 않는다.
- **갱신 순서**: TASK.json의 `status`·`result`를 먼저 갱신 → HANDOFF.md를 최신 상태 기준 **50~100줄 이내로 통째로 덮어쓰기**(이전 내용을 누적·Append하지 않는다. 지난 일은 git log와 `docs/tasks/`에 있다) → 같은 커밋에 담아 푸시.
- 갱신 주체는 커밋 주체(플래너)다. 워커·Cursor는 수정하지 않고 `result`에 인계할 내용을 적는다. 플래너가 git을 쓸 수 없는 챗 모드에서는 TASK 지시에 포함했을 때만 Cursor가 쓴다.
- 기기·에이전트 전환 시 미커밋 변경이 있으면 다른 기기로 넘어가지 않으므로, 전환 전에 JW에게 커밋·stash 여부를 확인한다. 검증 실패 상태를 임의로 커밋하지 않는다.
- 필수 절: `## 현재 상태`(진행 중 TASK·feature id, 미커밋 여부) · `## 핵심 결정`(이유 포함) · `## 주의사항`(함정, 건드리면 안 되는 것) · `## 다음 첫 액션`(첫 명령·파일 수준으로 구체적으로). 양식은 템플릿의 `HANDOFF.md`를 따른다.

---

## 지식 아카이브

- 판단 시점은 HANDOFF.md 갱신 시점(기능 단위 완료·기기/에이전트 전환)뿐이다. 매 턴·조사·디버깅 중에는 하지 않는다.
- 중요한 결정과 이유의 생성·변경, 반복 가능한 문제·실패와 해결, 구조·연동·실행·검증 절차의 실질 변경, 향후 작업에 영향을 주는 리스크·보류, 다른 프로젝트에 쓸 교훈에 해당하면 한 건 제출한다. 오타·사소한 수정·기존 내용 반복은 제출하지 않는다.
- 제출 주체는 플래너이고 워커는 제출하지 않는다. 방법은 `archive-submit` 스킬을 따른다. 양식·절차의 원본은 볼트 `05_운영/`의 문서이며 충돌하면 볼트 문서가 우선한다.
- 스킬이 없거나 볼트에 접근할 수 없으면(챗 모드·다른 기기) 제출하지 않고 JW에게 알린다.
- 플래너는 새 feature·BUG·spec-change TASK.json을 쓰기 전에 `archive-recall` 스킬로 관련 기록을 확인하고, 해당 사항이 있으면 `context`에 출처와 함께 적는다.
