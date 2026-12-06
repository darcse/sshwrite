# stacks/supabase.md — Supabase 규칙

- Supabase 클라이언트는 `lib/supabase/client.ts` (브라우저), `lib/supabase/server.ts` (서버) 분리 유지
- RLS는 모든 테이블에 활성화
- RLS 정책은 SELECT / INSERT / UPDATE / DELETE 4개 모두 생성
- 기본 패턴: `auth.uid() = user_id`
- `user_id`는 반드시 `supabase.auth`에서 가져온다 — 하드코딩 금지
- service role 키는 서버 전용이며 클라이언트 번들에 포함하지 않는다
- 실행한 SQL은 `docs/sql/`에 저장한다 (HARNESS.md 참조)
