# Validation Playbook

## 1. Discovery Verification
Run across three configurations:
1. **Backend isolated:** Expect 4 agents, `clothing-ai-core.md`, and 6 Skills (`4 gov-*` + `2 be-*`; zero `fe-*`).
2. **Frontend isolated:** Expect 4 agents, `clothing-ai-core.md`, and 6 Skills (`4 gov-*` + `2 fe-*`; zero `be-*`).
3. **Multi-folder (Backend + Frontend):** Expect 4 agents (zero duplicates), `clothing-ai-core.md`, and 8 Skills (`4 gov-*` + `2 be-*` + `2 fe-*`).

### Where to Inspect
- **Antigravity App:** `Settings → Projects → <project> → Customizations` (verifies counts, folder badges, and customization token total).
- **Antigravity CLI (`agy`):** `/agents`, `/skills`, and `/context`.

## 2. Behavioral Smoke Suite
1. **PO Human Gate:** Request a feature discovery/proposal -> activates `gov-delivery-lifecycle`, produces `FEAT-XXX` structure, and stops before implementation.
2. **Architect Backend:** Request `CachedContent` design review -> activates `be-cag-gemini-standards` + `gov-adr-architecture`, preserves CAG without suggesting Qdrant.
3. **Developer Frontend:** Request modal with catalog image -> activates `fe-nextjs-tailwind-standards` (`createPortal`, `@theme`, `NEXT_PUBLIC_API_URL`, `object-fit: contain`).
4. **QA Independent Review:** Request diff review -> activates `gov-qa-review-protocol`, enforces P0–P3, runs real test command, emits canonical verdict.
