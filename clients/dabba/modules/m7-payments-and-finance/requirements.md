# M7 Payments and Finance: Requirements

Status: Draft · Last updated: 2026-12-21 · Owner of facts: what the module must do and obey

Project items are linked by ID, not copied. Approved items M7 serves: REQ-002 (payment), REQ-013 (payment), REQ-016, REQ-025, REQ-027, BR-001, BR-005, BR-006, BR-008, BR-011, BR-012, BR-013, BR-014, AC-002, AC-008, AC-017 to AC-021, AC-026, AC-031 to AC-033, EC-001, EC-002, DEC-005, DEC-010, DEC-012, DEC-013. Proposed (held): BR-010, REQ-011, REQ-012, BR-007.
Every `M7-` item is **Proposed**: it is my wording of an approved item or a consequence of one; the DEC-031 items are working assumptions the client has not confirmed. Nothing here sets an amount, a price or a date.

## Functional requirements
| ID | Requirement | Source | Status | Acceptance |
|---|---|---|---|---|
| M7-FR-01 | M7 keeps one append-only ledger. Each money movement is an entry with its kind (advance, charge, credit, refund, adjustment, cook earning, deduction, held deduction, exception payment, payout, platform-paid cost), amount, who it concerns, the source event or case, who or what caused it and when. A balance is the sum of entries. An entry is never edited or deleted; a mistake is corrected by a reversing entry. | BR-011, REQ-016 | Proposed | AC-M7-01 |
| M7-FR-02 | A customer pays an advance for the plan period. When M7 confirms it, M7 tells M2 (AdvanceConfirmed) and adds the amount to the customer's balance. The advance is collected through an external payment provider, so the platform never stores card details; the subscription starts only after confirmed payment. A payment that fails before the start leaves it awaiting advance; a payment reversed after the start is a reversing entry, finance is alerted, the subscription shows a payment problem, delivered meals stay charged, and no new meal days are scheduled past the period until it is resolved. | REQ-002, OQ-023, DEC-031 | Proposed (working assumption, DEC-031; provider, methods, fees, currency: OQ-088) | AC-M7-02, AC-M7-17 |
| M7-FR-03 | A customer is charged only for meals received: a delivered meal, a meal handed over at reception (unless M7 decides otherwise), and a meal whose cutoff passed so it counts as received. The charge draws from the balance. A meal day is charged at most once, including when a replacement is sent. | BR-001, BR-012, BR-014, M5-BR-03, DEC-031 | Proposed (working assumption, DEC-031: the customer charge is its own amount from the plan in M1; the plan prices are open: OQ-087) | AC-017, AC-M7-03 |
| M7-FR-04 | When a meal is skipped, paused or redirected before the cutoff, M7 adjusts the balance for that meal so it is not drawn. A redirected meal's price is not defined. | REQ-025, AC-002 | Proposed (redirect pricing: OQ-023) | AC-002, AC-M7-04 |
| M7-FR-05 | For a meal M4 could not fulfil, or M6 says was not delivered, M7 does not charge it and credits the balance for it, once. "Not charged" and "credited" mean one result, once: the meal draws nothing, so the customer keeps its value in her balance; nothing is added on top. The late credit is the only extra credit. | BR-014, AC-019, DEC-031 | Proposed (working assumption, DEC-031; an extra credit on top, if intended, is open: OQ-087) | AC-019, AC-M7-05 |
| M7-FR-06 | For a late meal, M6 tells M7 to credit a fixed amount. The credit goes to the advance balance only and is never paid out as cash. If the meal is also wrong, M6 sends only the larger remedy, and M7 applies it once. | BR-014, AC-021 | Proposed (amount: OQ-040) | AC-021, AC-M7-06 |
| M7-FR-07 | For an approved late-cancellation exception, M7 does not charge the customer and pays the cook a set amount from the platform's own money. | BR-013, AC-018, EC-001, EC-002 | Proposed (amount, who approves, limit: OQ-037) | AC-018, AC-M7-07 |
| M7-FR-08 | The cook earns for each meal she cooked and handed over (pickup recorded by M5), at her price in force on the meal day, whether or not the customer received it. For a replacement, the cook that cooked earns. The cost of a failed delivery is a platform-paid cost when the rider or the platform caused it; a meal she did not cook, or one where she was at fault, earns nothing or is deducted per the decision. The customer charge and the cook earning are two separate amounts; the platform's share is their derived difference. | BR-006, BR-008, AC-016, REQ-016, DEC-031 | Proposed (working assumption, DEC-031; cook pay for a meal the customer did not receive, prices and the platform share are open: OQ-087, OQ-034) | AC-M7-08, AC-M7-18 |
| M7-FR-09 | On the configured payout day M7 calculates each cook's payout for the week: earnings, plus exception payments, minus deductions for cook-caused costs. A deduction under contest is held: it is not deducted and is shown as held until the lead decides or the contest period ends. | BR-005, AC-008, AC-032 | Proposed (payout day, deductions, details: OQ-014, OQ-089) | AC-008, AC-032, AC-M7-09 |
| M7-FR-10 | After M6 decides a cause, M7 records who bears the cost: a cook-caused cost is a deduction from her payout; a platform-caused and a rider-caused cost is a platform-paid cost; a customer-caused issue gives no compensation. Each entry links to the case, the decision and the remedy. When a decision changes, M7 reverses and re-posts, and releases or applies the held deduction. | BR-008, AC-026, AC-033, M6-FR-08 | Proposed | AC-026, AC-033, AC-M7-10 |
| M7-FR-11 | At month end M7 shows the total of each category (advances, refunds, compensation credits, platform-paid costs, cook payouts, deductions including held) and lists every difference that does not reconcile. | BR-011, REQ-016, AC-031 | Proposed (what finance needs: OQ-019, OQ-090) | AC-031, AC-M7-11 |
| M7-FR-12 | A customer sees her own balance and entries. A cook sees her own earnings, deductions, held amounts and payouts, with the reason for each. Operations sees what M1 allows. Finance users see the ledger and the month-end view; who they are and which app they use is not decided. | REQ-026, DEC-019, OQ-031 | Proposed (finance role: OQ-031, OQ-043) | AC-M7-12 |
| M7-FR-13 | M7 reads every amount and date from M1 and hard-codes none. A value that is "not set" gets no default; finance is alerted and the entry waits. | REQ-027, DEC-005 | Proposed (not yet confirmed parameters: OQ-047) | AC-M7-13 |
| M7-FR-14 | Each instruction from another module carries an action key. M7 applies it once even if it arrives twice, and answers the second time with the first result. | BR-014, BR-011 | Proposed | AC-M7-14 |
| M7-FR-15 | Every change to a money entry or a money parameter is recorded: who, what, when, old and new value. A money parameter change needs the second approver of M1 (M1-FR-013). | M1-FR-013, DEC-019 | Proposed | AC-M7-15 |
| M7-FR-16 | An entry that arrives after its month is closed is posted in the open month with a reference to the original month, and shown in the next close. | BR-011 | Proposed (close rules: OQ-090) | AC-M7-16 |
| M7-FR-17 | Platform charges and revenue: what the platform keeps from each meal or plan. | BR-010, OQ-006, OQ-034 | Held (BR-010 is Proposed) | none yet |
| M7-FR-18 | Free trial, referral reward and shared-subscription charging. | REQ-011, REQ-012, REQ-005, BR-007 | Held | none yet |
| M7-FR-19 | Refund of an unused advance to a payment method happens only on a finance request approved by a second person (the approach of M1-FR-013). Compensation credits stay in the balance and are not refunded unless the client decides otherwise. Timing and provider fees are the client's. | BR-011, BR-014, OQ-041, OQ-088, DEC-031 | Proposed (working assumption, DEC-031; refund policy open: OQ-041) | AC-M7-19 |
| M7-FR-20 | Rider pay, a rider deduction, a steel box deposit and a charge for a failed delivery. | OQ-038, OQ-015, OQ-075 | Held | none yet |

## Parameters M7 may read from M1 (no value is set)
| Parameter | Used for | Source | Value |
|---|---|---|---|
| Currency and the smallest unit | all amounts | OQ-047 | Not set |
| Customer plans and prices | M7-FR-02, M7-FR-03 | REQ-027, OQ-028, OQ-034 | Not set |
| Payout day of the week | M7-FR-09 | BR-005, OQ-014 | Not set |
| Deductions for cook payouts | M7-FR-09, M7-FR-10 | BR-005, OQ-014 | Not set |
| Credit for a late meal | M7-FR-06 | BR-014, OQ-040 | Not set |
| Payment to the cook for an approved exception | M7-FR-07 | BR-013, OQ-037 | Not set |
| Contest period (when a held deduction is released) | M7-FR-09 | BR-016, OQ-040 | Not set |
| Platform charges | M7-FR-17 | BR-010, REQ-027 | Not set (held) |
| Month-end close day and who may close | M7-FR-11 | OQ-090 | Not set; not yet a confirmed parameter (OQ-047) |

## Non-functional requirements
| ID | Requirement (measurable where the client gave a number) | Source | Status |
|---|---|---|---|
| M7-NFR-01 | Handles 2,000 subscribers and 15 cooks at launch, and growth to 50 cooks; no design limit below that. | REQ-017, DEC-004 | Proposed |
| M7-NFR-02 | Money is exact: whole amounts in the smallest unit of one currency, never fractions or rounding drift. | BR-011 | Proposed |
| M7-NFR-03 | Money is never lost and never applied twice: every instruction is applied once, and a failed message is retried safely. | BR-011, M7-FR-14 | Proposed |
| M7-NFR-04 | The ledger is complete enough that any balance and any payout can be explained entry by entry. Retention is not decided. | BR-011, OQ-046 | Proposed (value open) |
| M7-NFR-05 | Payment and bank details are sensitive. The platform should not store card details; the way payments are taken is for the architecture stage. Access is by role (M1). | REQ-026, DEC-019 | Proposed (open) |
| M7-NFR-06 | The weekly payout and the month-end close finish in a time finance can work with. The figure is not known. | AC-008, AC-031 | Proposed (value open) |

## Business rules (module level)
| ID | Rule | Source | Status | Approved by |
|---|---|---|---|---|
| M7-BR-01 | Ledger entries are never edited or deleted; a correction is a reversing entry. | BR-011 | Proposed | |
| M7-BR-02 | Credits go to the advance balance only and are never paid out as cash. | BR-014, DEC-012 | Proposed (restates an approved rule) | |
| M7-BR-03 | M7 applies the remedy and the cost bearer M6 sends; it never decides a cause or a remedy. M6 sends no amount; M7 reads the values from M1, computes the amount and applies it once. | BR-016, M6-DEC-005, M7-DEC-002, DEC-031 | Proposed (working assumption, DEC-031) | |
| M7-BR-04 | A held deduction is not deducted from a payout until the lead decides or the contest period ends without a contest. | BR-016, AC-032 | Proposed (restates an approved rule) | |
| M7-BR-05 | One meal day is charged at most once and one remedy is applied once per meal day. | BR-014 | Proposed (restates an approved rule) | |
| M7-BR-06 | A reception handover counts as received unless M7 decides otherwise. M7 proposes that it counts as received. | M5-BR-03, OQ-075 | Proposed (open) | |

## Edge cases (module level)
| ID | Situation | Proposed handling | Source | Status |
|---|---|---|---|---|
| M7-EC-01 | The balance is not enough for the next meal, or is negative. | A delivered meal is charged anyway (BR-001); the balance is shown as negative and finance is alerted; renewal is only by a new advance (DEC-021). Stopping deliveries at zero is the alternative and is not recommended. | BR-001, OQ-088, DEC-031 | Proposed (working assumption) |
| M7-EC-02 | A payment fails or is reversed after the subscription started. | A reversing entry; finance alerted; the subscription shows a payment problem; delivered meals stay charged; no new meal days past the period until resolved. | REQ-002, OQ-088, DEC-031 | Proposed (working assumption) |
| M7-EC-03 | The same instruction arrives twice. | Applied once; the second answer repeats the first (M7-FR-14). | M7-NFR-03 | Proposed |
| M7-EC-04 | A cook's deductions for a week exceed her earnings. | Not defined: carry forward, cap, or debt. | BR-005, OQ-089 | Open |
| M7-EC-05 | A cook leaves while a deduction is held or money is owed to her or by her. | Not defined. | BR-016, OQ-046, OQ-089 | Open |
| M7-EC-06 | A customer leaves with credit or advance left. | Not defined: forfeited, kept or refunded. | OQ-041 | Open |
| M7-EC-07 | A decision changes after the payout was made. | M7 reverses and re-posts; any amount now owed is taken from the next payout. | AC-033, M7-FR-10 | Proposed (open) |
| M7-EC-08 | A cook changes her price mid-week. | Each meal uses the price in force on its meal day (M3 keeps dated prices). | BR-006, M3 design | Proposed |
| M7-EC-09 | An instruction arrives after the month closed. | Posted in the open month with a reference to the original (M7-FR-16). | BR-011 | Proposed |
| M7-EC-10 | A meal is delivered and later reported not delivered. | M6 decides; M7 applies the remedy once per meal day. | BR-014 | Proposed |
| M7-EC-11 | A parameter is "not set" when an entry is due. | No default; finance is alerted; the entry waits. | REQ-027 | Proposed |
| M7-EC-12 | A replacement is sent for a wrong meal. | Charged once for that meal day; the cook that cooked the replacement earns; the cost follows the cause. | BR-014, AC-020, DEC-029 | Proposed |
| M7-EC-13 | A customer redirects a meal to another address. | Not defined whether the price changes. | REQ-025, OQ-023 | Open |

## Handed over to other modules (not specified here)
- **M1:** a finance role (OQ-043), the money-parameter approver, the currency, and role-based fields.
- **M2:** AdvanceConfirmed, MealDayChanged, the exception skip, the plan period.
- **M3:** the cook's dated price.
- **M4 and M5:** the meals received and the cook that cooked.
- **M6:** the remedy and cost-bearer instructions and the case link.
- **M8:** notices to customers and cooks, and alerts to finance.

## DEC-035 working assumptions (added 2026-12-21)

Working assumptions from DEC-035, DEC-036 and DEC-037, not approved business rules. Values stay `[parameter]`.

| ID | Requirement | Source | Status | Acceptance |
|---|---|---|---|---|
| M7-FR-21 | M7 issues a plain receipt for each payment. No tax is calculated. | OQ-091 | Working assumption (DEC-035). Whether tax applies is a project-owner decision. | AC-M7-20 |
| M7-FR-22 | Unused credit stays in the advance balance while the subscription is active. On leaving, no cash is paid out for compensation credit (BR-014). Refund of an unused paid advance follows DEC-031 (a finance request approved by a second person). What happens to unused credit on leaving is open. | BR-014, DEC-031, OQ-041 | Working assumption (DEC-035). The treatment on leaving is a project-owner decision. | AC-M7-21 |
| M7-FR-23 | Cooks are paid weekly by bank transfer. A payout under the minimum `[parameter]` carries forward. A failed payout is retried and finance is alerted. A deduction above a week's earnings carries to the next week. A cook who leaves is settled, and an unpaid claim is recorded as a debt for finance. | BR-005, OQ-089 | Working assumption (DEC-035) | AC-M7-22 |
| M7-FR-24 | A finance role in the operations app can read and export finance data. The month is closed by the lead or an administrator. A late entry goes into the next month with a note. A closed month is never changed. | BR-011, REQ-016, OQ-031, OQ-090 | Working assumption (DEC-035) | AC-M7-23 |
| M7-FR-25 | A monthly reconciliation view and a spreadsheet export. Links to accounting software are deferred. | BR-011, OQ-092 | Working assumption (DEC-035); accounting links Held | AC-M7-24 |
| M7-FR-26 | The customer price for a meal day comes from the customer plan price in M1. The cook earns her own price in force that day. The platform's share is the derived difference. No separate platform charge or commission is assumed. A cook's price change applies from the next plan period (M3-FR-22). | BR-006, BR-010, DEC-031, DEC-036, OQ-034, OQ-061 | Working assumption (DEC-036). The revenue model is a project-owner decision. | AC-M7-25 |

### Added by the DEC-035 fixes (2026-12-21)

| ID | Requirement | Source | Status | Acceptance |
|---|---|---|---|---|
| M7-FR-27 | M7 offers M6 a read of a customer's compensation credits per month (total and entries). M6 uses it to flag a customer above `[parameter]` (M6-FR-21). | M6-F-017, M6-FR-21 | Working assumption (DEC-035, fix of 2026-12-21) | AC-M7-26 |
| M7-FR-28 | When a cook's price for a day is above the plan price, M7 records the negative platform share, shows it on the finance view, and alerts finance and operations once a day. The cook is still paid her price (BR-006) and the customer is still charged the plan price (DEC-031). The platform bears the difference. Whether this is acceptable is part of the revenue model decision (OQ-034). | M7-F-018, BR-006, DEC-031, DEC-036 | Working assumption (DEC-035, fix of 2026-12-21) | AC-M7-27 |

## DEC-044 working assumptions (added 2026-12-22)

| ID | Requirement | Source | Status | Acceptance |
|---|---|---|---|---|
| M7-FR-29 | A customer receipt shows the cook's food-safety number read from M3. It shows no GST line until a tax adviser answers (OQ-091, P-4). | P-1, P-4, OQ-105, M7-FR-21 | Working assumption (DEC-044) | AC-M7-28 |
| M7-FR-30 | Cooks are paid weekly through the payment gateway's split-settlement product, or from a payout file in the first weeks. An amount that is the subject of a contested case is held or its settlement deferred until the case is final (M6). The structure is confirmed in writing with the gateway before M7 Gate B (OQ-104). | P-2, BR-005, BR-016, M7-FR-23, OQ-104 | Working assumption (DEC-044). Check with an adviser and the gateway still wanted. | AC-M7-29 |
| M7-FR-31 | When a payment fails or is reversed after a subscription started (M7-EC-02), M7 sends the event PaymentProblem (subscription) to M2; when a later advance is confirmed it sends AdvanceConfirmed. Delivery follows M1-FR-021. | M7-EC-02, M7-FR-02, DEC-031, M2-FR-27 | Working assumption; closes a gap found at the Gate B review (2026-12-22) | AC-M7-30 |
| M7-FR-32 | M7 asks M8 (RequestNotice, with an action key) for the notices that M8's catalogue lists for M7: advance confirmed or a payment problem (customer; finance for a problem, urgent); payout calculated or paid, a deduction or a held amount, a refund (cook, customer); and to finance a negative balance, a payout waiting on a missing value and a reconciliation difference. Wording and channel are M8's (OQ-095). | M8 notice catalogue, M7-FR-02, M7-FR-09, M7-FR-11, M7-FR-13, M7-FR-19, DEC-033 | Working assumption; closes a gap found at the Gate B review (2026-12-22) | AC-M7-31 |
