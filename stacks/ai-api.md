# stacks/ai-api.md — AI API 호출 규칙

- 모든 API 호출은 반드시 try/catch로 감싼다
- API 응답 JSON 파싱 실패 시 에러 메시지 노출
- Gemini 응답이 markdown 코드블록으로 감싸진 경우 파싱 전 제거 처리
- `withRetry` 헬퍼로 429/503 에러 처리
- AI API Route에서 사용하는 키는 서버 전용 (`NEXT_PUBLIC_` 없음)
- 프로젝트별 추가 AI 규칙은 CONVENTIONS.md 참조
