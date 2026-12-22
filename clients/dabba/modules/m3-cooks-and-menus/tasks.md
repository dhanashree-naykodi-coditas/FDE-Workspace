# M3 Cooks and Menus: Tasks

Status: Draft · Last updated: 2026-12-21 · Owner of facts: ordered work and its status

**Gate B is approved for the local-development scope only (DEC-048). Start a task only after the repository is approved and the modules it depends on are built; production is out of scope.** No repository exists; technology comes from the project architecture stage (T-M1-000).

| ID | Task | Repo | Depends on | Covers | Tests | Status |
|---|---|---|---|---|---|---|
| T-M3-000 | Prerequisite: technology and repository decided (T-M1-000); M1 contracts final and M1 Gate B approved | [repo: dabba-backend] | T-M1-000 | all | | Done (local scope) |
| T-M3-001 | Cook profile and status with history | [repo: dabba-backend] | T-M3-000 | M3-FR-01, M3-FR-08, AC-M3-01, AC-M3-16 | TC-M3-08, TC-M3-09, TC-M3-24 | Done (local scope, 2026-12-22) |
| T-M3-002 | Dated capacity and its day view ("not set") | [repo: dabba-backend] | T-M3-001 | M3-FR-03, AC-001, AC-M3-03 | TC-M3-02, TC-M3-03, TC-M3-04 | Done (local scope, 2026-12-22) |
| T-M3-003 | Dated price | [repo: dabba-backend] | T-M3-001, OQ-061 | M3-FR-04, AC-016, AC-M3-04 | TC-M3-05 | Done (local scope, 2026-12-22) |
| T-M3-004 | Weekly menu with versions, change deadline, urgent notice for allergen changes, missing-menu alert | [repo: dabba-backend] | T-M3-001, M1 deadline parameters (OQ-047), M8 contract | M3-FR-02, M3-FR-15 to 17, AC-015, AC-M3-02, AC-M3-13 to 15 | TC-M3-01, TC-M3-17, TC-M3-21 to TC-M3-23 | Done (local scope, 2026-12-22) |
| T-M3-005 | Availability periods and events to M4 and M8 | [repo: dabba-backend] | T-M3-001, OQ-060 | M3-FR-05, AC-005, AC-M3-05 | TC-M3-06, TC-M3-15 | Done (local scope, 2026-12-22) |
| T-M3-006 | Declared diets | [repo: dabba-backend] | T-M3-001 | M3-FR-06, M3-BR-06, AC-M3-07 | TC-M3-10 | Done (local scope, 2026-12-22) |
| T-M3-007 | Cook-and-day view and customer public view with role-based fields | [repo: dabba-backend] | T-M3-002 to T-M3-005, M1 role table | M3-FR-07, M3-FR-09, AC-M3-08, AC-M3-09 | TC-M3-11, TC-M3-12 | Done (local scope, 2026-12-22) |
| T-M3-008 | Own-data access and permission checks | [repo: dabba-backend] | T-M3-001, M1 CheckAccess | AC-M3-06 | TC-M3-07 | Done (local scope, 2026-12-22) |
| T-M3-009 | Append-only change record | [repo: dabba-backend] | T-M3-002 to T-M3-006 | M3-FR-10, AC-M3-10 | TC-M3-13 | Done (local scope, 2026-12-22) |
| T-M3-010 | Reading M1 parameters (deadlines) with no defaults | [repo: dabba-backend] | OQ-047 | M3-FR-11, AC-M3-11 | TC-M3-14 | Done (local scope, 2026-12-22) |
| T-M3-011 | Cook app screens (capacity, menu, price, unavailability) | [repo: dabba-backend] | T-M3-007, OQ-022, OQ-064 | M3-NFR-02 | TC-M3-18 | Not started (UI) |
| T-M3-012 | Contract mocks of M3 operations for M4, M2, M5, M7 | [repo: dabba-backend] | T-M3-007 | design contracts | TC-M3-12 | Not started |
| T-M3-013 | Operations acting for a cook | [repo: dabba-backend] | OQ-064 | M3-FR-12 | none yet | Blocked (held) |
| T-M3-014 | Ratings | [repo: dabba-backend] | OQ-013, BR-009 confirmed | M3-FR-13 | none yet | Blocked (held) |
| T-M3-015 | Cook onboarding workflow (invite, profile, check record, activate) | [repo: dabba-backend] | T-M3-001 | M3-FR-14, AC-M3-12 | TC-M3-20 | Done (local scope, 2026-12-22) |
| T-M3-016 | Launch-volume check (50 cooks) | [repo: dabba-backend] | T-M3-007 | M3-NFR-01, M3-NFR-04 | TC-M3-19 | Not started |
| T-M3-017 | Cook's opt-in to replacement meals and delivery areas, in the cook-and-day view | [repo: dabba-backend] | T-M3-001, T-M3-007 | M3-FR-18, M3-FR-19, AC-M3-17, AC-M3-18 | TC-M3-25, TC-M3-26 | Done (local scope, 2026-12-22) |

Status values: Not started · In progress · Blocked · Done (acceptance verified)
Order: 000 → 001 → 002 to 006 → 007, 008 → 009, 010 → 011, 012 → 016; 013 to 015 only after their answers.

## DEC-035 working assumptions: tasks (added 2026-12-21)

| ID | Task | Repo | Depends on | Covers | Tests | Status |
|---|---|---|---|---|---|---|
| T-M3-018 | Weekday capacity and unavailability notice | [repo: dabba-backend] | T-M3-000, T-M1-014 | M3-FR-20, M3-FR-21, AC-M3-19, AC-M3-20 | TC-M3-27, TC-M3-28 | Done (local scope, 2026-12-22) |
| T-M3-019 | Price start rule | [repo: dabba-backend] | T-M3-000 | M3-FR-22, AC-M3-21 | TC-M3-29 | In progress (no backdating enforced; "next plan period" waits for M2 and X-1) |
| T-M3-020 | Customer-visible profile and operations entry | [repo: dabba-backend] | T-M3-000 | M3-FR-23, M3-FR-24, AC-M3-22, AC-M3-23 | TC-M3-30, TC-M3-31 | Done (local scope, 2026-12-22) |
| T-M3-021 | Per-meal ready mark | [repo: dabba-backend] | T-M3-000 | M3-FR-25, AC-M3-24 | TC-M3-32 | Done (local scope, 2026-12-22) |

## DEC-044 tasks (added 2026-12-22)

| ID | Task | Repo | Depends on | Covers | Tests | Status |
|---|---|---|---|---|---|---|
| T-M3-022 | Food-safety number at onboarding and on the profile | [repo: dabba-backend] | T-M3-000 | M3-FR-26, AC-M3-25 | TC-M3-33 | Done (local scope, 2026-12-22) |
