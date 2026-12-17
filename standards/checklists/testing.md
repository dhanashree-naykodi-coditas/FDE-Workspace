# Test Coverage Review

- [ ] Every Approved acceptance criterion has at least one test case (`TC-`), traced in `TRACEABILITY.md`.
- [ ] Every business rule has positive and negative tests.
- [ ] Every edge case (`EC-`) has a test or a documented reason it is not tested.
- [ ] Levels covered as relevant: unit, integration, API/contract, UI, E2E, regression.
- [ ] Failure scenarios: dependency down, timeout, bad input, partial failure, offline.
- [ ] Security and permission tests (access to others' data, role misuse).
- [ ] Test data is realistic, repeatable and free of real personal data.
- [ ] Expected results are written before running; actual results and dates recorded in `tests.md`.
- [ ] Cross-repo flows have integration/E2E tests against agreed contracts.
- [ ] Regression suite is run before release; flaky tests are fixed, not ignored.
