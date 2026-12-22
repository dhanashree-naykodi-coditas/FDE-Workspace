# Dabba: Acceptance Criteria

Last updated: 2026-12-20. Project-level criteria. Module-level criteria live in each module's `spec.md`. Written as Given / When / Then. Every criterion covers at least one REQ-/BR-/EC-.
Criteria are drafted only for items whose behaviour the user's answers of 2026-12-19 define clearly. AC-001, AC-002 and AC-004 to AC-033 are Approved (DEC-006 to DEC-011, DEC-014, DEC-017); only AC-003 (free trial) stays Proposed. Values in brackets are configurable parameters (DEC-005); no value is assumed.

| ID | Criterion | Covers | Status |
|---|---|---|---|
| AC-001 | Given a cook has set a daily capacity of N meals, When N meals are already allocated to her for a day, Then the platform allocates no further meal to her for that day. | REQ-022, BR-003 | Approved |
| AC-002 | Given the skip cutoff for a meal day is [cutoff], When a customer requests a skip before [cutoff], Then the meal is skipped and the customer's advance balance is adjusted for that meal. | REQ-003, REQ-025, BR-001, BR-002 | Approved |
| AC-003 | Given a customer has already used the free trial, When the same person tries to start a second trial with the same phone number or email, Then the platform refuses the second trial. | REQ-011, BR-007, EC-007 | Proposed |
| AC-004 | Given a customer has recorded an allergy or dietary preference, When the cook assigned to that customer's meal views the order, Then the allergy or preference is shown. | REQ-004, REQ-021 | Approved |
| AC-005 | Given a cook is marked unavailable for a day and another available cook has enough capacity, When the platform reassigns the meals, Then the meals go to the other cook and each affected customer is notified. | REQ-007, REQ-023, EC-003 | Approved |
| AC-006 | Given a rider cannot hand a meal to the customer directly, When the rider marks the handover at reception, Then the delivery is recorded as handed over at reception. | REQ-024, EC-005 | Approved |
| AC-007 | Given a user with an authorised operations role, When the user asks to see customer or cook information, Then the platform shows it. Given a user without an authorised operations role (any other role), When the user asks to see customer or cook information beyond the task-based visibility defined in the M1 spec (a customer sees own data; a cook sees the allergies and preferences of customers whose meals are allocated to her; a rider sees the delivery details of her assigned deliveries), Then the platform denies access. Reworded by DEC-019 (2026-12-20); the exact fields are a working assumption until the client confirms (OQ-042). | REQ-026, REQ-021, REQ-008 | Approved |
| AC-008 | Given cook payouts are weekly with a configured payout day, When the payout day arrives, Then the platform calculates each cook's payout for the week with the configured deductions. | BR-005 | Approved |
| AC-009 | Given a customer with an active subscription, When the customer requests a pause for a period before the applicable cutoff, Then no meals are allocated for the paused days and the advance balance is adjusted for them. | REQ-019, REQ-025 | Approved |
| AC-010 | Given a customer with a meal on a given day, When the customer requests a redirect to another address before the applicable cutoff, Then that day's meal is delivered to the new address. | REQ-020 | Approved |
| AC-011 | Given several cooks, When a customer asks for cooks, Then the suggested cooks include only cooks who have free capacity and can deliver to the customer's location. | REQ-018 | Approved |
| AC-012 | Given the platform, Then customers, cooks, riders and operations users each have their own interface. | REQ-001 | Approved |
| AC-013 | Given a steel box delivered with a meal, When the box is collected and when it is returned to the kitchen, Then the platform records each of the two events. | REQ-009, EC-006 | Approved |
| AC-014 | Given a delay, a missing meal, a cook becoming unavailable or a delivery issue, When it is detected or reported, Then an alert is sent to the operations team. | REQ-015 | Approved |
| AC-015 | Given a cook, When she publishes a weekly menu, Then the platform saves it as her menu for that week. | REQ-006 | Approved |
| AC-016 | Given a cook, When she sets or changes her meal price, Then the platform saves the price she entered. | BR-006 | Approved |
| AC-017 | Given the cutoff for a meal day has passed, When a customer requests a skip, pause or redirect for that day, Then the request is not accepted as a skip and the meal is prepared, delivered and counted as received. | BR-012, EC-002 | Approved |
| AC-018 | Given the operations team has approved an exception for a customer's late request, When the meal day is settled, Then the customer is not charged for the meal and the platform pays the cook [parameter] towards the ingredient cost. | BR-013, EC-001 | Approved |
| AC-019 | Given a customer reports a meal as not delivered within the reporting window, When the report is submitted, Then it is accepted automatically, the meal is not charged and the customer's advance balance is credited for it, whoever caused the issue; operations decides the cause afterwards (AC-023). | REQ-013, BR-001, BR-014 | Approved |
| AC-020 | Given a customer reports a wrong meal within the reporting window with a photo, When there is time before the delivery deadline, Then a replacement is sent and the customer is charged once for that meal day; otherwise the meal is not charged. The cost follows the cause (AC-026). | REQ-013, BR-008, BR-014, BR-015 | Approved |
| AC-021 | Given a customer reports a late meal within the reporting window, When the report is submitted, Then the customer's advance balance is credited [parameter]; the credit is not paid out as cash. Given the same meal is also wrong, Then the customer gets only the larger of the two remedies. | REQ-013, BR-014, BR-015 | Approved |
| AC-022 | Given a wrong-meal report has no photo, or a report is made after the reporting window, When it is submitted, Then no remedy is paid automatically and the report goes to an operations user, who may accept it. | BR-015 | Approved |
| AC-023 | Given an issue has been reported, When an operations user decides the cause, Then the platform stores the cause, the evidence (including the cook's "ready" time and the rider's pickup and delivery times) and the deciding user. | REQ-013, BR-016, BR-017, EC-008 | Approved |
| AC-024 | Given the cook or the rider contests the decision on a cause, When the contest is raised within [parameter] time of the decision, Then a designated lead reviews the case, and a cook's deduction for it is held until the lead decides. After the contest time has passed, the decision is final. | BR-016, EC-008 | Approved |
| AC-025 | Given a meal has been prepared, When the cook marks it "ready", Then the platform records the time of the mark for that meal. | BR-017 | Approved |
| AC-026 | Given the cause of an issue has been decided, When the remedy is settled, Then a cook-caused cost is deducted from her weekly payout, a rider-caused or platform-caused cost is paid by the platform, and a customer-caused issue gives no compensation. | REQ-013, BR-008, BR-005 | Approved |
| AC-027 | Given the cook did not mark a meal "ready", When an operations user decides the cause, Then the user decides from the remaining records and the replies of the cook and the rider, and stores the decision. | BR-016, BR-017, EC-008 | Approved |
| AC-028 | Given a meal is allocated to a cook for a day and a rider is assigned to it, When the rider marks the pickup at the kitchen, Then the platform records the pickup time for that meal. | REQ-008, BR-016 | Approved |
| AC-029 | Given a rider has picked up a meal, When the rider marks the meal as delivered or as handed over at reception, Then the platform records the delivery time for that meal. | REQ-008, REQ-024, BR-016 | Approved |
| AC-030 | Given the lunch delivery deadline is [lunch deadline], When a meal's recorded delivery time is later than [lunch deadline] (or the meal is not delivered by then), Then the platform flags it as late and alerts the operations team. | REQ-008, REQ-015, BR-014 | Approved |
| AC-031 | Given advance payments, refunds, compensation credits, platform-paid costs, cook payouts and deductions occurred during a month, When the month is closed, Then the platform shows the total of each category and lists any difference that does not reconcile. | REQ-016, BR-011 | Approved |
| AC-032 | Given a cook's deduction is held because the cook contested the cause (BR-016), When her weekly payout is calculated, Then the held amount is not deducted and is shown as held until the lead decides. | REQ-016, BR-005, BR-011, BR-016 | Approved |
| AC-033 | Given an issue's cause has been decided and its remedy settled, When finance looks at the records, Then the credit given to the customer and the party that bears the cost are recorded together with the issue and the decision. | REQ-016, BR-011, BR-014, BR-008 | Approved |

## Not covered yet
- Amounts, approvers and limits for late-cancellation exceptions (OQ-037). The rule itself is covered by AC-017 and AC-018.
- Compensation amounts and the reporting window (OQ-040), the late threshold (OQ-036), and allergy or Jain wrong meals (OQ-039). The rules are covered by AC-019 to AC-027 (Approved, DEC-014).
- The case with no replacement cook (OQ-010).
- Offline rider actions (OQ-016).
- AC-014 cannot be tested until "delay" has a threshold (OQ-036).
- REQ-005 (shared subscriptions) has no criterion: the sharing rules are open (OQ-020).
- AC-030 cannot be tested until the lunch deadline and the threshold for "late" have values (OQ-003, OQ-036, OQ-040). AC-031 to AC-033 depend on what finance needs at month end (OQ-019) and on OQ-041.
