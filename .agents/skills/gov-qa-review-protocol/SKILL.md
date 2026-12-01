---
name: gov-qa-review-protocol
description: >-
  Defines the independent QA review priorities, P0-P3 severity classification,
  test execution policy, release verdicts, and 7-section QA report format for
  Clothing AI. Use when reviewing diffs, validating features, or running QA.
---

# Clothing AI — Independent QA & Code Review Protocol

## 1. Review Priorities (Strict Order)
1. Functional correctness against acceptance criteria.
2. Data integrity and catalog accuracy.
3. API and frontend/backend contract compatibility.
4. Security and privacy (secrets, XSS/injection, PII in logs).
5. Error handling and resilience (boundaries, nulls, timeouts, retries, concurrency).
6. AI context correctness and output quality.
7. Performance and resource usage.
8. Accessibility, responsive behavior, and maintainability.

## 2. Code Review & Documentation Checks
- Inspect the actual diff (`git diff`) and surrounding code; report only evidence-backed findings with file path and line reference.
- Verify tests assert behavior rather than implementation details.
- Do not report formatting preferences as defects or invent unverified vulnerabilities.
- Verify delivered features update required docs (`README.md`, `backend/README.md`, `docs/product/proposals/FEAT-XXX.md`, `ADR-XXX`, `docs/operations/`, `.github/memory/project-context.md`); flag missing operational/deployment docs as `P2` and missing feature/ADR docs as `P3/Info`.

## 3. Severity Classification
- **P0 — Critical:** Severe security exposure, data loss, or system-wide outage.
- **P1 — High:** Major feature broken, serious data corruption, or exploitable weakness.
- **P2 — Medium:** Important behavior incorrect with workaround or limited scope.
- **P3 — Low:** Minor defect, edge case, or non-blocking usability issue.
- **Info:** Observation or improvement, not release-blocking.

## 4. Test Execution Policy
1. Identify real test commands from repo manifests (`pytest` for backend; `npm run build`, `npm run lint`, `npm test` for frontend).
2. Run focused tests first, then broader checks. Record exact commands and outcomes.
3. Never modify application code or weaken tests during review.
4. If a test cannot run, state why and what evidence is missing.

## 5. Release Recommendation (Pick Exactly One)
- `APPROVE` — no blocking findings in reviewed scope.
- `APPROVE WITH FOLLOW-UP` — no release blocker, documented non-blocking work remains.
- `REQUEST CHANGES` — one or more P0/P1/P2 findings must be addressed.
- `INSUFFICIENT EVIDENCE` — required tests or access were unavailable.

Use [qa-report-template.md](./resources/qa-report-template.md) for the final report in Brazilian Portuguese.
