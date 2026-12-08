# Clothing AI Agent Harness

Centralized, progressive-context agent harness for **Clothing AI** (`clothing-ai-backend` and `clothing-ai-frontend`), designed for **Google Antigravity** (App & CLI) using Architecture C (Hybrid).

## Contents

- **Canonical Agents (`.agents/agents/`):**
  - `product-owner` — Unified full-stack PM/PO, single backlog, human approval gate.
  - `ai-architect` — Full-stack & AI solutions architect, cross-repo contracts, ADRs.
  - `ai-developer` — Full-stack engineer supporting Backend, Frontend, or integrated delivery.
  - `ai-qa-reviewer` — Independent read-only QA & code reviewer with P0–P3 severity protocol.
- **Core Rule (`.agents/rules/clothing-ai-core.md`):** Minimal `always_on` invariants (< 1.5 KB).
- **Modular Skills (`.agents/skills/`):**
  - Governance (`gov-*`): `gov-delivery-lifecycle`, `gov-adr-architecture`, `gov-qa-review-protocol`, `gov-cross-repo-contracts`
  - Backend (`be-*`): `be-cag-gemini-standards`, `be-garment-image-fidelity`
  - Frontend (`fe-*`): `fe-nextjs-tailwind-standards`, `fe-ui-a11y-verification`
- **Exportable Manifests:** `.agents/agents.json`, `.agents/skills.json`, `.agents/rules.json`

## Documentation

- [Architecture & Progressive Context](docs/architecture.md)
- [Installation & Onboarding](docs/onboarding.md)
- [Validation Playbook](docs/validation-playbook.md)
- [Agent Context & Token Optimization (TECH-002)](docs/agent-context-optimization.md)
- [Changelog](CHANGELOG.md)
