# M6 Operations: Plan

Status: Draft · Last updated: 2026-12-21 · Owner of facts: scope, approach, order

Module approved in the candidate module list (DEC-018). Specified sixth, after M1 to M5 (Gate A approved for all five, DEC-020, DEC-022, DEC-024, DEC-026, DEC-028). All `M6-` items are `Proposed` until the user confirms them. Documentation only: no code, technology, platform or repository is decided.

Module-level ID prefixes: `M6-FR-` functional, `M6-NFR-` non-functional, `M6-BR-` module rule, `M6-EC-` edge case, `AC-M6-` acceptance criterion, `T-M6-` task, `TC-M6-` test, `M6-DEC-` module decision, `M6-F-` review finding.

## Objective
Give the operations team one place to see problems before the customer calls (D-030, REQ-015) and to handle the cases that follow: a customer's report of a late, wrong or missing meal, the decision on who caused it, a contest, and the exception for a late skip request. The customer gets the remedy first and fault is decided afterwards (BR-014, DEC-012). The pilot ran this on messaging groups; M6 replaces them.

## Scope
In scope:
- **Alerts:** an inbox of things operations must act on, with who is handling each (REQ-015, AC-014, D-030).
- **Customer issue reports** (not delivered, wrong with a photo, late) within the reporting window, and the automatic remedy that follows (REQ-013, BR-014, BR-015, AC-019 to AC-022).
- **Cases** for reports outside the window or without a photo, which an operations user may accept (AC-022).
- **Cause decision** by any operations user from the recorded times and the replies of the cook and the rider, with the evidence stored (BR-016, BR-017, AC-023, AC-027, EC-008).
- **Settlement instruction** to M7: who bears the cost (BR-008, AC-026, AC-033).
- **Contest** by a cook or rider and review by the designated lead; a cook's deduction is held meanwhile (BR-016, AC-024, AC-032).
- **Late-cancellation exceptions:** an operations user approves or refuses; M2 skips the day, M7 does not charge and pays the cook (BR-013, EC-001, EC-002, AC-018).
- **Safety incidents:** an allergy or Jain wrong meal is an urgent incident, and repeat incidents for a cook are reviewed (DEC-021).
- **Record** of every change to alerts and cases.
- **Replacement meal** after a wrong-meal report: M6 asks M4, M5 creates an urgent task (working assumption, DEC-029).
- Held, placeholder only: a limit on credits, rider deductions, reports and dashboards.

Out of scope (owned elsewhere or undecided):
- Money itself: credits, charges, deductions, cook payments, reconciliation: M7 (BR-005, BR-011, REQ-016). M6 decides the remedy and the cost bearer; M7 applies them.
- The delivery and allocation records: M5 and M4. M6 reads them.
- Sending messages and alerts: M8.
- Accounts, roles, the lead assignment and parameters: M1.
- Rider pay and any deduction from it: OQ-038.

## Approach
Keep it small: 15 cooks, 2,000 subscribers, and an operations team of about three (D-030, REQ-017).
1. **Alert and case are different things.** An alert is something to act on now; a case is one customer issue to decide. One alert may lead to a case (`M6-DEC-001`).
2. **Remedy first, cause later.** The remedy follows approved rules and is sent to M7 at once; a person decides the cause afterwards (`M6-DEC-002`, DEC-012).
3. **Freeze the evidence** when the cause is decided, so later changes to the live records cannot change what the decision was based on (`M6-DEC-003`).
4. **The reviewer of a contest is not the person who decided** (`M6-DEC-004`).
Alternatives and reasons: `decisions.md`.

## Dependencies
| Depends on | Type | Needed by (step) | Status |
|---|---|---|---|
| M1: access check, roles, the lead assignment (AC-M1-09), GetParameter (reporting window, contest period and other values) | module | all workflows | M1 Gate A approved; contracts Proposed |
| M2: the exception request, ApplyApprovedException, the customer's report entry | module | W2, W6 | Gate A approved; contracts Proposed |
| M4: MealUnfulfilled, cook unavailability, allocation history | module | W1, W3 | Gate A approved; contracts Proposed |
| M5: GetDeliveryRecord, DeliveryLate, MealNotDelivered, could-not-deliver | module | W1, W2, W3 | Gate A approved; contracts Proposed |
| M7: applies credits, charges, deductions, cook payments | module | W2, W5, W6 | Not yet specified |
| M8: delivers alerts and notices (customer, cook, rider, operations) | module | W1, W2, W4 | Not yet specified |
| Client answers OQ-079 to OQ-086 and OQ-018, OQ-036, OQ-037, OQ-040 | person | Spec sign-off, Gate B | Open |

## Execution sequence
1. Confirm how a replacement meal is made after a wrong-meal report (OQ-079).
2. Confirm how the cause is decided, including when it cannot be decided (OQ-080).
3. Confirm alerts, exceptions, replies and contests (OQ-081 to OQ-083).
4. Confirm the customer's report details and abuse limits (OQ-084, OQ-085).
5. Finalise the contracts with M2, M4, M5, M7, M8 in `design.md`.
6. Gate B review; only then tasks `T-M6-*` may start.

## Risks and open questions
- **Replacement meal** (OQ-079, `M6-F-001`, working assumption DEC-029): the time value and a refund option are open; M4 and M5 gained an operation after their Gate A.
- **Cause rules** (OQ-080, `M6-F-002`, working assumption DEC-029): guidance and "undecided, platform bears" need the client's acceptance.
- **Money** (OQ-037, OQ-040): the late credit, the cook payment for an exception, the reporting and contest periods and who is the lead have no values.
- **Boundary with M7:** M7 is not specified yet; the split of who computes what must be settled (`M6-F-009`).
- **Safety:** allergy and Jain wrong meals (DEC-021, OQ-039).
- **Held:** credit limit, rider deductions, reports (OQ-085, OQ-038, OQ-086).
