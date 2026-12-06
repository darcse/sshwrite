# stacks/tailwind.md — Tailwind v4 규칙

- 커스텀 유틸 클래스는 반드시 `@layer utilities`에 정의
- 조합 선택자(`.prose h3` 등)는 `globals.css`에 넣으면 purge됨
  → 별도 CSS 파일로 분리 후 `layout.tsx`에서 import
- 다크모드 대응 시 Recharts 대신 SVG 차트 우선 사용 (CSS 변수 호환)
- Glass 스타일은 인라인 다크 클래스 대신 `globals.css` 유틸 클래스 사용
