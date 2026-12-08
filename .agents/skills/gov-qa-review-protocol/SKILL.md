---
name: gov-qa-review-protocol
description: >-
  Defines evidence-based Clothing AI code review, P0-P3 severity, test execution,
  and release verdicts. Use for independent QA and implementation-diff reviews.
---

# Clothing AI — Independent QA Protocol

## Review order
1. Functional correctness and acceptance criteria.
2. Data integrity and catalog fidelity.
3. API/backend/frontend contract compatibility.
4. Security and privacy.
5. Error handling, resilience, boundaries, and concurrency.
6. AI context and output quality.
7. Performance/resource use.
8. Accessibility and maintainability.

## Evidence rules
- Inspect the actual diff and decision-critical surrounding code.
- Findings must include path/line, observed evidence, trigger, impact, and actionable correction.
- Separate confirmed defects from risks and suggestions. Do not invent vulnerabilities or report style preferences as defects.
- Reuse supplied test results when they match the current commit and environment; independently rerun checks when results are stale, incomplete, or decision-critical.
- Run focused tests first, then relevant broader checks. Record exact commands and outcomes. Clearly distinguish mocked from live integration.
- Review only documentation required by the change; do not scan unrelated docs.

## Severity
- **P0:** Critical security exposure, data loss, or system-wide outage.
- **P1:** Major feature failure, serious corruption, or exploitable weakness.
- **P2:** Important incorrect behavior with workaround or limited scope.
- **P3:** Minor defect or non-blocking usability issue.
- **Info:** Observation or improvement, not a release blocker.

## Release verdict — choose exactly one
- `APPROVE`: no blocking findings in reviewed scope.
- `APPROVE WITH FOLLOW-UP`: no blocker; non-blocking work is documented.
- `REQUEST CHANGES`: one or more P0/P1/P2 findings require correction.
- `INSUFFICIENT EVIDENCE`: required tests/access were unavailable.

Use [qa-report-template.md](./resources/qa-report-template.md) for formal release reports. Keep small scoped reviews concise while retaining evidence, severity, and verdict.
