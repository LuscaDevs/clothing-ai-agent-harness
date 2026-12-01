---
name: fe-nextjs-tailwind-standards
description: >-
  Enforces Clothing AI frontend standards for Next.js App Router, React 19,
  TypeScript, Tailwind CSS v4 @theme tokens, portal modals, image containment,
  and NEXT_PUBLIC_API_URL resolution. Use when designing, coding, or reviewing
  frontend components and styles.
---

# Frontend Standards — Next.js & Tailwind CSS v4

## 1. Stack & Reference Docs
- **Stack:** Next.js (App Router, Turbopack), React 19, TypeScript, Tailwind CSS v4, `@assistant-ui/react`, `lucide-react`.
- **Inspect First:** Check `package.json`, `app/globals.css`, and `docs/redesign/TAILWIND_ARCHITECTURE.md` before choosing patterns or tokens.

## 2. Tailwind CSS v4 & Design System
- Use `@import "tailwindcss";` and `@theme` tokens in `app/globals.css` (`--color-page`, `--color-surface`, `--color-terracotta-*`, `--color-ink-*`, `--radius-*`), plus existing CSS Modules where used.
- **Forbidden Legacy Tokens:** Never use removed tokens (`--bg-page`, `--terracotta-*`, `--text-*`). Flag them as `P1/P2` in QA reviews.

## 3. Modals, Overlays & Image Bounds
- **Portal Modals:** Prefer reusing `ModalSheet` (`components/ui/modal-sheet.tsx`), which wraps `createPortal(..., document.body)` with `bg-overlay`, unified `z-index` scale (`z-modal`, `z-review`, `z-lightbox` in `app/globals.css` — avoid hardcoded `z-[10000]`), `max-h-[90dvh]`, `overflow-y-auto`, `Escape`/click-outside close, focus trap, and ARIA (`role="dialog"`, `aria-modal="true"`).
- **Image Containment:** Images inside cards and modals must always constrain bounds (`max-width: 100%; max-height: ...; object-fit: contain;`) so high-res images never overflow.
- **API URL Resolution:** Always prefix relative image paths (`/processed_pngs/...`, `/outputs/...`) using helpers (`getProductImageUrl` / `resolveImageUrl`) with `process.env.NEXT_PUBLIC_API_URL`.
- **Catalog Fidelity:** Distinguish AI-generated suggestions/images from verified catalog facts; never introduce mock data into production paths.
