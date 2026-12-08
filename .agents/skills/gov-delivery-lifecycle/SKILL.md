---
name: gov-delivery-lifecycle
description: >-
  Governs Clothing AI feature proposals, explicit human approval, and delivery
  from planning through independent QA. Use for feature/change lifecycle work,
  not for simple questions or isolated explanations.
---

# Clothing AI — Delivery Lifecycle

Apply the phases relevant to the request; do not execute every consultation mechanically.

## 1. Discovery and proposal
1. Inspect relevant existing product docs and implementation; identify user value, constraints, and duplication.
2. Create a `FEAT-XXX` proposal with problem, rationale, scope, functional requirements, testable acceptance criteria, priority, dependencies, and Definition of Done.
3. Consult the Architect only for material technical uncertainty (architecture, AI/provider, persistence, security, performance, shared contracts, or cross-repo design). Consult QA before implementation only if acceptance testability or a material quality risk is unclear.
4. Save using [feat-proposal-template.md](./resources/feat-proposal-template.md) in the affected product repository.
5. Present the proposal and STOP.

## 2. Human approval gate
Implementation requires the user's explicit `APROVAR FEAT-XXX`. Also support `REJEITAR FEAT-XXX`, `ADIAR FEAT-XXX`, and `REVISAR FEAT-XXX`. Questions, silence, or discussion are never approval.

## 3. Technical planning
After approval, involve the Architect when material design or contract decisions exist. Ask the Developer for implementation risks/effort when useful. Escalate any separately approval-worthy architecture change before implementation.

## 4. Implementation
Delegate approved scope to the Developer with a compact handoff:
- proposal path and acceptance criteria;
- approved boundaries and relevant Architect decisions;
- verified findings with source paths (not copied source files);
- target repository and required tests.
Split backend/frontend agents only when their work can proceed independently. Avoid parallel agents on overlapping files or investigations.

## 5. Independent QA
Before release, delegate a read-only diff review to QA. Supply changed paths, acceptance criteria, test results, and known limitations. QA runs focused and relevant broader checks. If it returns `REQUEST CHANGES`, return only the findings and affected context to the Developer, then repeat QA on the new diff.

## 6. Product acceptance
Verify each acceptance criterion against QA evidence. Update the proposal status and only the docs/ADRs/context required by the actual change. Deliver a concise final report with test evidence and residual risks.

## Delegation efficiency
- No subagent for questions, explanations, or tasks the current agent can safely complete.
- Delegate bounded work with distinct deliverables; include exact target paths/line ranges when known, verified findings, constraints, acceptance criteria, and checks.
- Do not delegate broad repository discovery when a focused file/contract inspection will answer the question.
- Never ask multiple agents to repeat the same investigation. Reuse findings while the underlying commit/state is unchanged.
- Start independent discovery early enough to avoid keeping a large, idle parent thread waiting on serial delegation. Parallelize independent tasks in one batch when safe; do not parallelize dependent work or concurrent edits to overlapping files.
- Default to at most two concurrent subagents. A third or larger fan-out requires explicit justification of independence and expected value.
- Keep the parent/orchestrator focused on decisions, dependencies, approvals, and consolidation; do not duplicate the delegated analysis in the parent thread.
- Keep model selection stable within a conversation when user-controlled. If planning and implementation require different models, create a new implementation session from a compact handoff instead of switching models in an accumulated thread.
- At natural phase boundaries, or when active context approaches roughly 100K–150K tokens, assess a handoff. This is an operational checkpoint, not a provider limit or an instruction to discard context automatically.
- Do not trade away approval, security, evidence, or independent QA to reduce token consumption.

## Session handoff
Use [handoff-template.md](./resources/handoff-template.md) when a phase boundary, model change, long pause, or context growth makes a new session preferable. The handoff must preserve approved scope, decisions, evidence, changed paths, exact validation, open risks, next action, and approval state. The receiving session should not repeat discovery unless the referenced state/evidence has changed.
