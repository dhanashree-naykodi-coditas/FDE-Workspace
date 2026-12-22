# M7 Payments and Finance: Tasks

Status: Draft · Last updated: 2026-12-21 · Owner of facts: work items and their order

All tasks are **Blocked**: there is no technology, repository or payment provider (T-M7-000), Gate B of M1 to M6 is held, and M8 is not specified. No implementation starts.

| ID | Task | Repo | Depends on | Traces to | Tests | Status |
|---|---|---|---|---|---|---|
| T-M7-000 | Decide technology, repository and payment provider (architecture stage; shared) | [repo: dabba-backend] | Gate A of M7 | all | none | Done (local scope, 2026-12-22) |
| T-M7-001 | Ledger entries, balances, reversal and change record | [repo: dabba-backend] | T-M7-000, M1 access | M7-FR-01, M7-FR-15, AC-M7-01, AC-M7-15 | TC-M7-01, TC-M7-18 | Done (local scope, 2026-12-22) |
| T-M7-002 | Instruction intake with action keys | [repo: dabba-backend] | T-M7-001 | M7-FR-14, AC-M7-14 | TC-M7-17 | Done (local scope, 2026-12-22) |
| T-M7-003 | Advance confirmation, AdvanceConfirmed to M2, failed and reversed payments, negative-balance flag | [repo: dabba-backend] | T-M7-002, M2 contract, payment provider (T-M7-000) | M7-FR-02, AC-M7-02, AC-M7-17 | TC-M7-02, TC-M7-20, TC-M7-21, TC-M7-29 | Done (local scope, 2026-12-22) |
| T-M7-004 | Charge for a meal received and the cook earning (two separate amounts) | [repo: dabba-backend] | T-M7-002, M3, M4, M5 contracts | M7-FR-03, M7-FR-08, AC-M7-03, AC-M7-08, AC-M7-18 | TC-M7-03, TC-M7-04, TC-M7-09, TC-M7-27 | Done (local scope, 2026-12-22) |
| T-M7-005 | Balance adjustment for skip, pause and redirect | [repo: dabba-backend] | T-M7-002, M2 contract | M7-FR-04, AC-M7-04 | TC-M7-05, TC-M7-24 | Done (local scope, 2026-12-22) |
| T-M7-006 | Not-charged, credit and exception handling | [repo: dabba-backend] | T-M7-002, M4 and M6 contracts | M7-FR-05 to M7-FR-07, AC-M7-05 to AC-M7-07 | TC-M7-06 to TC-M7-08 | Done (local scope, 2026-12-22) |
| T-M7-007 | Cost bearer, deduction, hold, release and reversal | [repo: dabba-backend] | T-M7-006, M6 contract | M7-FR-10, AC-M7-10 | TC-M7-12 to TC-M7-14 | Done (local scope, 2026-12-22) |
| T-M7-008 | Weekly payout run | [repo: dabba-backend] | T-M7-007, M1 parameters, OQ-089 | M7-FR-09, AC-M7-09 | TC-M7-10, TC-M7-11, TC-M7-22 | Done (local scope, 2026-12-22) |
| T-M7-009 | Month-end close and late-entry posting | [repo: dabba-backend] | T-M7-001, OQ-090 | M7-FR-11, M7-FR-16, AC-M7-11, AC-M7-16 | TC-M7-15, TC-M7-19 | Done (local scope, 2026-12-22) |
| T-M7-010 | Role-based money views | [repo: dabba-backend] | T-M7-001, M1 role table, OQ-031 | M7-FR-12, AC-M7-12 | TC-M7-16 | Done (local scope, 2026-12-22) |
| T-M7-011 | Read every value from M1; alert on "not set" | [repo: dabba-backend] | M1 GetParameter | M7-FR-13, AC-M7-13 | TC-M7-11 | Done (local scope, 2026-12-22) |
| T-M7-012 | Retry and wait behaviour for messages and missing answers | [repo: dabba-backend] | T-M7-002 | M7-NFR-03 | TC-M7-25 | Done (local scope, 2026-12-22) |
| T-M7-013 | Contract mocks for M1 to M6 and M8 | [repo: dabba-backend] | contract designs | all | all integration tests | Not started (the modules are wired to each other directly; separate mocks not built) |
| T-M7-014 | Platform charges and revenue | [repo: not decided] | BR-010, OQ-006 | M7-FR-17 | none yet | Blocked (held) |
| T-M7-015 | Free trial, referral reward, shared-subscription charging | [repo: not decided] | OQ-007, OQ-008, OQ-054 | M7-FR-18 | none yet | Blocked (held) |
| T-M7-016 | Refund of an unused advance with second-person approval | [repo: dabba-backend] | T-M7-003, M1 approver, OQ-041 | M7-FR-19, AC-M7-19 | TC-M7-28 | Done (local scope, 2026-12-22) |
| T-M7-017 | Rider pay, box deposit, failed-delivery charge | [repo: not decided] | OQ-038, OQ-015, OQ-075 | M7-FR-20 | none yet | Blocked (held) |

## DEC-035 working assumptions: tasks (added 2026-12-21)

| ID | Task | Repo | Depends on | Covers | Tests | Status |
|---|---|---|---|---|---|---|
| T-M7-018 | Receipts and the money model by day | [repo: dabba-backend] | T-M7-000 | M7-FR-21, M7-FR-26, M7-FR-28, AC-M7-20, AC-M7-25, AC-M7-27 | TC-M7-30, TC-M7-35, TC-M7-37 | Done (local scope, 2026-12-22) |
| T-M7-019 | Unused credit and cook payout details | [repo: dabba-backend] | T-M7-000, T-M1-014 | M7-FR-22, M7-FR-23, M7-FR-27, AC-M7-21, AC-M7-22, AC-M7-26 | TC-M7-31, TC-M7-32, TC-M7-36 | Done (local scope, 2026-12-22) |
| T-M7-020 | Finance role, month close and reports | [repo: dabba-backend] | T-M7-000, T-M1-012 | M7-FR-24, M7-FR-25, AC-M7-23, AC-M7-24 | TC-M7-33, TC-M7-34 | Done (local scope, 2026-12-22) |

## DEC-044 tasks (added 2026-12-22)

| ID | Task | Repo | Depends on | Covers | Tests | Status |
|---|---|---|---|---|---|---|
| T-M7-021 | Receipt number and held settlement of contested amounts | [repo: dabba-backend] | T-M7-000, T-M3-022 | M7-FR-29, M7-FR-30, AC-M7-28, AC-M7-29 | TC-M7-38, TC-M7-39 | Done (local scope, 2026-12-22) |
| T-M7-022 | PaymentProblem and AdvanceConfirmed events to M2 | [repo: dabba-backend] | T-M7-003 | M7-FR-31, AC-M7-30 | TC-M7-40 | Done (local scope, 2026-12-22) |
| T-M7-023 | Notice requests to M8 | [repo: dabba-backend] | T-M7-006, M8 contract | M7-FR-32, AC-M7-31 | TC-M7-41 | Done (local scope, 2026-12-22) |
