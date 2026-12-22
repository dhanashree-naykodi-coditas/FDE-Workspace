# M2 Customer Subscriptions: Tasks

Status: Draft · Last updated: 2026-12-21 · Owner of facts: ordered work and its status

**Gate B is approved for the local-development scope only (DEC-048). Start a task only after the repository is approved and the modules it depends on are built; production is out of scope.** No repository exists; technology comes from the project architecture stage (T-M1-000 covers it for the shared base).

| ID | Task | Repo | Depends on | Covers | Tests | Status |
|---|---|---|---|---|---|---|
| T-M2-000 | Prerequisite: backend repository approved and M1 built to the contracts M2 uses (T-M1-000 resolved for the local scope, DEC-047; M1 Gate B approved for the local scope) | [repo: dabba-backend] | T-M1-000 | all | | Done (local scope) |
| T-M2-001 | Customer profile: addresses, allergies and preferences, with change history | [repo: dabba-backend] | T-M2-000, OQ-053 | M2-FR-02, AC-M2-09, AC-004 | TC-M2-13, TC-M2-14 | Done (local scope, 2026-12-22) |
| T-M2-002 | Subscription and its states; AdvanceConfirmed handling | [repo: dabba-backend] | T-M2-000, M7 contract | M2-FR-01, M2-FR-16 to 18, AC-M2-01, AC-M2-15, AC-M2-16 | TC-M2-01, TC-M2-11, TC-M2-23, TC-M2-24 | Done (local scope, 2026-12-22) |
| T-M2-003 | Meal days for the plan's working days | [repo: dabba-backend] | T-M2-002, working-day parameter | M2-FR-01, M2-DEC-001 | TC-M2-01 | Done (local scope, 2026-12-22) |
| T-M2-004 | Request handling: time stamp, cutoff read, decision, append-only record, idempotency, "cannot process now" | [repo: dabba-backend] | T-M2-003, OQ-056, M1 parameter kind "time of day N days before" | M2-FR-03, 06, 08, 09; AC-002, AC-017, AC-M2-02, 03, 10, 13, 14 | TC-M2-02 to TC-M2-05, TC-M2-15, TC-M2-16, TC-M2-20, TC-M2-22 | Done (local scope, 2026-12-22) |
| T-M2-005 | Pause handling, per-day judgement, resume | [repo: dabba-backend] | T-M2-004, OQ-035, OQ-051 | M2-FR-04, AC-009, AC-M2-04, 05 | TC-M2-06, TC-M2-07, TC-M2-09 | Done (local scope, 2026-12-22) |
| T-M2-006 | Redirect handling | [repo: dabba-backend] | T-M2-004, OQ-052 | M2-FR-05, AC-010, AC-M2-06 | TC-M2-08, TC-M2-09 | Done (local scope, 2026-12-22) |
| T-M2-007 | ApplyApprovedException for M6 | [repo: dabba-backend] | T-M2-004, M6 contract | M2-FR-07, AC-018, AC-M2-07 | TC-M2-10, TC-M2-11 | Done (local scope, 2026-12-22) |
| T-M2-008 | Meal list read-out with visibility per M1 role table | [repo: dabba-backend] | T-M2-003, T-M2-001, M4 contract | M2-FR-10, AC-M2-08 | TC-M2-12, TC-M2-13 | Done (local scope, 2026-12-22) |
| T-M2-009 | MealDayChanged events with retry and de-duplication | [repo: dabba-backend] | T-M2-004, M7 and M4 contracts | M2-FR-11, AC-M2-11 | TC-M2-17 | Done (local scope, 2026-12-22) |
| T-M2-010 | Customer views: subscription, meal days, cutoff shown before acting | [repo: dabba-backend] | T-M2-004, OQ-022 | M2-FR-12, AC-M2-12 | TC-M2-18 | Done (local scope, 2026-12-22) |
| T-M2-011 | Contract mocks of M2 operations for M4, M5, M6, M7 | [repo: dabba-backend] | T-M2-008, T-M2-007, T-M2-009 | design contracts | TC-M2-10, TC-M2-12 | Not started (contract mocks; the operations are callable as code) |
| T-M2-012 | Launch-volume check around the cutoff | [repo: dabba-backend] | T-M2-004 | M2-NFR-01, M2-NFR-03 | TC-M2-19 | Done (local scope: 60 customers, each request sent twice; the launch figure is not known) |
| T-M2-013 | Shared subscription | [repo: dabba-backend] | OQ-054 | M2-FR-13 | none yet | Superseded by T-M2-017 (M2-FR-22) |
| T-M2-014 | Free trial and one-trial check via M1 | [repo: dabba-backend] | OQ-007, OQ-055, BR-007 confirmed | M2-FR-14, AC-003 | TC-M2-21 | Superseded by T-M2-018 (M2-FR-23) |
| T-M2-015 | Referral reward | [repo: dabba-backend] | OQ-008, OQ-055 | M2-FR-15 | none yet | Blocked (held) |

Status values: Not started · In progress · Blocked · Done (acceptance verified)
Order: 000 → 001, 002 → 003 → 004 → 005, 006, 007 → 008, 009 → 010, 011 → 012; 013 to 015 only after their answers.

## DEC-035 working assumptions: tasks (added 2026-12-21)

| ID | Task | Repo | Depends on | Covers | Tests | Status |
|---|---|---|---|---|---|---|
| T-M2-016 | Pause limits, multi-day redirect and operations entry | [repo: dabba-backend] | T-M2-000, T-M1-014 | M2-FR-19, M2-FR-20, M2-FR-24, M2-FR-26, AC-M2-17, AC-M2-18, AC-M2-22, AC-M2-24 | TC-M2-25, TC-M2-26, TC-M2-30, TC-M2-32 | Done (local scope, 2026-12-22) |
| T-M2-017 | Diet list changes and shared subscriptions | [repo: dabba-backend] | T-M2-000 | M2-FR-21, M2-FR-22, AC-M2-19, AC-M2-20 | TC-M2-27, TC-M2-28 | Done (local scope, 2026-12-22) |
| T-M2-018 | Free trial rules | [repo: dabba-backend] | T-M2-000 | M2-FR-23, AC-M2-21 | TC-M2-29 | Done (local scope, 2026-12-22) |
| T-M2-019 | Report screen with photo limit | [repo: dabba-backend] | T-M2-000, T-M1-014 | M2-FR-25, AC-M2-23 | TC-M2-31 | Done (local scope, 2026-12-22) |
| T-M2-020 | Payment problem handling (PaymentProblem in, view and meal-day stop) | [repo: dabba-backend] | T-M2-000, T-M2-002 | M2-FR-27, AC-M2-25 | TC-M2-33 | Done (local scope, 2026-12-22) |
| T-M2-021 | SuggestCooks and the room hold on subscribe (hold, release, start on payment) | [repo: dabba-backend] | T-M2-002, M4 contract | M2-FR-28, AC-M2-26 | TC-M2-34 | Done (local scope, 2026-12-22) |
| T-M2-022 | Notice requests to M8 for request outcomes | [repo: dabba-backend] | T-M2-004, M8 contract | M2-FR-29, AC-M2-27 | TC-M2-35 | Done (local scope, 2026-12-22) |
