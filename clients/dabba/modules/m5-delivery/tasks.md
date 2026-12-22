# M5 Delivery: Tasks

Status: Draft · Last updated: 2026-12-21 · Owner of facts: ordered work and its status

**Gate B is approved for the local-development scope only (DEC-048). Start a task only after the repository is approved and the modules it depends on are built; production is out of scope.** No repository exists; technology comes from the project architecture stage (T-M1-000).

| ID | Task | Repo | Depends on | Covers | Tests | Status |
|---|---|---|---|---|---|---|
| T-M5-000 | Prerequisite: technology and repository decided (T-M1-000); M1 to M4 contracts final and their Gate B approved | [repo: dabba-backend] | T-M1-000 | all | | Done (local scope) |
| T-M5-001 | Delivery task, states and the append-only change record | [repo: dabba-backend] | T-M5-000 | M5-FR-01, M5-FR-15, AC-M5-01, AC-M5-15 | TC-M5-01, TC-M5-18 | Done (local scope, 2026-12-22) |
| T-M5-002 | Task builder: create, update, cancel from M4, M2 and M3 events | [repo: dabba-backend] | T-M5-001, M2, M3, M4 contracts | M5-FR-01, M5-FR-11, AC-M5-11 | TC-M5-01, TC-M5-13, TC-M5-14, TC-M5-19 | Done (local scope, 2026-12-22) |
| T-M5-003 | Cook's "ready" mark | [repo: dabba-backend] | T-M5-001, OQ-077 | M5-FR-02, AC-025, AC-M5-02 | TC-M5-02 | Done (local scope, 2026-12-22) |
| T-M5-004 | Rider profile, status, check record and activation | [repo: dabba-backend] | T-M5-001 | M5-FR-14, AC-M5-14 | TC-M5-17 | Done (local scope, 2026-12-22) |
| T-M5-005 | Rider assignment: groups by kitchen and area, operations confirms, alert for unassigned tasks | [repo: dabba-backend] | T-M5-004, M1 parameter | M5-FR-03, AC-M5-03 | TC-M5-03 | Done (local scope, 2026-12-22) |
| T-M5-006 | Rider actions: pickup, delivered, handed over at reception | [repo: dabba-backend] | T-M5-001, T-M5-004 | M5-FR-04, M5-FR-05, AC-028, AC-029, AC-M5-04, AC-M5-05 | TC-M5-04, TC-M5-05 | Done (local scope, 2026-12-22) |
| T-M5-007 | Rider view with role-based fields | [repo: dabba-backend] | T-M5-006, M1 role table | M5-FR-06, M5-NFR-05, AC-M5-06 | TC-M5-06 | Done (local scope, 2026-12-22) |
| T-M5-008 | Phone-first sending, the day saved on the phone and wiped at day end, idempotent actions, the status shown to the rider, and the adjusted phone time | [repo: dabba-backend] | T-M5-006 | M5-FR-09, M5-BR-02, M5-NFR-02, AC-M5-09, AC-M5-17 | TC-M5-09, TC-M5-10, TC-M5-11 | In progress (server side done: idempotent actions, adjusted time, flags; the phone app, saved day and status display are not built) |
| T-M5-009 | Clock watcher: early warnings and late flags | [repo: dabba-backend] | T-M5-006, M1 parameters, M8 contract | M5-FR-07, M5-FR-08, AC-030, AC-M5-07, AC-M5-08 | TC-M5-07, TC-M5-08 | Done (local scope, 2026-12-22) |
| T-M5-010 | Steel-box events and outstanding list | [repo: dabba-backend] | T-M5-006, OQ-073 | M5-FR-10, AC-013, AC-M5-10 | TC-M5-12 | Done (local scope, 2026-12-22) |
| T-M5-011 | Could not deliver | [repo: dabba-backend] | T-M5-006, OQ-075 | M5-FR-12, AC-M5-12 | TC-M5-15 | Done (local scope, 2026-12-22) |
| T-M5-012 | Delivery record view and events to M6 and M7 | [repo: dabba-backend] | T-M5-006, M6, M7 contracts | M5-FR-13, AC-M5-13 | TC-M5-16, TC-M5-20, TC-M5-21 | Done (local scope, 2026-12-22) |
| T-M5-013 | Reading M1 parameters with no defaults | [repo: dabba-backend] | OQ-047 | M5-FR-16, AC-M5-16 | TC-M5-08 | Done (local scope, 2026-12-22) |
| T-M5-014 | Contract mocks of M5 operations for the rider app, cook app, M6, M7, M8 | [repo: dabba-backend] | T-M5-012 | design contracts | TC-M5-16, TC-M5-22 | Not started (contract mocks; the operations are callable as code) |
| T-M5-015 | Launch-volume and burst check (2,000 tasks, saved actions arriving together) | [repo: dabba-backend] | T-M5-008 | M5-NFR-01 to M5-NFR-03 | TC-M5-26 | Done (local scope: 30 riders' actions sent twice; the launch figure is not known) |
| T-M5-016 | Proof of delivery | [repo: dabba-backend] | OQ-074 | M5-FR-17 | TC-M5-23 | Blocked (held) |
| T-M5-017 | Customer-visible status and live location | [repo: dabba-backend] | OQ-078 | M5-FR-18 | TC-M5-24 | Blocked (held) |
| T-M5-018 | Urgent replacement delivery task (change after Gate A, DEC-029) | [repo: dabba-backend] | T-M5-001, M4 contract | M5-FR-19, AC-M5-18 | TC-M5-27 | Done (local scope, 2026-12-22) |

Status values: Not started · In progress · Blocked · Done (acceptance verified)
Order: 000 → 001 → 002 to 004 → 006 → 007 to 013 → 014, 015; 005, 016, 017 only after their answers.

## DEC-035 working assumptions: tasks (added 2026-12-21)

| ID | Task | Repo | Depends on | Covers | Tests | Status |
|---|---|---|---|---|---|---|
| T-M5-019 | Failed-delivery reasons and reception photo | [repo: dabba-backend] | T-M5-000 | M5-FR-20, M5-FR-21, AC-M5-19, AC-M5-20 | TC-M5-28, TC-M5-29 | Done (local scope, 2026-12-22) |
| T-M5-020 | Steel-box counts and limit | [repo: dabba-backend] | T-M5-000, T-M1-014 | M5-FR-22, AC-M5-21 | TC-M5-30 | Done (local scope, 2026-12-22) |
| T-M5-021 | Late and early-warning events; delivery record | [repo: dabba-backend] | T-M5-000, T-M1-014 | M5-FR-23, M5-FR-24, AC-M5-22, AC-M5-23 | TC-M5-31, TC-M5-32 | Done (local scope, 2026-12-22) |
