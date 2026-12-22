# M5 Delivery: Plan

Status: Draft · Last updated: 2026-12-21 · Owner of facts: scope, approach, order

Module approved in the candidate module list (DEC-018). Specified fifth, after M1 to M4 (Gate A approved for all four, DEC-020, DEC-022, DEC-024, DEC-026). All `M5-` items are `Proposed` until the user confirms them. Documentation only: no code, technology, platform or repository is decided.

Module-level ID prefixes: `M5-FR-` functional, `M5-NFR-` non-functional, `M5-BR-` module rule, `M5-EC-` edge case, `AC-M5-` acceptance criterion, `T-M5-` task, `TC-M5-` test, `M5-DEC-` module decision, `M5-F-` review finding.

## Objective
Get each allocated meal from the kitchen to the customer before lunch, and record what happened and when. The records are the evidence the platform uses to decide who caused a late or missing meal (BR-016) and to alert operations before the customer calls (D-030, REQ-015). The rider app must keep working when there is no network (REQ-010, D-020, D-022).

## Scope
In scope:
- **Delivery task:** one per allocated meal, with pickup kitchen, delivery address and handover instruction, and the lunch deadline (REQ-008).
- **Cook's "ready" mark** for each meal, with its time (BR-017, AC-025).
- **Riders:** profile and status; a rider is assigned to each task; riders pick up from several kitchens (D-020, AC-028).
- **Pickup and delivery records** with times, and handover at office reception (REQ-024, EC-005, AC-006, AC-028, AC-029).
- **Late and missing flags** and early warnings to operations (AC-030, REQ-015, AC-014).
- **Poor or no network:** the rider app saves actions on the phone, sends them later, and always shows a clear status (REQ-010, EC-004, D-022).
- **Steel boxes:** collection and return events (REQ-009, AC-013, EC-006).
- **Failed delivery:** the rider records that a meal could not be delivered, with a reason.
- **Delivery record** for M6 (evidence), M7 (what was received) and operations.
- Held, placeholder only: proof of delivery, customer-visible delivery status, rider live location.

Out of scope (owned elsewhere or undecided):
- Who cooks a meal and the capacity guard: M4. Where a meal goes and redirects: M2. A cook's kitchen details: M3.
- Rider pay, deductions, deposits, penalties, credits: M7 (rider engagement and pay: OQ-038; box deposit, penalty and loss: OQ-015).
- Deciding the cause of an issue and compensation cases: M6. Messages and alert delivery: M8.
- Accounts, roles and sign-in: M1.
- Route optimisation, maps and live tracking: not requested; not assumed.

## Approach
Keep it small: 15 cooks, 2,000 subscribers at launch (REQ-017, DEC-004); the number of riders is not known.
1. **One delivery task per allocated meal.** M5 owns its state; M4 owns who cooks, M2 owns where it goes (`M5-DEC-001`).
2. **Phone first, send later** for every rider action, and keep both the phone's time and the time the platform received it (`M5-DEC-002`).
3. **The "ready" mark and the rider's actions are separate facts.** A missing mark never blocks pickup (`M5-DEC-003`).
4. **Box events hang on the meal's delivery task.** Whether single boxes are identified is open (`M5-DEC-004`).
Alternatives and reasons: `decisions.md`.

## Dependencies
| Depends on | Type | Needed by (step) | Status |
|---|---|---|---|
| M1: access check, rider accounts (invite-only), GetParameter (lunch deadline, alert thresholds) | module | all workflows | M1 Gate A approved; contracts Proposed |
| M2: GetMealList(day) with address, handover instruction and redirects; MealDayChanged | module | W1, W9 | Gate A approved; contracts Proposed |
| M3: cook name, kitchen and pickup details | module | W1, W4 | Gate A approved; contracts Proposed |
| M4: GetAllocation(day), MealReassigned, MealUnfulfilled | module | W1, W9 | Gate A approved; contracts Proposed |
| M6: receives delivery records, late flags and failed deliveries | module | W5, W8, W10 | Not yet specified |
| M7: receives received and not-received meals; box rules later | module | W5, W7 | Not yet specified |
| M8: alerts to operations; notices to riders and cooks | module | W3, W8, W9 | Not yet specified |
| Client answers OQ-071 to OQ-078 and OQ-015, OQ-016, OQ-036, OQ-038 | person | Spec sign-off, Gate B | Open |

## Execution sequence
1. Confirm how riders are assigned and how a day's runs are planned (OQ-071).
2. Confirm which rider actions must work offline and how times are trusted (OQ-072).
3. Confirm steel-box tracking details (OQ-073), proof of delivery (OQ-074), failed deliveries (OQ-075).
4. Confirm early-warning thresholds (OQ-076) and the "ready" mark steps with cooks (OQ-077).
5. Finalise the contracts with M2, M3, M4, M6, M7, M8 in `design.md`.
6. Gate B review; only then tasks `T-M5-*` may start.

## Risks and open questions
- **Rider assignment and day planning** (OQ-071, `M5-F-001`): AC-028 assumes a rider is assigned, but nothing says how, by whom, or how many riders there are.
- **Offline behaviour and time evidence** (OQ-072, `M5-F-002`): REQ-010 is Proposed and not testable; the decision on cause (BR-016) depends on the recorded times, which a phone with a wrong or offline clock can spoil.
- **Steel boxes** (OQ-073, OQ-015): the pilot is losing many boxes; tracking events is approved, the money and loss rules are not.
- **The "ready" mark** (OQ-077, OQ-025): cooks have not been asked; marking each meal may be heavy for a cook with many.
- **Privacy:** riders see customer details; phone numbers and live location need rules (M5-F-008).
- **Held:** proof of delivery, customer-visible status (OQ-074, OQ-078).
