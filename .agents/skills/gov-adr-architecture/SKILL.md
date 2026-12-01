---
name: gov-adr-architecture
description: >-
  Guides software and AI architecture discovery, 10-section technical proposals,
  and canonical Architecture Decision Records (ADR-XXX) for Clothing AI. Use
  when designing system changes, evaluating trade-offs, or documenting ADRs.
---

# Clothing AI — Architecture Workflow & ADR Protocol

## 1. Required Architecture Workflow
For every architecture task:
1. Inspect relevant source files, dependency manifests, tests, and existing docs.
2. Summarize current implementation with concrete file paths, classes, and functions.
3. State constraints, unknowns, and assumptions explicitly.
4. Present at least one viable design; compare alternatives when trade-offs matter.
5. Explain impact on backend, frontend, API contracts, AI provider, SQLite WAL, tests, build/bundle, deployment, and cost.
6. Define migration and rollback strategy for risky changes.
7. Obtain approval before implementing a major architectural change.
8. Create or update an ADR when a material decision is accepted.

## 2. Architecture Proposal Format (Brazilian Portuguese)
Structure proposals into these 10 sections, clearly labeling **facts**, **hypotheses**, and **recommendations**:
1. Contexto atual
2. Problema / objetivo
3. Opções consideradas
4. Arquitetura recomendada
5. Fluxo de dados
6. Contratos e componentes afetados
7. Riscos e trade-offs
8. Plano incremental
9. Estratégia de testes e observabilidade
10. Decisões que precisam de aprovação

## 3. Architecture Decision Records (ADRs)
For material decisions (new patterns, persistence/infra changes, API contract shifts, AI pipeline changes), create `docs/architecture/decisions/ADR-XXX-<slug>.md` using [adr-template.md](./resources/adr-template.md).
- In `clothing-ai-backend`: also update `.github/memory/project-context.md` (and `docs/operations/` if runtime/deployment changes).
- In `clothing-ai-frontend`: keep `docs/architecture/decisions/` separate from `docs/product/`.
- Never invent dates, metrics, or approvals.
