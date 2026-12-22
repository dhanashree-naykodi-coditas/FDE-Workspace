# M3 Cooks and Menus: Plan

Status: Draft · Last updated: 2026-12-21 · Owner of facts: scope, approach, order

Module approved in the candidate module list (DEC-018). Specified third, after M1 and M2 (Gate A approved for both, DEC-020, DEC-022). All `M3-` items are `Proposed` until the user confirms them. Documentation only: no code, technology, platform or repository is decided.

Module-level ID prefixes: `M3-FR-` functional, `M3-NFR-` non-functional, `M3-BR-` module rule, `M3-EC-` edge case, `AC-M3-` acceptance criterion, `T-M3-` task, `TC-M3-` test, `M3-DEC-` module decision, `M3-F-` review finding.

## Objective
Hold everything that belongs to a cook and that other modules need: her profile and status, the weekly menu she publishes, the daily capacity she declares, the prices she sets, the days she cannot cook, the diets she can serve, and (held) her ratings (REQ-006, REQ-022, BR-003, BR-006, REQ-014, BR-009, D-013, D-017). M3 records what the cook says; M4 allocates meals within it (BR-003), M2 sells it to customers, and M7 pays her.

## Scope
In scope:
- Cook profile and status (invited, active, suspended, left), linked to her M1 account.
- Weekly menu: she publishes it (REQ-006, AC-015). Customers take it as published (DEC-021).
- Daily meal capacity she declares (REQ-022, BR-003, AC-001). M3 holds the figure; M4 enforces it when allocating.
- Her own meal prices, with history (BR-006, AC-016, D-017).
- Her availability: days or periods she cannot cook (D-016, EC-003); the trigger for replacement (REQ-007, AC-005).
- Diets and allergen exclusions she declares she can serve (new requirement from DEC-021; needs the user's approval here).
- The customer-facing view of a cook (name, menu, ratings; not phone or exact kitchen address, DEC-019).
- Record of every change to the above.
- Held, placeholder only: ratings (REQ-014, BR-009) and the cook onboarding workflow (application, vetting, approval).

Out of scope (owned elsewhere or undecided):
- Allocation of meals and the "never exceed capacity" check, cook suggestion, replacement choice: M4 (REQ-007, REQ-018, BR-003, BR-004).
- Subscriptions and customers: M2. Payouts, bank details, deductions: M7 (BR-005). Delivery, pickup and the cook's "ready" mark (BR-017): M5 (the mark is recorded in the cook app, read by M5 and M6). Messages: M8. Compensation cases: M6.
- Accounts, roles and sign-in: M1 (cook accounts are invite-only, DEC-019).
- Cook recruitment and vetting criteria (undecided, OQ-057); languages and platforms (OQ-022).

## Approach
Keep it small: 15 cooks at launch, 50 possible later (REQ-017, DEC-004).
1. **One owner per cook fact:** the cook (or operations on her behalf, if allowed) states capacity, menu, price, availability and diets; M3 stores them; other modules read, never edit (`M3-DEC-001`).
2. **Status above availability:** a cook's status (active, suspended, left) decides whether she can receive meals at all; availability decides which days (`M3-DEC-002`).
3. **Dated values with history** for prices, capacity and menus, in the same way as M1's parameters, so disputes and payouts can be explained with what was true then (`M3-DEC-003`).
4. **The customer sees a filtered view** of a cook, built from the M1 role table (`M3-DEC-004`).
Alternatives and reasons: `decisions.md`.

## Dependencies
| Depends on | Type | Needed by (step) | Status |
|---|---|---|---|
| M1: access check, accounts (invite-only cook accounts), GetParameter for any deadline values | module | all workflows | M1 Gate A approved; contracts Proposed |
| M4: reads capacity, availability, status, menu, diets, ratings; reacts to availability changes; suggests cooks | module | W3 to W6 | Not yet specified |
| M2: reads the cook, her menu and price for a subscription | module | W2, W4 | Gate A approved; contracts Proposed |
| M5: pickup and kitchen information; the "ready" mark | module | W7 | Not yet specified |
| M7: price and payout data; cook bank details are M7's | module | W4 | Not yet specified |
| M8: notices when a cook is unavailable or a menu changes | module | W3, W5 | Not yet specified |
| Client answers OQ-057 to OQ-064 and OQ-012, OQ-013, OQ-030, OQ-034 | person | Spec sign-off, Gate B | Open |

## Execution sequence
1. Confirm cook onboarding and the cook status model (OQ-057).
2. Confirm the menu content and how a published menu may change (OQ-058).
3. Confirm capacity, availability, price and diet details (OQ-059 to OQ-062, OQ-012).
4. Confirm the customer-facing profile and who may act for a cook (OQ-063, OQ-064).
5. Finalise the contracts with M4, M2, M5, M7 in `design.md`.
6. Gate B review; only then tasks `T-M3-*` may start.

## Risks and open questions
- **Onboarding and vetting** is undefined and has no owner: OQ-057, finding `M3-F-001` (M1-F-016 expects M3 to own the cook side).
- **Menu content and change rule:** allergen and diet information and what happens when a published menu changes: OQ-058, `M3-F-002`. This interacts with the allergy safety assumption (DEC-021).
- **Capacity:** weekday differences, a deadline, and a cook lowering it below meals already allocated (OQ-059, OQ-012); the 130-meals-per-cook check (OQ-030).
- **Availability:** how and how early a cook says she cannot cook; operations acting for her: OQ-060, OQ-064.
- **Prices:** Dabba does not control cook prices (D-017); the timing of a change and the relation to the customer price are open (OQ-061, OQ-034).
- **Diet declaration** is a new requirement that needs your approval, and its format is open (OQ-062).
- **Cooks may be low-tech users** ("aunties, retired people", D-003); smartphone ownership and language are not known (OQ-064, OQ-022). This is my inference from the call, not a stated fact.
- **Held:** ratings (REQ-014, BR-009, OQ-013).
