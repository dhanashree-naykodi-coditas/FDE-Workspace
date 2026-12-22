# M7 Payments and Finance: Plan

Status: Draft · Last updated: 2026-12-21 · Owner of facts: scope, approach, order

Module approved in the candidate module list (DEC-018). Specified seventh, after M1 to M6 (Gate A approved for all six, DEC-020, DEC-022, DEC-024, DEC-026, DEC-028, DEC-030). All `M7-` items are `Proposed` until the user confirms them. Documentation only: no code, technology, payment provider, platform or repository is decided.

Module-level ID prefixes: `M7-FR-` functional, `M7-NFR-` non-functional, `M7-BR-` module rule, `M7-EC-` edge case, `AC-M7-` acceptance criterion, `T-M7-` task, `TC-M7-` test, `M7-DEC-` module decision, `M7-F-` review finding.

## Objective
Hold every money movement in one place so the books reconcile at month end (BR-011, REQ-016, AC-031): what customers pay in advance, what is charged for meals received, credits and refunds, what cooks earn, what is deducted or held, what the platform pays out of its own pocket, and the weekly cook payout (BR-005). The pilot lost track of this (D-031). M7 applies the decisions of other modules; it never decides a cause or a remedy (`M7-DEC-002`).

## Scope
In scope:
- **Customer advance and balance:** advance payment for the plan period, the balance, a charge for each meal received, and balance adjustments for skipped, paused or redirected meals (REQ-002, REQ-025, BR-001, AC-002).
- **Credits and not-charged meals** from M4 and M6: late credit, wrong or missing meal, replacement charged once (BR-014, AC-019 to AC-021). Credits go to the advance balance only.
- **Late-cancellation exceptions:** the customer is not charged and the platform pays the cook a set amount (BR-013, AC-018).
- **Cook earnings and weekly payout:** earnings per meal received, deductions for cook-caused costs, held deductions, exception payments (BR-005, BR-006, AC-008, AC-032).
- **Platform-paid costs:** platform-caused and, for now, rider-caused costs, recorded with the case and the decision (BR-008, AC-033).
- **Month-end close:** the total of each category and a list of any difference that does not reconcile (BR-011, AC-031).
- **Ledger and change record:** append-only entries; corrections by reversal.
- Held, placeholder only: platform charges and revenue (BR-010 is Proposed), free trial (REQ-011), referral reward (REQ-012), shared-subscription charging (REQ-005), refund of unused credit (OQ-041), rider pay (OQ-038), steel box deposit (OQ-015), charge for a failed delivery (OQ-075), tax and invoices.

Out of scope (owned elsewhere or undecided):
- The decision on cause and remedy: M6. The meal list and cutoff: M2. Allocation: M4. Delivery records: M5. Sending messages: M8. Accounts, roles and parameters: M1.
- Which payment provider, which payment methods, and how the advance is collected: not decided (OQ-088).
- Rider pay (OQ-038). Revenue model (BR-010, OQ-006).

## Approach
Keep it small: 2,000 subscribers, 15 cooks, a finance team of unknown size (OQ-031).
1. **Append-only ledger.** Every money movement is an entry; balances are the sum of entries; a mistake is corrected by a reversing entry, never an edit (`M7-DEC-001`).
2. **M7 applies, M6 decides.** M6 says which remedy and which cost bearer; M7 holds the amounts and applies them once (`M7-DEC-002`, closes `M6-F-009` as a proposal).
3. **Draw-down balance.** The advance adds to the customer's balance and each meal received draws from it; a skipped or not-charged meal draws nothing (`M7-DEC-005`, pending OQ-087).
4. **Whole amounts in one currency unit** from M1 (`M7-DEC-004`).
Alternatives and reasons: `decisions.md`.

## Dependencies
| Depends on | Type | Needed by (step) | Status |
|---|---|---|---|
| M1: access check, roles (finance role open), GetParameter (payout day, deductions, late credit, exception payment, plans, charges, contest period, currency) | module | all workflows | Gate A approved; contracts Proposed |
| M2: MealDayChanged, exception skip, subscription and plan period; AdvanceConfirmed back to M2 | module | W1 to W3, W5 | Gate A approved; contracts Proposed |
| M3: GetCookDayView (the cook's price in force on the meal day) | module | W2, W6 | Gate A approved; contracts Proposed |
| M4: MealUnfulfilled, MealReassigned (the cook that cooked) | module | W2, W4 | Gate A approved; contracts Proposed |
| M5: MealDelivered, MealNotDelivered, GetDeliveryRecord | module | W2, W4 | Gate A approved; contracts Proposed |
| M6: credit, not-charged, deduction, held deduction and release, exception payment instructions with the case link | module | W4, W5, W7 | Gate A approved; contracts Proposed |
| M8: notices to customers and cooks, alerts to finance | module | W1, W6, W9 | Not yet specified |
| Payment provider (external) | external | W1, W8 | Not decided (OQ-088) |
| Client answers OQ-087 to OQ-092 and OQ-014, OQ-023, OQ-031, OQ-034, OQ-037, OQ-040, OQ-041 | person | Spec sign-off, Gate B | Open |

## Execution sequence
1. Confirm the money model: what a customer pays per meal and what the cook earns (OQ-087).
2. Confirm collection, refunds, failed payment and an empty balance (OQ-088).
3. Confirm payout details, finance users and month-end close (OQ-089, OQ-090).
4. Finalise the contracts with M2, M3, M4, M5, M6 and M8 in `design.md`.
5. Gate B review; only then tasks `T-M7-*` may start.

## Risks and open questions
- **Money model** (OQ-087, `M7-F-001`): no price relationship is approved; "not charged" and "credited" must mean one thing, not two.
- **Collection and refunds** (OQ-088, `M7-F-002`): nothing says how money comes in, what happens on a failed payment or an empty balance, or what a refund is.
- **Security:** payment and bank details are sensitive; the platform should not hold card data (recommendation only).
- **Values:** payout day, deductions, late credit, exception payment, plans and charges have no values (OQ-014, OQ-037, OQ-040, OQ-047).
- **Boundary with M6:** proposed in `M7-DEC-002`; needs the user's confirmation.
- **Held:** platform charges, trial, referral, shared subscription, rider pay, box deposit, failed-delivery charge.
