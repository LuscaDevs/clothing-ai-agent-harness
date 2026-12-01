# Harness Architecture — Clothing AI (Architecture C: Hybrid)

## Design Goals
1. **Single Source of Truth:** Eliminate ~76% instruction duplication across `clothing-ai-backend` and `clothing-ai-frontend`.
2. **Zero Collisions:** Replace 8 colliding agent definitions (4 duplicated names) with 4 canonical agents.
3. **Progressive Context:** Keep `always_on` and agent system prompts minimal; load protocols, checklists, and templates only when triggered.
4. **Stack Isolation:** Allow repositories opened independently to inherit only their relevant stack Skills (`be-*` vs. `fe-*`) plus shared `gov-*` Skills.

## 4-Layer Context Model

| Layer | Mechanism | Content | Budget |
| :--- | :--- | :--- | :--- |
| **1. Always-on** | `rules/clothing-ai-core.md` (`trigger: always_on`) + repo `AGENTS.md` | Critical invariants, repo map, human gate | < 800 tokens |
| **2. Task-triggered** | `.agents/skills/*/SKILL.md` (progressive disclosure) | 8 `gov-*`, `be-*`, `fe-*` Skills + `resources/` templates | ~30–40 tok/skill in index; full body on demand |
| **3. Repository-specific** | Local `.agents/rules/*-repo-context.md` (`glob` / `model_decision`) | Repo commands (`pytest` / `vitest`), local paths, env vars | < 400 tokens/repo |
| **4. Reference-only** | `docs/` & `.github/memory/` via `@path` | `DESIGN.md`, `UI_BASELINE.md`, `CLOTHING_AI_PRODUCT_DISCOVERY.md`, ADRs | 0 tokens upfront |

## Least-Privilege Tool Matrix

| Agent | `read_file` | `write_file` / `edit_file` | `run_command` | `search_web` | `invoke_subagent` / `manage_subagents` | `send_message` | `ask_question` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `product-owner` | Yes | Yes | No | No | Yes | Yes | Yes |
| `ai-architect` | Yes | Yes | Yes | Yes | No | Yes | No |
| `ai-developer` | Yes | Yes | Yes | No | No | Yes | Yes |
| `ai-qa-reviewer` | Yes | No | Yes | No | No | Yes | No |
