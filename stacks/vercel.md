# stacks/vercel.md — Vercel 배포 규칙

- 무료(Hobby) 요금제는 계정 전체 하루 100회 배포 한도가 있다. 같은 계정의 모든 프로젝트가 나눠 쓴다
- `ignoreCommand`로 건너뛴 빌드도 하루 100회에 포함된다. 빌드 시간만 줄고 횟수는 푸시를 묶어야만 줄어든다. 푸시는 AGENTS.md Git 규칙대로 묶는다
- Root Directory 위치의 `vercel.json`에 `ignoreCommand`를 두어 하네스 문서만 바뀐 커밋은 빌드를 건너뛴다. 비교 기준은 `VERCEL_GIT_PREVIOUS_SHA`(마지막 성공 배포)를 우선 쓴다. `HEAD^`만 쓰면 코드와 문서 커밋을 함께 푸시할 때 코드가 배포되지 않는다
  - 앱이 레포 루트: `git diff --quiet ${VERCEL_GIT_PREVIOUS_SHA:-HEAD^} HEAD -- . ':!docs' ':!feature_list' ':!TASK.json' ':!HANDOFF.md' ':!AGENTS.md' ':!HARNESS.md' ':!CLAUDE.md' ':!CONVENTIONS.md' ':!stacks' || exit 1`
  - 모노레포 앱: 앱 폴더와 참조하는 공용 패키지·루트 의존성 파일만 나열한다(예: `-- . ../../packages ../../package.json ../../package-lock.json || exit 1`)
  - 명령 끝에 `|| exit 1`을 붙인다. Vercel은 최근 커밋 10개 정도만 받아오므로 비교 기준 커밋이 없으면 `git diff`가 128로 끝나 배포가 실패한다. 붙이면 이때 건너뛰지 않고 빌드한다
- "커밋했는데 배포 화면이 그대로"면 코드를 고치기 전에 `gh api repos/{owner}/{repo}/commits/<sha>/statuses`로 Vercel 상태부터 본다
