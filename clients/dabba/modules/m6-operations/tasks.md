# M6 Operations: Tasks

Status: Draft · Last updated: 2026-12-21 · Owner of facts: work items and their order

All tasks are **Blocked**: there is no technology or repository (T-M6-000), Gate B of M1 to M5 is held, and M7 and M8 are not specified. No implementation starts.

| ID | Task | Repo | Depends on | Traces to | Tests | Status |
|---|---|---|---|---|---|---|
| T-M6-000 | Decide technology and repository (architecture stage; shared with all modules) | [repo: dabba-backend] | Gate A of M6 | all | none | Done (local scope, 2026-12-22) |
| T-M6-001 | Alert entity, inbox, states and grouping | [repo: dabba-backend] | T-M6-000, M1 access | M6-FR-01, M6-FR-02, AC-M6-01, AC-M6-02 | TC-M6-01, TC-M6-02 | Done (local scope, 2026-12-22) |
| T-M6-002 | Case entity and report intake with the window and photo checks | [repo: dabba-backend] | T-M6-001, M5 record, M1 parameters | M6-FR-03, M6-FR-05, AC-M6-03, AC-M6-05 | TC-M6-03, TC-M6-09 | Done (local scope, 2026-12-22) |
| T-M6-003 | Automatic remedy and the one-remedy rule | [repo: dabba-backend] | T-M6-002, M7 contract | M6-FR-04, AC-M6-04 | TC-M6-04, TC-M6-05, TC-M6-07, TC-M6-08 | Done (local scope, 2026-12-22) |
| T-M6-004 | Replacement request to M4, time check and the "not charged" fallback | [repo: dabba-backend] | T-M6-003, M4 and M5 replacement operations (T-M4-019, T-M5-018) | M6-FR-16, AC-M6-16 | TC-M6-06, TC-M6-26 | Done (local scope, 2026-12-22) |
| T-M6-005 | Cook and rider replies | [repo: dabba-backend] | T-M6-002, M8 contract | M6-FR-07, AC-M6-07 | TC-M6-11 | Done (local scope, 2026-12-22) |
| T-M6-006 | Cause decision with guidance, required reason, "undecided" and the lead's weekly list, and frozen evidence | [repo: dabba-backend] | T-M6-005, M4 and M5 records | M6-FR-06, AC-M6-06 | TC-M6-10, TC-M6-23 | Done (local scope, 2026-12-22) |
| T-M6-007 | Settlement instruction to M7 and the case-decision-remedy link | [repo: dabba-backend] | T-M6-006, M7 contract | M6-FR-08, AC-M6-08 | TC-M6-12 | Done (local scope, 2026-12-22) |
| T-M6-008 | Contest, held deduction and lead review | [repo: dabba-backend] | T-M6-007, M1 lead | M6-FR-09, AC-M6-09 | TC-M6-13, TC-M6-14, TC-M6-15 | Done (local scope, 2026-12-22) |
| T-M6-009 | Late-cancellation exception | [repo: dabba-backend] | T-M6-001, M2 and M7 contracts | M6-FR-10, AC-M6-10 | TC-M6-16, TC-M6-17 | Done (local scope, 2026-12-22) |
| T-M6-010 | Safety incident handling and the cook's incident count | [repo: dabba-backend] | T-M6-003 | M6-FR-11, AC-M6-11 | TC-M6-18 | Done (local scope, 2026-12-22) |
| T-M6-011 | Change record, append-only | [repo: dabba-backend] | T-M6-001 | M6-FR-12, AC-M6-12 | TC-M6-19 | Done (local scope, 2026-12-22) |
| T-M6-012 | Role-based views of cases and alerts | [repo: dabba-backend] | T-M6-002, M1 role table | M6-FR-13, AC-M6-13 | TC-M6-20 | Done (local scope, 2026-12-22) |
| T-M6-013 | Read every value from M1; alert on "not set" | [repo: dabba-backend] | M1 GetParameter | M6-FR-14, AC-M6-14 | TC-M6-21, TC-M6-24 | Done (local scope, 2026-12-22) |
| T-M6-014 | Waiting-time alerts for cases and contests | [repo: dabba-backend] | T-M6-001 | M6-FR-15, AC-M6-15 | TC-M6-22 | Done (local scope, 2026-12-22) |
| T-M6-015 | Retry and not-delivered status for messages to M7 and M8 | [repo: dabba-backend] | T-M6-003 | M6-NFR-03 | TC-M6-25 | Done (local scope, 2026-12-22) |
| T-M6-016 | Credit limits and reports | [repo: not decided] | OQ-085, OQ-086 | M6-FR-17, M6-FR-19 | none yet | Blocked (held) |
| T-M6-017 | Rider deduction | [repo: not decided] | OQ-038 | M6-FR-18 | none yet | Blocked (held) |

## DEC-035 working assumptions: tasks (added 2026-12-21)

| ID | Task | Repo | Depends on | Covers | Tests | Status |
|---|---|---|---|---|---|---|
| T-M6-018 | Exception approval rules and reasons | [repo: dabba-backend] | T-M6-000, T-M1-014 | M6-FR-20, AC-M6-17 | TC-M6-27 | Done (local scope, 2026-12-22) |
| T-M6-019 | Monthly credit flag and repeat-incident view | [repo: dabba-backend] | T-M6-000, T-M1-014 | M6-FR-21, AC-M6-18 | TC-M6-28 | Done (local scope, 2026-12-22) |
| T-M6-020 | Alert acknowledgement, escalation and daily view | [repo: dabba-backend] | T-M6-000, T-M1-014 | M6-FR-22, AC-M6-19 | TC-M6-29 | Done (local scope, 2026-12-22) |
| T-M6-021 | Case replies, contests and report rules | [repo: dabba-backend] | T-M6-000 | M6-FR-23, M6-FR-24, AC-M6-20, AC-M6-21 | TC-M6-30, TC-M6-31 | Done (local scope, 2026-12-22) |
