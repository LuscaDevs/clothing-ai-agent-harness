# Onboarding & Installation

## Prerequisites
Clone all three sibling repositories under the same parent directory (e.g., `Desenvolvimento/`):

```text
Desenvolvimento/
├── clothing-ai-agent-harness/
├── clothing-ai-backend/
└── clothing-ai-frontend/
```

## Integrating with Antigravity App (Verified Method)

> **Verified Behavior (Windows Antigravity App):** Workspace manifests (`.agents/skills.json`, `.agents/rules.json`) only resolve paths **inside** the same repository root; `../` and external absolute paths in workspace manifests are ignored by the Language Server boundary check.

Therefore, the supported integration for **Antigravity App** is adding `clothing-ai-agent-harness` as a **project folder** alongside your target repo(s):

1. **Multi-Folder Full-Stack Project (`clothing-ai-cag`):**
   - Folders: `clothing-ai-backend`, `clothing-ai-frontend`, `clothing-ai-agent-harness`.
   - Result: 4 canonical agents (zero collisions), `clothing-ai-core.md`, both repo-context rules, and all 8 progressive Skills.
2. **Backend Isolated Project:**
   - Folders: `clothing-ai-backend`, `clothing-ai-agent-harness`.
   - Result: 4 canonical agents, `clothing-ai-core.md`, `backend-repo-context.md`, and progressive Skills (Skills use lazy disclosure: only names/descriptions appear in the index; `fe-*` bodies are never loaded unless triggered).
3. **Frontend Isolated Project:**
   - Folders: `clothing-ai-frontend`, `clothing-ai-agent-harness`.
   - Result: 4 canonical agents, `clothing-ai-core.md`, `frontend-repo-context.md`, and progressive Skills.

## Per-Repository Local Context (At Cutover)
Each code repository keeps only a small local `model_decision` rule (plus Next.js `AGENTS.md` in frontend):
- `clothing-ai-backend/.agents/rules/backend-repo-context.md`
- `clothing-ai-frontend/.agents/rules/frontend-repo-context.md`

Legacy `.agents/agents/` folders in both repositories are removed **only** during the approved cutover phase.

## Versioning
Pin or tag releases in `clothing-ai-agent-harness` (`v1.0.0`, etc.). Always run the [Validation Playbook](validation-playbook.md) after upgrading.
