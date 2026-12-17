---
name: fde-test-strategy
description: Use to define the testing strategy for an FDE client project or module (unit, integration, API, UI, E2E, failure, regression, cross-repo) and write test scenarios with expected results.
---

# Testing Strategy

## Steps
1. List the acceptance criteria, business rules and edge cases in scope (`spec.md`, `requirements.md`).
2. Choose levels per item: unit, integration, API/contract, UI, E2E, failure/offline, security, performance, regression. Prefer the cheapest level that proves the behaviour.
3. Write cases in the module's `tests.md`: TC id, level, scenario, **expected result** (before running), what it covers.
4. Cover failure paths, abuse and timing/cutoff cases, not only the happy path.
5. Define test data (realistic, repeatable, no real personal data) and environment needs.
6. For cross-repo flows, define integration/E2E tests against the agreed contracts.
7. Update `TRACEABILITY.md` and run the gap check; review with `<WS>\standards\checklists\testing.md`.
8. Project-level strategy goes in `architecture/testing-strategy.md` (create when needed).

## Rules
- Record actual results with dates in `tests.md`; never mark a test passed without running it.
