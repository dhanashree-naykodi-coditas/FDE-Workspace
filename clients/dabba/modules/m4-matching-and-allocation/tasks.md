# M4 Matching and Allocation: Tasks

Status: Draft · Last updated: 2026-12-21 · Owner of facts: ordered work and its status

**Gate B is approved for the local-development scope only (DEC-048). Start a task only after the repository is approved and the modules it depends on are built; production is out of scope.** No repository exists; technology comes from the project architecture stage (T-M1-000).

| ID | Task | Repo | Depends on | Covers | Tests | Status |
|---|---|---|---|---|---|---|
| T-M4-000 | Prerequisite: technology and repository decided (T-M1-000); M1, M2 and M3 contracts final and their Gate B approved | [repo: dabba-backend] | T-M1-000 | all | | Done (local scope) |
| T-M4-001 | Allocation records, states and the append-only decision record | [repo: dabba-backend] | T-M4-000 | M4-FR-01, M4-FR-12, AC-M4-01, AC-M4-11 | TC-M4-01, TC-M4-17 | Done (local scope, 2026-12-22) |
| T-M4-002 | Eligibility rule chain: active, available, capacity, diet, menu allergen, delivery area, accepts replacement | [repo: dabba-backend] | T-M4-001, M3 day view, T-M3-017 | M4-FR-03, M4-BR-01, M4-BR-03, M4-BR-05, AC-M4-03 | TC-M4-04, TC-M4-09 | Done (local scope, 2026-12-22) |
| T-M4-003 | Atomic capacity check and allocation (cook-day load) | [repo: dabba-backend] | T-M4-001 | M4-FR-02, M4-NFR-02, AC-001, AC-M4-02 | TC-M4-02, TC-M4-03 | Done (local scope, 2026-12-22) |
| T-M4-004 | Room holds for new subscriptions | [repo: dabba-backend] | T-M4-003, OQ-067, M2 contract | M4-FR-04, AC-M4-04 | TC-M4-05 | Done (local scope, 2026-12-22) |
| T-M4-005 | SuggestCooks (area match, most free capacity first) | [repo: dabba-backend] | T-M4-002, M2 contract | M4-FR-05, AC-011, AC-M4-05 | TC-M4-06, TC-M4-07 | Done (local scope, 2026-12-22) |
| T-M4-006 | Replacement on unavailability, suspension or leaving (consume M3 events), with the order and the latest time | [repo: dabba-backend] | T-M4-002, T-M4-003, M1 parameter | M4-FR-06, M4-FR-07, AC-005, AC-M4-06, AC-M4-15, AC-M4-16 | TC-M4-08, TC-M4-10, TC-M4-13, TC-M4-14, TC-M4-22 | Done (local scope, 2026-12-22) |
| T-M4-007 | Unfulfilled handling: events to M7, M6, M8, operations alert | [repo: dabba-backend] | T-M4-006, M6, M7, M8 contracts | M4-FR-08, M4-BR-04, AC-M4-07 | TC-M4-11 | Done (local scope, 2026-12-22) |
| T-M4-008 | Free capacity on skip, pause, exception (consume M2 events) | [repo: dabba-backend] | T-M4-003, M2 contract | M4-FR-09, AC-009, AC-M4-08 | TC-M4-12 | Done (local scope, 2026-12-22) |
| T-M4-009 | Cook's daily list | [repo: dabba-backend] | T-M4-001, OQ-069 | M4-FR-10, AC-004, AC-M4-09 | TC-M4-15, TC-M4-23 | Done (local scope, 2026-12-22) |
| T-M4-010 | Allocation view with role-based fields | [repo: dabba-backend] | T-M4-001, M1 role table | M4-FR-11, AC-M4-10 | TC-M4-16 | Done (local scope, 2026-12-22) |
| T-M4-011 | Reading M1 parameters with no defaults | [repo: dabba-backend] | OQ-047 | M4-FR-13, AC-M4-12 | TC-M4-18 | Done (local scope, 2026-12-22) |
| T-M4-012 | Idempotent and out-of-order event handling | [repo: dabba-backend] | T-M4-006, T-M4-008 | M4-FR-14, AC-M4-13 | TC-M4-19, TC-M4-20 | Done (local scope, 2026-12-22) |
| T-M4-013 | Contract mocks of M4 operations for M2, M5, M6, M7, M8 | [repo: dabba-backend] | T-M4-010 | design contracts | TC-M4-16 | Not started (contract mocks; the operations are callable as code) |
| T-M4-014 | Launch-volume check (2,000 meals, 50 cooks) | [repo: dabba-backend] | T-M4-006 | M4-NFR-01, M4-NFR-03, M4-NFR-04 | TC-M4-25 | Done (local scope: 40 meals and 6 cooks; the launch figure and lunch deadline are not known) |
| T-M4-015 | Capacity lowered below allocated | [repo: dabba-backend] | OQ-067 | M4-FR-15, AC-M4-14 | TC-M4-21 | In progress (capacity cut is reported to operations; which meals move stays held, OQ-067) |
| T-M4-016 | Ratings influence order | [repo: dabba-backend] | OQ-013, REQ-014 and BR-009 confirmed | M4-FR-16 | TC-M4-24 | Blocked (held) |
| T-M4-017 | Manual allocation by operations | [repo: dabba-backend] | OQ-070 | M4-FR-17 | TC-M4-24 | Done (as M4-FR-25, T-M4-022) |
| T-M4-018 | Operations alert for a redirect outside the cook's areas | [repo: dabba-backend] | T-M4-008, M8 contract | M4-FR-19, AC-M4-17 | TC-M4-26 | Done (local scope, 2026-12-22) |
| T-M4-019 | Replacement allocation on request from M6 (change after Gate A, DEC-029) | [repo: dabba-backend] | T-M4-008, M6 contract | M4-FR-20, AC-M4-18 | TC-M4-27 | Done (local scope, 2026-12-22) |

Status values: Not started · In progress · Blocked · Done (acceptance verified)
Order: 000 → 001 → 002, 003 → 004 to 008 → 009 to 012 → 013, 014; 015 to 017 only after their answers.

## DEC-035 working assumptions: tasks (added 2026-12-21)

| ID | Task | Repo | Depends on | Covers | Tests | Status |
|---|---|---|---|---|---|---|
| T-M4-020 | Per-day capacity check, shortfall alert and room hold | [repo: dabba-backend] | T-M4-000, T-M1-014 | M4-FR-21, M4-FR-22, AC-M4-19, AC-M4-20 | TC-M4-28, TC-M4-29 | Done (local scope, 2026-12-22) |
| T-M4-021 | Replacement notice and list final at cutoff | [repo: dabba-backend] | T-M4-000 | M4-FR-23, M4-FR-24, AC-M4-21, AC-M4-22 | TC-M4-30, TC-M4-31 | Done (local scope, 2026-12-22) |
| T-M4-022 | Manual replacement with the automatic filters | [repo: dabba-backend] | T-M4-000 | M4-FR-25, AC-M4-23 | TC-M4-32 | Done (local scope, 2026-12-22) |
