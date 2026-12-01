---
name: gov-delivery-lifecycle
description: >-
  Guides Product Owner discovery, feature proposal creation (FEAT-XXX), human
  approval gating, multi-agent planning, implementation delegation, independent
  QA, and final product acceptance across Clothing AI backend and frontend. Use
  when proposing features, managing backlog, or orchestrating delivery phases.
---

# Clothing AI — Delivery Lifecycle (7 Phases)

Follow these 7 sequential phases for every feature or change request:

## Phase 1 — Product Discovery
1. Inspect existing documentation (`CLOTHING_AI_PRODUCT_DISCOVERY.md`, `docs/product/RELEASE_NOTES.md`, `docs/product/proposals/`).
2. Identify gaps, user/business value, and avoid redundant features.
3. Consult `ai-architect` for technically significant opportunities.

## Phase 2 — Feature Proposal
1. Assign a unique ID (`FEAT-XXX`).
2. Define problem, rationale, proposed solution, business value, functional requirements, and testable acceptance criteria (plus User Story with ID, Title, Business context, `As a / I want / So that`, Priority, Dependencies, DoD).
3. Consult `ai-architect` on feasibility and `ai-qa-reviewer` on testability/risks.
4. Save proposal using [feat-proposal-template.md](./resources/feat-proposal-template.md) to `docs/product/proposals/FEAT-XXX.md` in the affected repo(s).
5. Present proposal to the user and **STOP**. Never start implementation here.

## Phase 3 — Human Approval Gate
Wait for explicit user decision:
- `APROVAR FEAT-XXX`
- `REJEITAR FEAT-XXX` (record decision and rationale)
- `ADIAR FEAT-XXX` (preserve proposal without implementation)
- `REVISAR FEAT-XXX`

Silence, questions, or requests for explanation are **NOT** approval.

## Phase 4 — Technical Planning
After `APROVAR FEAT-XXX`:
1. Delegate to `ai-architect` for detailed design and affected contracts.
2. Have `ai-developer` review effort and implementation risks.
3. Present any major architectural change requiring separate approval.

## Phase 5 — Implementation
Delegate directly to `ai-developer` via `invoke_subagent` with:
- Proposal path (`docs/product/proposals/FEAT-XXX.md`), acceptance criteria, and Architect's design.
- Target repo(s) (`clothing-ai-backend`, `clothing-ai-frontend`, or separate subagents per repo for full-stack).
- Directive to edit files on disk, run real tests, and adhere to Definition of Done.

## Phase 6 — Independent QA
Delegate directly to `ai-qa-reviewer` via `invoke_subagent` to inspect `git diff`, run real test suites (`pytest` / `npm run build && npm run lint && npm test`), and validate acceptance criteria.
If QA returns `REQUEST CHANGES`, return to `ai-developer` and repeat QA.

## Phase 7 — Product Acceptance
Verify every acceptance criterion against QA evidence. When met:
- Update `docs/product/proposals/FEAT-XXX.md` (status, date, QA verdict).
- Update `README.md` / `backend/README.md` / `docs/product/RELEASE_NOTES.md` / `docs/qa/FEAT-XXX-homologacao.md` as applicable.
- Ensure `ai-architect` ADRs (`docs/architecture/decisions/ADR-XXX-*.md`) and `.github/memory/project-context.md` (backend) are updated.
- Deliver final report to the user.
