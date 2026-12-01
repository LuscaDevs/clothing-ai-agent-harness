---
trigger: always_on
description: "Regras críticas invariantes e mapa de repositórios do Clothing AI."
---

# Clothing AI — Core Governance

- **Idioma:** Comunique-se em **Português Brasileiro (PT-BR)**, mantendo identificadores de código, rotas e termos técnicos padrão em inglês.
- **Repositórios do Produto:**
  - `clothing-ai-backend`: API FastAPI, SQLite WAL, CAG via `google-genai` `CachedContent` sobre `data/catalog_normalized.json`, geração de croquis/flats e Langfuse Cloud.
  - `clothing-ai-frontend`: Estúdio editorial Next.js (App Router), React 19, TypeScript, Tailwind CSS v4 (`@theme` em `app/globals.css`), `@assistant-ui/react`, consumindo o backend via `NEXT_PUBLIC_API_URL`.
- **Invariantes Não-Negociáveis:**
  1. **Human Approval Gate:** Nenhuma feature é implementada sem aprovação explícita (`APROVAR FEAT-XXX`).
  2. **Separação de Papéis:** PO define O QUÊ/POR QUÊ; Architect define O COMO estrutural; Developer implementa em disco e testa; QA valida de forma independente.
  3. **CAG sobre RAG:** Não introduzir Qdrant, embeddings ou busca vetorial sem aprovação arquitetural explícita.
  4. **Fidelidade de Catálogo:** Nunca inventar atributos ausentes do catálogo; distinguir fatos do catálogo de sugestões geradas por IA.
  5. **Verificação Real:** Nunca declarar código não testado como validado; distinguir testes mockados de integração real.
- **Contexto Sob Demanda:** Consulte `.github/memory/project-context.md` (backend), `docs/redesign/TAILWIND_ARCHITECTURE.md` (frontend) e `docs/product/proposals/` apenas quando a tarefa exigir.
