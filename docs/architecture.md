# Harness Architecture — Clothing AI (Architecture C: Hybrid)

## Design goals
1. One canonical set of four agents across backend and frontend workspaces.
2. Progressive, task-relevant context rather than loading every protocol for every task.
3. Stack isolation: backend tasks use `be-*`, frontend tasks use `fe-*`, and shared governance Skills are activated only when relevant.
4. Least-privilege tools and explicit human approval for feature implementation.

## Context layers

| Layer | Mechanism | Intended use |
|---|---|---|
| Always-on | `.agents/rules/clothing-ai-core.md` and applicable repo-local instructions | Critical invariants only |
| Agent | One selected agent definition | Role, authority, task routing |
| Task-triggered | Relevant `.agents/skills/*/SKILL.md` | Detailed domain protocol |
| Reference | `docs/`, ADRs, project memory, templates | Read only when the task needs it |

Token figures are not guaranteed budgets. Actual injection and progressive-loading behavior depend on the Antigravity version, workspace configuration, and task. Verify the Customizations panel and actual task usage; do not infer runtime loading from this repository's folder structure.

## Delegation policy
- Do not spawn agents for simple questions or work the current agent can safely complete.
- Delegate only when specialization, independent review, or parallel independent work adds value.
- Do not duplicate discovery. Pass compact handoffs containing goal, scope/acceptance criteria, verified findings with paths, constraints, requested output, and checks.
- Reuse evidence when it remains valid; re-verify only changed or decision-critical details.
- Keep independent QA for implementation/release decisions. Token savings must not bypass approval, safety, or quality gates.

## Repository-specific context
Backend and frontend repo-local rules live in their respective product repositories, not in this harness. They should contain only stack-specific commands and local paths. Do not duplicate core governance or full Skill content there.

## Least-privilege tool matrix

| Agent | Read | Write/edit | Run | Web | Delegate | Message/question |
|---|---:|---:|---:|---:|---:|---:|
| `product-owner` | Yes | Yes | No | No | Yes | Yes |
| `ai-architect` | Yes | Yes | Yes | Yes | No | Message |
| `ai-developer` | Yes | Yes | Yes | No | No | Yes |
| `ai-qa-reviewer` | Yes | No | Yes | No | No | Message |
