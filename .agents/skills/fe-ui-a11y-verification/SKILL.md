---
name: fe-ui-a11y-verification
description: >-
  Provides frontend verification checklists for responsive viewports, keyboard
  accessibility, UI states, SSE streaming with @assistant-ui/react, and Vitest/Next
  build checks in Clothing AI. Use when implementing or reviewing frontend UI.
---

# Frontend Standards — UI, Accessibility & Verification

## 1. UI State & Accessibility Checklist
- **Explicit States:** Every async or interactive flow must handle `loading`, `empty`, `success`, `partial`, `error`, and `retry` states explicitly.
- **Responsive Viewports:** Verify layout behavior across `320px`, `375px`, `768px`, and `1366px` (no horizontal overflow or clipped modals).
- **Accessibility:** Semantic HTML, keyboard navigation (`Tab`, `Enter`, `Escape`), visible focus rings, ARIA labels/roles, and adequate color contrast.
- **SSE & Chat:** Verify conversation state, SSE streaming, error mapping, and message rendering (`@assistant-ui/react`) without stale cached state.

## 2. Mandatory Frontend Verification Commands
Run real checks in `clothing-ai-frontend` before declaring work done:
1. Focused unit/component tests: `npx vitest run <test-file>`
2. Full test suite: `npm test` (`vitest run`)
3. Lint & type-check / production build: `npm run lint` and `npm run build`

Record exact commands and pass/fail counts in the final report.
