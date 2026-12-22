# M1 Platform Foundation: Tasks

Status: Draft · Last updated: 2026-12-20 · Owner of facts: ordered work and its status

**Gate B is approved for the local-development scope only (DEC-047). Start a task only with your approval of the repository; production is out of scope.** No repository exists, so the repo tag is `[repo: not decided]`. Technology and platforms are not decided; they come from the project architecture stage (`T-M1-000`).

| ID | Task | Repo | Depends on | Covers | Tests | Status |
|---|---|---|---|---|---|---|
| T-M1-000 | Project architecture stage decides technology, platforms and repository for the shared base (outside M1; prerequisite) | [repo: dabba-backend] | OQ-022 answered; user approval | all | | Done (local scope: repository dabba-backend, TypeScript on Node, PostgreSQL 17; DEC-047) |
| T-M1-001 | Accounts, identity and sign-in per DEC-019 (phone code, verified email, invite-only cook and rider accounts, operations second step, limits, deactivation) | [repo: dabba-backend] | T-M1-000 | M1-FR-001, M1-FR-015, AC-M1-11, AC-M1-16 to AC-M1-18 | TC-M1-14, TC-M1-23 to TC-M1-25 | Done (acceptance verified, 2026-12-22) |
| T-M1-002 | Fixed role list and role assignment, including the lead assignment | [repo: dabba-backend] | T-M1-001, OQ-043 | M1-FR-002, M1-FR-007, AC-M1-05, AC-M1-09 | TC-M1-07, TC-M1-12, TC-M1-18 | Done (acceptance verified, 2026-12-22) |
| T-M1-003 | Permission rules and the access decision (default deny, fail closed) | [repo: dabba-backend] | T-M1-002 | M1-FR-003 to M1-FR-006, AC-007, AC-M1-01 to AC-M1-04 | TC-M1-01 to TC-M1-06, TC-M1-08 | Done (acceptance verified, 2026-12-22) |
| T-M1-004 | Interface access per role (customer, cook, rider, operations/admin) | [repo: dabba-backend] | T-M1-003 | M1-FR-003, AC-012, AC-M1-01 | TC-M1-01, TC-M1-02 | Done (acceptance verified, 2026-12-22) |
| T-M1-005 | Parameter registry with dated values, kind check and "not set" | [repo: dabba-backend] | T-M1-000, OQ-047 | M1-FR-008, M1-FR-009, M1-FR-012, AC-M1-06, AC-M1-10, AC-M1-12 | TC-M1-09, TC-M1-13, TC-M1-15, TC-M1-16 | Done (TC-M1-13 waits for M2) |
| T-M1-006 | Append-only change record for roles and parameters | [repo: dabba-backend] | T-M1-002, T-M1-005 | M1-FR-010, M1-NFR-05, AC-M1-07 | TC-M1-10 | Done (acceptance verified, 2026-12-22) |
| T-M1-007 | Admin operations: AssignRole, RemoveRole, ProposeParameterValue, ApproveParameterValue (second approver for money-related values, no self-approval), refused-attempt and personal-data-view records, idempotency | [repo: dabba-backend] | T-M1-003, T-M1-005, T-M1-006 | M1-FR-007, M1-FR-011, M1-FR-013, M1-FR-014, AC-M1-08, AC-M1-13 to AC-M1-15 | TC-M1-11, TC-M1-17, TC-M1-20 to TC-M1-22 | Done (acceptance verified, 2026-12-22) |
| T-M1-008 | Parameter definitions (names and kinds only, no values) for the table in `requirements.md` | [repo: dabba-backend] | T-M1-005, OQ-047 | M1-FR-008 | TC-M1-15 | Done (acceptance verified, 2026-12-22) |
| T-M1-009 | Contract tests or mocks of the logical operations so M2 and M3 can be built against them | [repo: dabba-backend] | T-M1-003, T-M1-005 | design contracts | Not built: M2 to M8 were built against the real M1, so separate mocks were not needed; TC-M1-13 is covered by `test/m1b.test.ts` |
| T-M1-010 | Scale and availability check at launch volumes | [repo: dabba-backend] | T-M1-003, T-M1-005, OQ-032 | M1-NFR-02, M1-NFR-03 | Done (local scope, 2026-12-22): correctness at 2,000 customers, 15 cooks, 20 riders and 5 operations users; response and availability figures not set (OQ-032) |
| T-M1-011 | GetContactDetails operation (read-only, only M8 may call it) | [repo: dabba-backend] | T-M1-001, T-M1-004 | M1-FR-016, AC-M1-19 | TC-M1-26 | Done (acceptance verified, 2026-12-22) |

Status values: Not started · In progress · Blocked · Done (acceptance verified)
Order: T-M1-000 → 001 → 002 → 003 → 004; 005 → 006 → 007; 008 and 009 follow 005 and 003; 010 last.

## DEC-035 working assumptions: tasks (added 2026-12-21)

| ID | Task | Repo | Depends on | Covers | Tests | Status |
|---|---|---|---|---|---|---|
| T-M1-012 | Multiple roles and the no-self-approval rule | [repo: dabba-backend] | T-M1-000 | M1-FR-017, M1-FR-018, AC-M1-20, AC-M1-21 | TC-M1-27, TC-M1-28 | Done (acceptance verified, 2026-12-22) |
| T-M1-013 | Account closure and record retention | [repo: dabba-backend] | T-M1-000 | M1-FR-019, AC-M1-22 | TC-M1-29 | Done (acceptance verified, 2026-12-22) |
| T-M1-014 | New parameters and the unset-value rule | [repo: dabba-backend] | T-M1-000 | M1-FR-020, M1-FR-021, AC-M1-23, AC-M1-24 | TC-M1-30, TC-M1-31 | Done (acceptance verified, 2026-12-22) |
| T-M1-015 | Consent, notice and incident records | [repo: dabba-backend] | T-M1-000 | M1-FR-022, M1-FR-023, AC-M1-25, AC-M1-26 | TC-M1-32, TC-M1-33 | Done (acceptance verified, 2026-12-22) |
