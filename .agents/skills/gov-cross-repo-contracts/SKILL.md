---
name: gov-cross-repo-contracts
description: >-
  Ensures backward-compatible evolution of REST APIs, DTOs, SSE streams, and
  media URLs between clothing-ai-backend and clothing-ai-frontend. Use when
  proposing, implementing, or reviewing changes that touch shared contracts.
---

# Clothing AI — Cross-Repo Contracts (Backend ↔ Frontend)

## 1. Compatibility Boundaries
- `clothing-ai-backend` (FastAPI) and `clothing-ai-frontend` (Next.js) are decoupled repositories communicating over HTTP/JSON and SSE via `NEXT_PUBLIC_API_URL`.
- Treat existing endpoints, request/response schemas, SSE event payloads, and media paths (`/processed_pngs/...`, `/outputs/...`) as strict compatibility boundaries.

## 2. Contract Change Checklist
Before changing any shared contract:
1. **Inspect Both Sides:** Read the backend FastAPI router/Pydantic model AND the corresponding frontend TypeScript types (`types/*.ts`), API client, and SSE adapters (`__tests__/api-sse.test.ts`, `__tests__/chat-sse-adapter.test.ts`).
2. **Map All Consumers:** List every frontend component, hook, or test affected by the payload change.
3. **Backward-Compatible Evolution:** Prefer additive optional fields or explicit versioning over breaking renames/removals.
4. **Error Format Consistency:** Preserve structured error responses and verify frontend error mapping handles HTTP 4xx/5xx and stream interruptions explicitly.
5. **Media URL Resolution:** Backend returns relative media paths; frontend must resolve them via URL helpers (`getProductImageUrl` / `resolveImageUrl`) prefixed with `NEXT_PUBLIC_API_URL`.

## 3. Integrated Verification
- Run backend contract/router tests (`pytest`) AND frontend client/SSE tests (`npm test`).
- Never claim end-to-end integration is verified if only mocked unit tests were executed.
