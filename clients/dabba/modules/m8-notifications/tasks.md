# M8 Notifications: Tasks

Status: Draft · Last updated: 2026-12-21 · Owner of facts: work items and their order

All tasks are **Blocked**: there is no technology, repository, channel or provider (T-M8-000), Gate B of M1 to M7 is held, and the M1 contact read does not exist yet. No implementation starts.

| ID | Task | Repo | Depends on | Traces to | Tests | Status |
|---|---|---|---|---|---|---|
| T-M8-000 | Decide technology, repository, channels and message provider (architecture stage; shared) | [repo: dabba-backend] | Gate A of M8 | all | none | Done (local scope: dabba-backend; channels are local stand-ins) |
| T-M8-001 | Request intake with sender check and action keys | [repo: dabba-backend] | T-M8-000 | M8-FR-01, M8-FR-11, AC-M8-01, AC-M8-11 | TC-M8-01, TC-M8-11 | Done (local scope, 2026-12-22) |
| T-M8-002 | Recipient resolution and the M1 contact read | [repo: dabba-backend] | T-M8-001, M1 contact read, M1 roles | M8-FR-02, AC-M8-02 | TC-M8-02 | Done (local scope, 2026-12-22) |
| T-M8-003 | Channel configuration, routing and "not set" handling | [repo: dabba-backend] | T-M8-001, M1 GetParameter, DEC-033 (OQ-093 partly answered) | M8-FR-03, M8-FR-13, AC-M8-03, AC-M8-13 | TC-M8-03, TC-M8-13 | Done (local scope, 2026-12-22) |
| T-M8-004 | Delivery, state tracking, retry and the second channel | [repo: dabba-backend] | T-M8-003 | M8-FR-04, AC-M8-04 | TC-M8-04, TC-M8-15 | Done (local scope, 2026-12-22) |
| T-M8-005 | Templates, languages and the catalogue | [repo: dabba-backend] | T-M8-001, OQ-095 | M8-FR-08, AC-M8-08 | TC-M8-08, TC-M8-21 | Done (local scope, 2026-12-22) |
| T-M8-006 | Customer notice for a moved meal | [repo: dabba-backend] | T-M8-004, M4 contract | M8-FR-05, AC-M8-05 | TC-M8-05 | Done (local scope, 2026-12-22) |
| T-M8-007 | Operations alerts delivery | [repo: dabba-backend] | T-M8-004, M4, M5, M6 contracts | M8-FR-06, AC-M8-06 | TC-M8-06, TC-M8-16 | Done (local scope, 2026-12-22) |
| T-M8-008 | Urgent notices and escalation | [repo: dabba-backend] | T-M8-004, DEC-033 (OQ-094 partly answered) | M8-FR-07, AC-M8-07 | TC-M8-07, TC-M8-22 | Done (local scope, 2026-12-22) |
| T-M8-009 | Sign-in verification codes | [repo: dabba-backend] | T-M8-004, M1 contract | M8-FR-09, AC-M8-09 | TC-M8-09 | Done (local scope, 2026-12-22) |
| T-M8-010 | Delivery log and its view | [repo: dabba-backend] | T-M8-004 | M8-FR-10, M8-FR-12, AC-M8-10, AC-M8-12 | TC-M8-10, TC-M8-12 | Done (local scope, 2026-12-22) |
| T-M8-011 | Preferences and essential notices | [repo: dabba-backend] | T-M8-004, OQ-096 | M8-FR-14, AC-M8-14 | TC-M8-14 | Done through T-M8-017 (local scope, 2026-12-22) |
| T-M8-012 | Burst handling and urgent-first ordering | [repo: dabba-backend] | T-M8-004 | M8-NFR-02 | TC-M8-17 | Held |
| T-M8-013 | Contract mocks for M1 to M7 | [repo: dabba-backend] | contract designs | all | all integration tests | Blocked |
| T-M8-014 | Notice history, replies, customer delivery status | [repo: dabba-backend] | OQ-078, OQ-097 | M8-FR-15 | none yet | Blocked (held) |
| T-M8-015 | Quiet hours and marketing messages | [repo: dabba-backend] | OQ-096, REQ-012 | M8-FR-16, M8-FR-17 | none yet | Blocked (held) |

## DEC-035 working assumptions: tasks (added 2026-12-21)

| ID | Task | Repo | Depends on | Covers | Tests | Status |
|---|---|---|---|---|---|---|
| T-M8-016 | Template approval record and role recipients | [repo: dabba-backend] | T-M8-000 | M8-FR-18, AC-M8-15 | TC-M8-23 | Done (local scope, 2026-12-22) |
| T-M8-017 | Essential notices, preferences and notice history | [repo: dabba-backend] | T-M8-000, T-M1-014 | M8-FR-19, M8-FR-20, AC-M8-16, AC-M8-17 | TC-M8-24, TC-M8-25 | Done (local scope, 2026-12-22) |

## DEC-044 tasks (added 2026-12-22)

| ID | Task | Repo | Depends on | Covers | Tests | Status |
|---|---|---|---|---|---|---|
| T-M8-018 | Breach notice as an essential notice | [repo: dabba-backend] | T-M8-000, T-M8-017 | M8-FR-21, AC-M8-18 | TC-M8-26 | Done (local scope, 2026-12-22) |
