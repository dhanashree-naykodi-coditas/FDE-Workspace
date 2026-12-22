# M7 Payments and Finance: Technical Design

Status: Draft · Last updated: 2026-12-21 · Owner of facts: how it is built

**Logical design only.** No technology, platform, repository, database or payment provider is decided (T-M7-000). Everything is `Proposed`. Operations of M8 and the payment provider are placeholders.

## Overview
```
 M2 events (MealDayChanged) ----+
 M4 events (MealUnfulfilled) ---+--> [Instruction intake: action key] --> [Ledger] --> balances
 M5 events (delivered) ---------+                                            |
 M6 instructions (remedy, bearer, exception, hold) --+                       +--> weekly payout run
 M1: access, parameters ------------------------------+                      +--> month-end close
 M3: cook price on the meal day --------------------------------------------+--> views (customer, cook, finance)
 payment provider (not decided) <--> [Payment intake] --> AdvanceConfirmed --> M2
```

## Logical entities
| Entity | Fields | Rules |
|---|---|---|
| Ledger entry | id; kind; amount (whole number in the smallest currency unit); account (customer, cook or platform); related meal day; related case and decision (M6); source event and action key; month; created at; created by (module or user); reverses (entry id, if a reversal) | Append-only (M7-BR-01). A balance is the sum of entries. |
| Customer balance | derived | Sum of the customer's entries. May be negative; a negative balance is flagged to finance (DEC-031). |
| Meal amounts | meal day; customer charge; cook earning; platform share (derived) | Two separate amounts per meal; the share is the difference and is never typed in (DEC-031). |
| Payment status | subscription; advance confirmed or not; payment problem flag | Shown to M2; set by the payment intake (DEC-031). |
| Cook week | cook; week; earnings; exception payments; deductions; held deductions; payout amount; state | Derived from entries; state: open, calculated, paid. |
| Held deduction | cook; case; amount; state (held, applied, released); contest ends at | Follows the state table in `spec.md`. |
| Payout run | week; run at; run by; cooks included; totals | One per payout day; a re-run does not pay twice. |
| Month close | month; closed by; closed at; totals by category; differences | Late entries go to the next open month. |
| Instruction | action key; from module; type; payload; result | Same key returns the first result (M7-FR-14). |
| Change record | entity; who; when; field; old; new | Append-only. |

## Contracts M7 offers (all Proposed, names not set)
| Operation | Input | Output | Caller | Notes |
|---|---|---|---|---|
| ConfirmAdvance | subscription; amount; payment reference | balance; AdvanceConfirmed to M2 | payment intake | Idempotent. |
| ApplyNotCharged / ApplyCredit | meal day; case; action key (no amount) | entry | M6, M4 | M7 reads the value from M1 and computes the amount; credits to the balance only (DEC-031). |
| RequestRefund / ApproveRefund | customer; reason; approver | refund entry; request to the provider | finance user | A second person approves (DEC-031). |
| ApplyException | subscription; day; approval reference | not charged; cook payment entry | M6 | Idempotent. |
| RecordCostBearer | case; decision; bearer (cook, platform, nobody); amount source | deduction or platform-paid cost entry | M6 | Reverses and re-posts on change. |
| HoldDeduction / ReleaseDeduction | case | state | M6 | See the state table. |
| GetBalance, GetEntries | customer | balance, entries | customer app | Role-checked by M1. |
| GetCookEarnings | cook; week | earnings, deductions, held, payout, reasons | cook app | Role-checked. |
| RunWeeklyPayout | week | run summary | finance user | Waits on "not set" values. |
| CloseMonth / GetMonthView | month | totals by category, differences | finance user | Role open (OQ-031). |

## Contracts M7 uses (all Proposed, owned by other modules)
| Operation | Owner | Purpose |
|---|---|---|
| CheckAccess, GetParameter | M1 | Role checks; amounts, payout day, deductions, currency. |
| Event MealDayChanged | M2 | Skip, pause, redirect, skipped by exception. |
| AdvanceConfirmed (M7 calls M2) | M2 | Activates a subscription. |
| GetCookDayView | M3 | The cook's price in force on the meal day. |
| Events MealUnfulfilled, MealReassigned | M4 | Not charged; the cook that cooked. |
| Events MealDelivered, MealNotDelivered; GetDeliveryRecord | M5 | Meals received. |
| Notices to customer, cook, finance | M8 | Not specified yet. |
| Payment collection and payout transfer | payment provider | Not decided (OQ-088). |

## Key flows
- **Advance:** payment intake → ConfirmAdvance → entry → AdvanceConfirmed to M2 → notice.
- **Meal received:** MealDelivered → price (M1) and cook price (M3) → charge entry and cook earning entry, once per meal day.
- **Remedy:** M6 instruction (action key) → entry → result returned; a repeat returns the same result.
- **Payout:** payout day → read values (M1) → per cook: earnings, exception payments, deductions, held → payout entries; a "not set" value stops the run.
- **Decision change:** M6 sends the new bearer → reversal and new entry; any amount now owed after a payout is taken from the next payout.
- **Failure:** if M1 or M3 cannot answer, the entry waits and is not guessed; a lost message is retried; nothing is applied twice.

## Cross-cutting
- **Access:** every operation checks M1; the role table is in `spec.md`.
- **Money:** whole amounts in the smallest unit of one currency set in M1 (OQ-047); no fractions.
- **Time:** moments in a universal standard, read in the business time zone of M1; the week and the month are read in that zone.
- **Idempotency:** the action key makes any repeat harmless.
- **Privacy and security:** payment and bank details are sensitive; the platform should not hold card details (proposal); retention is open (OQ-046).
- **No technology** is named.

## Open design points
- How the payout reaches the cook (OQ-089) and which payment provider and methods are used (OQ-088); the platform never stores card details (DEC-031).
- M6 sends no amount; M7 computes it from M1 values (`M7-DEC-002`, working assumption, DEC-031).
- A payment-problem notice to M2 may need a small addition in M2 (a change after Gate A).
- Whether finance uses the operations app or a fifth app (OQ-031).

## DEC-035 design additions (2026-12-21)

Logical design only; no technology, repository or name is decided. All items are Proposed working assumptions (DEC-035, DEC-036, DEC-037), not approved rules. Values stay `[parameter]` and are read from M1. Requirements, acceptance criteria and tests are in the sections of the same name in the other module files.

| Requirement | Logical design (entities, operations, events, rules) | Security and privacy | Open point |
|---|---|---|---|
| M7-FR-21 | Receipt holds payment reference, amount and date, and no tax line. | Own receipts only. | Tax (OQ-091). |
| M7-FR-22 | A credit has a kind (compensation or advance). No payout operation exists for compensation credit. A refund of an unused paid advance uses the existing second-approver flow (DEC-031). | Refund approvals are recorded. | Unused credit on leaving (OQ-041). |
| M7-FR-23 | Payout runs weekly. A sum below the minimum `[parameter]` carries forward. A failure retries and alerts finance. DeductionCarry holds the rest of a deduction above the week's earnings. CookSettlement closes a leaving cook and records any Debt. | Bank details are not shown to operations. The payout rail and provider are not decided (M7-F-017). | Minimum value. |
| M7-FR-24 | A finance role reads and exports. MonthClose holds month, closed_by and closed_at; a late entry posts to the open month with a note; a closed month is immutable. | Posted entries cannot be edited. | Who closes (OQ-090). |
| M7-FR-25 | ReconciliationView and an export are read from the same entries. | Finance role only. | Accounting links Held. |
| M7-FR-26 | PriceByDay computes the customer charge from the plan price (M1), the cook earning from M3's price that day, and the platform share as their difference, read-only. M7 adds events PaymentConfirmed, PaymentFailed and PaymentReversed to M2 and M4. | The platform share cannot be typed in. | Revenue model (OQ-034, DEC-036). |
| M7-FR-27 | Contract **GetCreditTotals** (name not set): input customer and month; result total and entries of compensation credits; caller M6; read-only. | Operations and the customer's own data only. | None. |
| M7-FR-28 | PriceByDay keeps a negative platform share as a value and raises one daily alert to finance and operations. | Finance and operations roles. | Revenue model (OQ-034). |

Payout rail (fix of M7-F-017, 2026-12-21), working assumption: cook payouts go through an external payment provider or bank channel chosen at the architecture stage (T-M7-000). The platform keeps only a reference to the cook's payout account and never shows it in full to operations. This replaces the earlier wording and rests on no part of DEC-031.

Events in the DEC-035 additions follow the platform rule M1-FR-021 (at least once, unique event key, de-duplicated by the receiver). No module restates it.

## DEC-044 design additions (2026-12-22)

| Requirement | Logical design | Security and privacy | Open point |
|---|---|---|---|
| M7-FR-29 | Receipt reads the cook's registration number from M3's public view. No tax fields. | None beyond M7 roles. | GST handling (OQ-091). |
| M7-FR-30 | Cook week carries an amount held per contested case; the payout run excludes it or defers its settlement at the gateway until M6 reports the case final. The gateway's split product or a payout file is the delivery path (TD-06). | Payout account only as a reference. | The money structure in writing from the gateway (OQ-104, AR-F-011). |

Events follow M1-FR-021.

| Requirement | Logical design | Security and privacy | Open point |
|---|---|---|---|
| M7-FR-31 | Payment status change writes PaymentProblem or AdvanceConfirmed to the outbox for M2 (M1-FR-021). | Event carries the subscription id and a reason class, no card or bank detail. | None. |
| M7-FR-32 | The listed events call M8 RequestNotice with an action key (the entry id). | Notices hold the least data that works; no bank detail. | Wording and channel (OQ-095). |
