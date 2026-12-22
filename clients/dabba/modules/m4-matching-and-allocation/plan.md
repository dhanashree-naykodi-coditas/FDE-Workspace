# M4 Matching and Allocation: Plan

Status: Draft · Last updated: 2026-12-21 · Owner of facts: scope, approach, order

Module approved in the candidate module list (DEC-018). Specified fourth, after M1, M2 and M3 (Gate A approved for all three, DEC-020, DEC-022, DEC-024). All `M4-` items are `Proposed` until the user confirms them. Documentation only: no code, technology, platform or repository is decided.

Module-level ID prefixes: `M4-FR-` functional, `M4-NFR-` non-functional, `M4-BR-` module rule, `M4-EC-` edge case, `AC-M4-` acceptance criterion, `T-M4-` task, `TC-M4-` test, `M4-DEC-` module decision, `M4-F-` review finding.

## Objective
Decide, for every meal day, which cook cooks the meal, without ever giving a cook more than she declared (BR-003), and keep the lunch promise when a cook cannot cook (BR-004, REQ-007). M4 also suggests cooks to a new customer (REQ-018). M2 says who needs a meal, M3 says who can cook it; M4 joins them. M5 then collects and delivers what M4 allocated.

## Scope
In scope:
- **Allocation:** one record per meal day saying which cook cooks it. By default it is the cook the customer subscribed to (DEC-021).
- **Capacity guard:** never allocate a cook more meals for a day than her declared capacity, even when requests arrive at the same moment (BR-003, AC-001).
- **Room for a new subscription:** tell M2 whether a cook has room, and hold it while the customer pays.
- **Cook suggestion** for a new customer: only cooks with free capacity who can deliver to the customer's location (REQ-018, AC-011), and who can serve the customer's diet (DEC-021, DEC-023).
- **Replacement** when a cook is unavailable, suspended or has left: find another cook (REQ-007, BR-004, EC-003, AC-005).
- **No replacement:** mark the meal unfulfilled and tell M7, M6, M8 and operations (BR-004, AC-014).
- **Freeing capacity** when M2 reports a skip, pause or approved exception (AC-009).
- **The cook's daily list:** the meals allocated to her, with dietary information (REQ-021, AC-004).
- **Allocation view** for M5, M7, M6 and operations.
- **Record** of every allocation decision, with the rule and inputs used.
- Held, placeholder only: ratings influencing order (REQ-014, BR-009), operations allocating by hand, shared subscriptions (REQ-005).

Out of scope (owned elsewhere or undecided):
- A cook's declared capacity, availability, menu, diets, status: M3. M4 reads them and never edits them.
- Subscriptions, skips, pauses, redirects, the cutoff: M2.
- Pickup, riders, delivery, the "ready" mark, steel boxes: M5.
- Prices, payments, payouts, balance: M7. Compensation cases and the decision on cause: M6. Messages and alerts: M8 (REQ-015, REQ-023).
- Accounts and roles: M1.
- The distance or area rule for "near" and delivery windows: undecided (OQ-066).

## Approach
Keep it small: 15 cooks, 2,000 subscribers at launch, 50 cooks possible later (REQ-017, DEC-004).
1. **One allocation per meal day**, defaulting to the subscribed cook; M4 owns "how many meals are allocated to a cook for a day" (`M4-DEC-001`).
2. **One shared rule chain** decides who is eligible, used for suggestions, room checks and replacements, so they never disagree (`M4-DEC-002`).
3. **Check and allocate in one step**, so two requests can never together pass a cook's capacity (`M4-DEC-003`).
4. **Never force a meal onto an ineligible cook.** If nobody qualifies the meal is unfulfilled and the approved no-charge and credit path applies (`M4-DEC-004`).
Alternatives and reasons: `decisions.md`.

## Dependencies
| Depends on | Type | Needed by (step) | Status |
|---|---|---|---|
| M1: access check including calls between modules, GetParameter (working days, lunch deadline and other values) | module | all workflows | M1 Gate A approved; contracts Proposed |
| M2: GetMealList(day), MealDayChanged, approved exceptions, the customer's location and dietary data | module | W1, W2, W5 | Gate A approved; contracts Proposed |
| M3: GetCookDayView, CookAvailabilityChanged, CookStatusChanged, declared diets, menu allergens | module | all workflows | Gate A approved; contracts Proposed |
| M5: reads the allocation; needs delivery feasibility and pickup details | module | W6, W7 | Not yet specified |
| M6: receives unfulfilled meals and allocation history as evidence | module | W4, W7 | Not yet specified |
| M7: not-charged and received meals; which cook cooked what | module | W4, W7 | Not yet specified |
| M8: notices to customers and cooks; operations alerts | module | W3, W4 | Not yet specified |
| Client answers OQ-065 to OQ-070 and OQ-013, OQ-024, OQ-030 | person | Spec sign-off, Gate B | Open |

## Execution sequence
1. Confirm the replacement rule and whether a replacement cook must accept (OQ-065).
2. Confirm how "near" and "can deliver" are decided (OQ-066).
3. Confirm how capacity is committed when a customer subscribes (OQ-067).
4. Confirm price, menu and diet differences on a replaced meal (OQ-068).
5. Confirm what the cook is told and when the day's list is final (OQ-069); manual allocation by operations (OQ-070).
6. Finalise the contracts with M2, M3, M5, M6, M7, M8 in `design.md`.
7. Gate B review; only then tasks `T-M4-*` may start.

## Risks and open questions
- **Replacement rule and acceptance** (OQ-065, `M4-F-001`): a replacement cook is given an extra meal on the day. D-013 says never push a cook beyond what she declared, and the pilot lost two cooks that way.
- **"Near" and "can deliver"** (OQ-066, `M4-F-002`): approved REQ-018 and AC-011 cannot be tested until the rule exists.
- **Capacity and the 130-meals-per-cook check** (OQ-030, OQ-067).
- **Safety:** matching by diet relies on cooks' declared diets and menu allergen data; a wrong match is a wrong meal (DEC-021, OQ-039).
- **Held:** ratings (REQ-014, BR-009, OQ-013), manual allocation (OQ-070), shared subscriptions (REQ-005, OQ-054).
