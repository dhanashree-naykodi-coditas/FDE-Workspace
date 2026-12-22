# M7 Payments and Finance: Tests

Status: Draft · Last updated: 2026-12-21 · Owner of facts: test cases and results

Test cases only; nothing is run (no code exists). Prices, credits, payout day and similar values are not set, so each test uses a **test value** that stands in for the client's value and is not a business value. "Held" means the test waits for an open question. The results column stays empty until implementation.

| ID | Type | Scenario | Expected result | Traces to | Result |
|---|---|---|---|---|---|
| TC-M7-01 | API | Record an advance, a charge and a credit; try to edit one; reverse one. | Each is an entry; the balance equals the sum; the edit is refused; the reversal is a new entry. | AC-M7-01, M7-BR-01 | |
| TC-M7-02 | Integration (M2 mock) | An advance is confirmed; the same confirmation arrives twice. | The balance rises once; M2 is told once; the subscription becomes active. | AC-M7-02, M7-FR-14 | |
| TC-M7-03 | Integration | A meal is delivered; the same event arrives twice; a replacement was also sent for that meal day. | Charged once for the meal day. | AC-M7-03, M7-BR-05 | |
| TC-M7-04 | Integration | A meal is handed over at reception; a meal whose cutoff passed. | Both counted as received and charged. | AC-M7-03, AC-017, M7-BR-06 | |
| TC-M7-05 | Integration (M2 mock) | A skip before the cutoff; a pause; a redirect. | The skipped and paused meals are not drawn; the redirect is charged (price change held). | AC-M7-04, AC-002 | |
| TC-M7-06 | Integration (M4, M6 mocks) | MealUnfulfilled; and a not-delivered report from M6 for the same meal day. | The meal draws nothing and the customer keeps its value in her balance, once, with nothing added on top. | AC-M7-05, AC-019 | |
| TC-M7-07 | Integration (M6 mock) | A late meal with a test credit; a meal both wrong and late. | The balance is credited the test amount; no cash; only the larger remedy is applied. | AC-M7-06, AC-021 | |
| TC-M7-08 | Integration (M6 mock) | An approved exception. | Not charged; the cook is paid the test amount as a platform-paid cost; no earning for that meal. | AC-M7-07, AC-018 | |
| TC-M7-09 | Integration (M3, M4 mocks) | A cook changes her price mid-week; a replacement meal is cooked by another cook. | Each meal uses the price in force on its day; the replacement cook earns. | AC-M7-08, M7-EC-08 | |
| TC-M7-10 | Integration | The test payout day with earnings, an exception payment, a deduction, and a held deduction. | Payout = earnings + exception payment − deduction; the held amount is not deducted and is shown as held. | AC-M7-09, AC-008, AC-032 | |
| TC-M7-11 | Integration | The payout day arrives while the payout day value or a deduction is "not set". | The run waits; finance is alerted; no default is used. | AC-M7-09, AC-M7-13 | |
| TC-M7-12 | Integration (M6 mock) | A decision: cook; platform; rider; customer. | Deduction; platform-paid cost; platform-paid cost with the rider's fault recorded by M6; no entry. Each linked to case, decision, remedy. | AC-M7-10, AC-026, AC-033 | |
| TC-M7-13 | Integration (M6 mock) | A held deduction is released by the lead; another is upheld; one with no contest ends. | Released: reversed; upheld: deducted at the next payout; no contest: deducted at the next payout. | AC-M7-10, M7-BR-04 | |
| TC-M7-14 | Integration | A decision changes after the payout was made. | Reversal and a new entry; the amount now owed is taken from the next payout. | M7-EC-07 | |
| TC-M7-15 | Integration | Entries in all categories during a month; one deliberately wrong. | Totals of each category; the difference is listed. | AC-M7-11, AC-031 | |
| TC-M7-16 | Security | Each role opens the money views. | Each sees only its allowed fields; a cook never sees another cook's earnings. | AC-M7-12 | |
| TC-M7-17 | API | An instruction with the same action key twice. | Applied once; the second answer repeats the first. | AC-M7-14, M7-EC-03 | |
| TC-M7-18 | Security | Change a money parameter with one approver and with two; an entry change. | The first is refused; the second takes effect; each change is recorded with old and new value. | AC-M7-15 | |
| TC-M7-19 | Integration | An instruction arrives after its month is closed. | Posted in the open month with a reference to the original month; shown in the next close. | AC-M7-16, M7-EC-09 | |
| TC-M7-20 | Integration | A delivered meal would take the balance below zero. | Charged anyway; the negative balance is flagged to finance; no new meal days past the period until a new advance. | AC-M7-17, M7-EC-01 | |
| TC-M7-21 | Integration (provider mock, M2 mock) | A payment fails before the start; a payment is reversed after the start. | First: stays awaiting advance and the customer is told. Second: a reversing entry, finance alerted, payment problem shown, delivered meals stay charged, no new meal days past the period. | AC-M7-17, M7-EC-02 | |
| TC-M7-22 | Integration | A cook's deductions exceed her week's earnings. | Not defined. Held until OQ-089. | M7-EC-04 | Held |
| TC-M7-23 | Integration | A customer leaves with credit left; a cook leaves with a held deduction. | Not defined. Held until OQ-041, OQ-089. | M7-EC-05, M7-EC-06 | Held |
| TC-M7-24 | Integration | A redirected meal's price. | Not defined. Held until OQ-023. | M7-EC-13 | Held |
| TC-M7-25 | Failure | M2, M3 or M8 cannot answer while an entry is due. | The entry waits; nothing is guessed or applied twice; the message is retried. | M7-NFR-03, design | |
| TC-M7-27 | Integration (M5, M6 mocks) | A cook hands over a meal; the rider fails to deliver it; M6 decides rider-caused; another meal is cook-caused. | The cook earns for the first and the failed delivery is a platform-paid cost; the second records no earning or a deduction per the decision. | AC-M7-18, M7-FR-08 | |
| TC-M7-28 | Integration | A refund of an unused advance requested and approved by the same person; then by a second person; a compensation credit is also in the balance. | The first is refused; the second takes effect with a refund entry; the credit is not refunded. | AC-M7-19, M7-FR-19 | |
| TC-M7-29 | Security | Inspect stored data after an advance is collected. | No card details are stored by the platform; only the provider's reference. | AC-M7-17, M7-DEC-007 | |
| TC-M7-26 | Performance | 2,000 customers and 50 cooks; a weekly payout run and a month close. | Both finish in the time finance accepts. The figure is open (M7-NFR-06). Held. | M7-NFR-01, M7-NFR-06 | Held |

## DEC-035 working assumptions: tests (added 2026-12-21)

| ID | Type | Steps | Expected | Covers | Result |
|---|---|---|---|---|---|
| TC-M7-30 | Unit | Confirm a payment. | Receipt without a tax line. | AC-M7-20 | |
| TC-M7-31 | Integration | A customer leaves with credit and with unused advance. | No cash for credit; advance refund only with a second approver. | AC-M7-21 | |
| TC-M7-32 | Integration | Run payouts below the minimum, failing, and with a deduction above earnings; settle a leaving cook. | Carry forward, retry and alert, carry deduction, debt recorded. | AC-M7-22 | |
| TC-M7-33 | Integration | Post a late entry into a closed month; a finance user edits a posted entry. | Goes to next month; edit refused. | AC-M7-23 | |
| TC-M7-34 | Integration | Compare the view and the export for a month. | Same totals. | AC-M7-24 | |
| TC-M7-35 | Unit | Compute a meal day's amounts; try to type a platform share. | Share is the difference; typing refused. | AC-M7-25 | |
| TC-M7-36 | Integration (M6 mock) | Give a customer credits in two months; ask for one. | Only that month's total and entries. | AC-M7-26 | |
| TC-M7-37 | Unit | Compute a day where the cook's price is above the plan price. | Negative share shown; one daily alert; amounts to cook and customer unchanged. | AC-M7-27 | |

## DEC-044 tests (added 2026-12-22)

| ID | Type | Steps | Expected | Covers | Result |
|---|---|---|---|---|---|
| TC-M7-38 | Unit | Issue a receipt for a meal of a cook with a number. | Number shown; no tax line. | AC-M7-28 | |
| TC-M7-39 | Integration (gateway test mode, M6 mock) | Run a weekly payout with one contested amount; close the case. | Contested amount held; rest paid; held amount settled after the decision. | AC-M7-29 | |
| TC-M7-40 | Integration (M2 mock) | Reverse a payment after the start; confirm a later advance; resend the event. | One PaymentProblem, then AdvanceConfirmed; the repeat has no effect. | AC-M7-30 | |
| TC-M7-41 | Integration (M8 mock) | Trigger the listed cases. | One notice request each, right audience, action key; repeats ignored. | AC-M7-31 | |
