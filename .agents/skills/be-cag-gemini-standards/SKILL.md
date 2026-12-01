---
name: be-cag-gemini-standards
description: >-
  Enforces Clothing AI backend standards for Python, FastAPI, SQLite WAL, and
  Context-Augmented Generation (CAG) via google-genai CachedContent over
  data/catalog_normalized.json. Use when designing, implementing, or reviewing
  backend AI pipelines, catalog context, or Gemini SDK integrations.
---

# Backend Standards — CAG, Gemini & FastAPI

## 1. Architecture & Stack Invariants
- **Runtime:** Python / FastAPI / SQLite WAL / Langfuse Cloud (`clothing-ai-backend`).
- **CAG Pattern:** Uses `google-genai` `CachedContent` over `data/catalog_normalized.json`.
- **Forbidden Silent Drift:** Never introduce Qdrant, vector databases, embeddings, or semantic retrieval unless explicitly requested and architecturally approved.
- **Inspect First:** Verify actual `requirements.txt`, `backend/app/`, and `.github/memory/project-context.md` before making claims.

## 2. CAG & Gemini Implementation Rules
- **Context Boundaries:** Explicitly separate global system instructions, catalog context, conversation history, and request-specific data.
- **Catalog Validation:** Validate `catalog_normalized.json` structure and required fields deterministically before sending context to Gemini; measure context size when choosing full vs. scoped context.
- **CachedContent Lifecycle:** Handle creation, reuse, expiration, invalidation, token limits, and model compatibility against the actual `google-genai` SDK version in use.
- **Resilience & Security:** Implement deterministic fallbacks, timeouts, bounded retries (avoid blindly retrying non-idempotent calls), and cancellation. Never log or expose internal prompts, API credentials, PII, or raw stack traces.

## 3. QA & Testing Strategy
- Use controlled fixtures/mocks for external Gemini calls in unit tests (`pytest`).
- Clearly separate mocked unit tests from live provider integration tests; never claim live Gemini integration was verified if only mocks ran.
- Check edge cases: missing, malformed, duplicated, stale, or oversized catalog context, plus cache stampedes and quota exhaustion.
