---
trigger: always_on
description: "Invariantes críticas e mapa mínimo dos repositórios Clothing AI."
---

# Clothing AI — Core Governance

- **Idioma:** Português Brasileiro; preserve identifiers, rotas e termos técnicos em inglês.
- **Produto:** `clothing-ai-backend` (FastAPI, SQLite WAL, Gemini CAG/CachedContent) e `clothing-ai-frontend` (Next.js App Router, React, TypeScript, Tailwind v4, assistant-ui).
- **Invariantes:**
  1. **Aprovação humana:** não implementar feature sem `APROVAR FEAT-XXX`.
  2. **Papéis:** PO = produto/aceite; Architect = desenho técnico; Developer = implementação/testes; QA = revisão independente.
  3. **CAG:** não introduzir Qdrant, embeddings ou busca vetorial sem aprovação arquitetural explícita.
  4. **Catálogo:** não inventar atributos; diferenciar fatos catalogados de sugestões da IA.
  5. **Evidência:** não declarar validação sem testes reais; distinguir mocks de integrações reais.
  6. **Autor Git:** antes de commitar, garanta que `user.name`/`user.email` locais correspondam ao dono do repo (nunca use o padrão da VM `Antigravity <noreply@github.com>`).
- **Contexto sob demanda:** consulte o contexto específico do backend, a arquitetura Tailwind do frontend e propostas/ADRs somente quando a tarefa exigir.
