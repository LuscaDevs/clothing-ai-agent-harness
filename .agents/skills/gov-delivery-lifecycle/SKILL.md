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
- Do not request the same analysis from multiple agents.
- Reuse verified results; pass paths and concise findings rather than entire conversation history.
- Parallelize only independent work with distinct outputs. Prefer sequential delegation when one agent's result is an input to another.
- Do not skip Architect or independent QA when the risk and scope require them merely to save tokens.
