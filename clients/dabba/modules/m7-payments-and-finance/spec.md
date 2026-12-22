# M7 Payments and Finance: Specification

Status: Draft · Last updated: 2026-12-21 · Owner of facts: behaviour (what happens, for whom, in what order)

Everything here is `Proposed`. Requirements are in `requirements.md`; project-level rules are linked by ID, not copied. No amount, price or date is set.

## Actors
- **Customer:** pays the advance, sees her balance and entries.
- **Cook:** sees her earnings, deductions, held amounts and payouts with reasons.
- **Operations user:** sees what M1 allows; may not change the ledger.
- **Finance user:** sees the ledger, runs the weekly payout and the month-end close. Who they are and which app they use is open (OQ-031, OQ-043).
- **Other modules:** M1, M2, M3, M4, M5, M6, M8, and an external payment provider (not decided).

## Workflows

### W1 Advance payment
1. Trigger: a customer subscribes to a cook for a plan period (M2) and pays.
2. Steps (DEC-031): the money is collected through an external payment provider, so the platform never stores card details. M7 adds the confirmed advance to the customer's balance as an entry and tells M2 (AdvanceConfirmed); the subscription becomes active only then. The customer is told (M8).
3. Failure: a payment that fails before the start leaves the subscription "awaiting advance" and the customer is told. A payment reversed after the start is a reversing entry; finance is alerted; the subscription shows a payment problem; delivered meals stay charged; no new meal days are scheduled past the period until it is resolved. A balance that goes negative is shown and flagged to finance; renewal is only by a new advance (DEC-021).
4. Open: the amount of a plan (OQ-028, OQ-034), the provider, methods, fees and currency, and whether deliveries should stop at a zero balance (OQ-088).

### W2 Charge for a meal received
1. Trigger: M5 reports a meal delivered or handed over at reception, or the cutoff passed so the meal counts as received (BR-012).
2. Steps: M7 reads the customer's price for the plan (M1) and draws it from the balance as a charge, once per meal day (M7-BR-05). The customer charge and the cook earning are two separate amounts; the platform's share is their derived difference (DEC-031). The cook's earning is recorded for every meal she cooked and handed over (pickup recorded by M5), at her price in force on the meal day (M3), for the cook that cooked (M4 reassignment), whether or not the customer received it.
3. Outcome: the balance goes down when a meal is received; the cook's week goes up when the meal is handed over. A failed delivery caused by the rider or the platform is a platform-paid cost.
4. Open: plan prices, the platform share, and whether a cook is paid for a meal the customer did not receive (OQ-087).

### W3 Skip, pause or redirect before the cutoff
1. Trigger: M2 sends MealDayChanged for a skip, pause or redirect before the cutoff.
2. Steps: M7 makes sure the meal is not drawn: if it was reserved, the amount returns to the balance; if not yet charged, nothing is charged. A redirect keeps the meal charged; whether its price changes is open (M7-EC-13). Repeats are ignored (M7-FR-14).
3. Open: redirect pricing (OQ-023).

### W4 Remedy (not delivered, wrong, late)
1. Trigger: M4 sends MealUnfulfilled, or M6 sends a remedy instruction with a case link and an action key.
2. Steps: M7 applies it once: not charged and credited (not delivered), not charged (wrong meal with no time for a replacement), a fixed credit (late), or the larger of two. Credits go to the balance only (M7-BR-02). A replacement is charged once for the meal day and the replacement cook earns.
3. Outcome: the customer sees the entry; the case is linked to the entries (AC-033).
4. "Not charged" and "credited" mean one result, once: the meal draws nothing, so the customer keeps its value in her balance (DEC-031). M6 sends no amount; M7 reads the values from M1 and computes it (M7-BR-03).
5. Open: an extra credit on top of "not charged", if intended (OQ-087); the late credit amount (OQ-040).

### W5 Late-cancellation exception
1. Trigger: M6 sends an approved exception.
2. Steps: M7 does not charge the meal and records a payment to the cook of the set amount as a platform-paid cost. The cook's earning for that meal is not created, only the exception payment.
3. Open: amount, approver, limit (OQ-037).

### W6 Weekly cook payout
1. Trigger: the configured payout day arrives (BR-005).
2. Steps: for each cook M7 adds the week's earnings and exception payments, subtracts deductions for cook-caused costs, does not subtract held deductions (shown as held), and produces the payout entry. The cook sees each line with its reason. Finance sees the run before or after it is paid (open).
3. Failure: if a value is "not set", the run waits and finance is alerted. A negative total is not defined (M7-EC-04).
4. Open: payout day, deductions, how the money reaches the cook, minimum, failed payout, negative total (OQ-014, OQ-089).

### W7 Cost bearer, held deduction and release
1. Trigger: M6 sends the cause decision, a contest, or the lead's decision.
2. Steps: cook-caused: a deduction entry; platform-caused or rider-caused: a platform-paid cost entry; customer-caused: no entry. While a contest is open, the cook's deduction is held. On the lead's decision or the end of the contest period, M7 releases or applies it; when a decision changes, M7 reverses and re-posts. An amount now owed after a payout is taken from the next payout (M7-EC-07).
3. Open: what happens if the cook leaves (M7-EC-05).

### W8 Refund of an unused advance
1. Trigger: a customer leaves with an unused advance and a finance user requests a refund (DEC-031).
2. Steps: a second person approves the request (the approach of M1-FR-013). M7 records a refund entry and asks the payment provider to return the money to the customer's payment method. Compensation credits stay in the balance and are not refunded unless the client decides otherwise.
3. Open: the refund policy for unused advance and credit (OQ-041), timing and provider fees (OQ-088).

### W9 Month-end close
1. Trigger: a finance user closes the month (who and when are open, OQ-090).
2. Steps: M7 shows the total of each category and lists every difference that does not reconcile (AC-031). Late entries are posted in the open month with a reference (M7-FR-16).
3. Open: what finance needs, what went wrong last month (OQ-019), approvals before closing (OQ-090).

## State table: a held deduction
| From | Event | To | Rule |
|---|---|---|---|
| (none) | Cause decided as cook-caused | Deduction pending | M7-FR-10 |
| Deduction pending | Cook contests inside the period | Held | AC-032, M7-BR-04 |
| Held | Lead upholds | Deducted at the next payout | BR-016 |
| Held | Lead changes to not the cook | Released (reversed) | BR-016 |
| Deduction pending | Period ends without a contest | Deducted at the next payout | AC-024 |

## Roles and what they see
| Role | Own balance and entries | Cook earnings and payouts | Ledger and month-end | Source |
|---|---|---|---|---|
| Customer | her own | none | none | DEC-019 |
| Cook | none | her own, with reasons | none | DEC-019 |
| Rider | none | none | none | DEC-019 (rider pay is held) |
| Operations user | as M1 allows | as M1 allows | none | REQ-026 |
| Finance user | all | all | all; may run payout and close | open (OQ-031, OQ-043) |

## Acceptance criteria (module level)
| ID | Criterion | Traces to |
|---|---|---|
| AC-M7-01 | Given any money movement, When M7 records it, Then it is an entry with kind, amount, who, source and time, a balance equals the sum of its entries, an entry is never edited, and a correction is a reversing entry. | M7-FR-01, M7-BR-01 |
| AC-M7-02 | Given a customer's advance is confirmed, When M7 records it, Then the balance goes up, M2 is told once, and the subscription becomes active. | M7-FR-02 |
| AC-M7-03 | Given a meal is delivered, handed over at reception, or its cutoff passed, When M7 receives the event, Then the customer is charged once for that meal day, even if the event arrives twice or a replacement was sent. | M7-FR-03, M7-BR-05, AC-017 |
| AC-M7-04 | Given a meal is skipped, paused or redirected before the cutoff, When M2 reports it, Then the meal is not drawn from the balance. | M7-FR-04, AC-002 |
| AC-M7-05 | Given a meal is unfulfilled or reported not delivered, When M7 applies the remedy, Then the meal draws nothing and the customer keeps its value in her balance, once, with nothing added on top; given the same meal is reported twice, Then the remedy is applied once. | M7-FR-05, AC-019 |
| AC-M7-06 | Given a late meal, When M6 sends the remedy, Then the balance is credited the set amount and nothing is paid out as cash; given the meal is also wrong, Then only the larger remedy is applied. | M7-FR-06, AC-021 |
| AC-M7-07 | Given an approved exception, When M6 sends it, Then the meal is not charged and the cook is paid the set amount as a platform-paid cost. | M7-FR-07, AC-018 |
| AC-M7-08 | Given a cook cooked a meal and handed it over, When M7 records the earning, Then it uses her price in force on the meal day, the customer charge and the cook earning are two separate amounts, and for a replacement the cook that cooked earns. | M7-FR-08, M7-EC-08 |
| AC-M7-09 | Given the payout day, When M7 calculates the week, Then each cook's payout is earnings plus exception payments minus cook-caused deductions, a held deduction is not deducted and is shown as held, and a "not set" value stops the run with an alert. | M7-FR-09, AC-008, AC-032 |
| AC-M7-10 | Given a cause is decided, When M6 sends the bearer, Then a cook-caused cost is a deduction, a platform-caused or rider-caused cost is a platform-paid cost, a customer-caused issue creates no entry, each linked to the case, the decision and the remedy; given the decision changes, Then M7 reverses and re-posts. | M7-FR-10, AC-026, AC-033 |
| AC-M7-11 | Given a month's entries, When a finance user closes the month, Then M7 shows the total of each category and lists every difference that does not reconcile. | M7-FR-11, AC-031 |
| AC-M7-12 | Given each role, When it opens the money views, Then it sees only the fields allowed. | M7-FR-12 |
| AC-M7-13 | Given a parameter is "not set", When M7 needs it, Then no default is used, finance is alerted and the entry waits. | M7-FR-13 |
| AC-M7-14 | Given an instruction with an action key, When it arrives twice, Then it is applied once and the second answer repeats the first. | M7-FR-14 |
| AC-M7-15 | Given a change to an entry or a money parameter, When it is made, Then who, what, when, old and new are recorded, and a money parameter change needs the second approver. | M7-FR-15 |
| AC-M7-16 | Given an entry arrives after its month is closed, When M7 receives it, Then it is posted in the open month with a reference to the original month and shown in the next close. | M7-FR-16 |
| AC-M7-17 | Given an advance is not yet confirmed, Then the subscription stays awaiting advance; given a payment is reversed after the start, Then a reversing entry is recorded, finance is alerted, the subscription shows a payment problem, delivered meals stay charged and no new meal days are scheduled past the period; given a delivered meal would take the balance below zero, Then it is charged anyway and the negative balance is flagged to finance; and no card details are stored by the platform. | M7-FR-02, M7-EC-01, M7-EC-02, M7-DEC-007 |
| AC-M7-18 | Given a rider-caused or platform-caused failed delivery of a meal the cook handed over, When M6 sends the bearer, Then the cook is still paid and the cost is a platform-paid cost; given a cook-caused issue, Then no earning or a deduction is recorded per the decision. | M7-FR-08, M7-FR-10, BR-008 |
| AC-M7-19 | Given a customer leaves with an unused advance, When a finance user requests a refund, Then it takes effect only after a second person approves it, compensation credits are not refunded, and a refund entry is recorded. | M7-FR-19 |

## Out of scope for this spec
Platform charges and revenue, trial, referral, shared-subscription charging, rider pay, box deposit and failed-delivery charge are held (M7-FR-17, M7-FR-18, M7-FR-20).

## DEC-035 working assumptions: acceptance criteria (added 2026-12-21)

| ID | Criterion | Covers |
|---|---|---|
| AC-M7-20 | Given a confirmed payment, Then a receipt is issued with the amount and date and no tax line. | M7-FR-21 |
| AC-M7-21 | Given a customer who leaves with compensation credit, Then no cash is paid for that credit; a refund of unused paid advance needs a finance request and a second approver. | M7-FR-22 |
| AC-M7-22 | Given a weekly payout below the minimum `[parameter]`, Then it carries forward; given a failed payout, Then it is retried and finance is alerted; given a deduction above the week's earnings, Then the rest carries to the next week; given a cook who left, Then she is settled and any unpaid claim is recorded as a debt. | M7-FR-23 |
| AC-M7-23 | Given a closed month, When a late entry arrives, Then it goes to the next month with a note and the closed month is unchanged; a finance user can read and export but not change a posted entry. | M7-FR-24 |
| AC-M7-24 | Given a month, Then the reconciliation view and a spreadsheet export agree to the rupee. | M7-FR-25 |
| AC-M7-25 | Given a meal day, Then the customer charge equals the plan price, the cook's earning equals her price that day, and the platform share equals the difference and cannot be typed in. | M7-FR-26 |
| AC-M7-26 | Given a customer with credits in a month, When M6 asks, Then M7 returns the total and entries for that month only. | M7-FR-27 |
| AC-M7-27 | Given a meal day where the cook's price is above the plan price, Then the platform share is negative and shown, finance and operations get one alert that day, the cook is paid her price and the customer is charged the plan price. | M7-FR-28 |

## DEC-044 acceptance criteria (added 2026-12-22)

| ID | Criterion | Covers |
|---|---|---|
| AC-M7-28 | Given a receipt, Then it shows the cook's food-safety number and no GST line. | M7-FR-29 |
| AC-M7-29 | Given a weekly payout with a contested amount, Then that amount is held (or its settlement deferred) while the rest is paid; When the case is final, Then the held amount is paid or deducted per the decision. | M7-FR-30 |
| AC-M7-30 | Given a payment reversed after a subscription started, Then M7 sends PaymentProblem once to M2; When a later advance is confirmed, Then AdvanceConfirmed is sent; a repeated event is ignored by M2. | M7-FR-31 |
| AC-M7-31 | Given an advance confirmed, a payment problem, a payout, a held deduction and a reconciliation difference, Then each produces one notice request to M8 for its audience, with an action key; a repeat creates no second notice. | M7-FR-32 |
