# Dabba: Database Design (logical)

Status: **Approved as the logical design (DEC-039, 2026-12-21)** · Last updated: 2026-12-21 · Owner of facts: data ownership, keys and constraints, status values, money and time rules, audit, retention.
Logical only: no table names, types or product are fixed. Entities come from each module's `design.md`; a rule here must trace to a requirement. Checked against `standards/checklists/database.md` in `review.md`.

## 1. Principles
1. **One schema per module.** Foreign keys only inside a module; other modules are referenced by identifier and read through contracts.
2. **Business rules in the database where it can enforce them** (uniqueness, foreign keys, checks), as well as in code.
3. **Money:** whole numbers of the smallest currency unit plus a currency code (a parameter, X-9). No floating point.
4. **Time:** instants in UTC. The business time zone is a parameter. A "business day" and a cutoff come from one function (DEC-021, M2-FR-26).
5. **History:** money, roles, parameters, decisions and allocation are append-only. A correction is a new row that points to the old one (M6-FR-12, M4-FR-12, M7).
6. **Events:** each module has an outbox (event key, type, payload reference, state) and a table of event keys it has handled (M1-FR-021).

## 2. Cross-cutting conventions
| Topic | Rule |
|---|---|
| Identifiers | Opaque unique identifiers, never reused. Event keys are unique per event. |
| Status fields | Fixed set of values per entity; allowed transitions listed in section 4; a transition writes a history row. |
| Soft delete | Not used for money, decisions or allocation (never deleted). Accounts are closed and anonymised (M1-FR-019). |
| Personal data | Classified (section 6); minimal fields; encrypted at rest. |
| Configurable values | Read from M1 with an "as of" date (M1-FR-018); no module stores its own copy of a parameter. |
| Photos | Stored as references to private file storage, never in the database. |

## 3. Entities by owner (from module designs)
| Module | Entities | Key relations and constraints (proposed) |
|---|---|---|
| M1 | Account; Role; Role assignment; Permission rule; Parameter; Parameter value (dated); Change record; Consent record and Incident record (DEC-044); Handled event key | Role assignment: many per account; unique (account, role, from-date). Parameter value: unique (parameter, effective-from). A person cannot approve her own change (check by account, M1-FR-017). |
| M2 | Customer profile; Subscription; Meal day; Request (skip, pause, redirect); Member; Trial and referral (held) | Subscription belongs to a payer account and one cook. Meal day unique (subscription, date). Trial unique per verified phone and email identity (BR-007). Request carries entered-by and the customer's message time (M2-FR-24). |
| M3 | Cook profile; Weekly menu and entries; Capacity (by weekday, dated); Price (with start date); Availability period; Declared diets; Ready mark; Change record; Rating (held) | Capacity unique (cook, weekday, effective-from). Price unique (cook, start date). Ready mark: one per meal, time cannot be edited (M3-FR-25). |
| M4 | Allocation; Cook-day load; Room hold; Day list (sealed); Decision record | Cook-day load check: allocated plus held must not exceed capacity for (cook, date) (BR-003): enforced by one guarded update inside a transaction, plus a check constraint. Allocation unique per meal day. |
| M5 | Delivery task; Rider; Rider action (with event key and phone time); Box event; Delivery record; Change record | Task unique per meal day. Rider action unique by event key (replays ignored). Box counts derived from box events. |
| M6 | Alert; Case; Reply; Decision; Contest; Exception; Credit review flag; Change record | Decision rows are never edited; a changed decision is a new row. Reviewer of a contest is not the deciding user (M6-BR-04, checked by account). |
| M7 | Ledger entry; Customer balance (derived); Meal amounts; Payment status; Cook week; Held deduction; Payout run; Debt; Month close; Receipt; Instruction | Ledger entries are append-only; balances are derived or checked against entries. Meal amounts unique per meal day: customer charge, cook earning and derived platform share (DEC-031, M7-FR-26, M7-FR-28). Closed month is immutable (M7-FR-24). |
| M8 | Notice request (with key); Delivery; Attempt; Template (with approval); Channel setting; Preference; Delivery log; Verification code | Notice unique per (event, recipient) (M8-FR-11). Verification code stored hashed, short-lived, single use (M8-BR-05). Log is append-only. |

## 4. Status values and transitions (proposed; each aligned with its module spec before Gate B)
| Entity | Values | Transitions |
|---|---|---|
| Subscription (M2) | awaiting advance, active, paused, payment problem, ended | awaiting advance to active on PaymentConfirmed; active to paused and back; active to payment problem on PaymentReversed, back when resolved; active to ended at period end without renewal |
| Meal day (M2, M4) | scheduled, skipped, paused, redirected, allocated, delivered, not delivered | scheduled to skipped, paused or redirected only before its cutoff; scheduled to allocated at allocation; allocated to delivered or not delivered |
| Delivery task (M5) | unassigned, assigned, picked up, delivered, handed over at reception, failed, returned | unassigned to assigned by operations; assigned to picked up; picked up to delivered, handed over or failed; failed to returned |
| Alert (M6) | open, acknowledged, resolved | open to acknowledged; acknowledged to resolved with a note; unacknowledged past the time escalates (a field, not a state) |
| Case (M6) | open, decided, contested, final | open to decided; decided to contested within the contest period; contested to final by a different user |
| Payout run (M7) | planned, sent, failed, settled | planned to sent; sent to settled or failed; failed retried |
| Notice delivery (M8) | queued, sent, delivered, failed, expired | as M8-FR-04 |
| Account (M1) | invited, active, deactivated, closed, anonymised | closed to anonymised after the retention period (M1-FR-019) |

## 5. Money and time handling
- **Meal amounts per meal day** hold three whole numbers in minor units: customer charge (plan price from M1), cook earning (her price in force that day from M3) and platform share (derived: charge minus earning, may be negative, M7-FR-28). The platform share is a derived value and cannot be typed in (DEC-031).
- **Ledger:** every money movement is one or more entries with amount, direction, kind (advance, charge, credit, refund, payout, deduction), reference to the cause, and the event key. Month-end reconciliation sums entries (BR-011). "Not charged" and "credited" are the same result once (DEC-031).
- **Time:** the cutoff of a day is a function of the business time zone and the cutoff parameter, evaluated "as of" the date of the request (M1-FR-018). A message time entered by operations is stored with its message reference (M2-F-019).
- **Rider times:** the rider action stores phone time, the clock offset known at the time, and the server receive time (DEC-027); the time that counts is the adjusted phone time; large gaps are flagged.

## 6. Personal data and privacy
| Class | Examples | Rule |
|---|---|---|
| Identity and contact | name, phone, email, language | Only M1 holds them; M8 reads through GetContactDetails (DEC-033); encrypted at rest |
| Location | customer addresses, cook kitchen address | Shown by role (DEC-019); rider sees only the delivery address of her tasks |
| Safety | allergies, diet, declared diets | Versioned; changes raise urgent notices (DEC-033) |
| Financial | ledger, payout account reference | Card data is never stored (DEC-031); payout account held as a reference; shown in part only |
| Media | report, reply and reception photos | Private storage, short-lived links, retention parameter (M5-F-018) |
| Operational records | cases, decisions, logs | Append-only; contain no more personal data than needed; views of personal data are recorded (M1-FR-014) |
Closure: after the retention period (parameter, OQ-046) personal fields are anonymised and financial and case records stay under an anonymous key.

## 7. Indexes, volume and growth
Launch volume (REQ-017): about 2,000 subscriptions, about 2,000 meal days a day, 15 cooks, a few thousand rows of events a day. This is small for one relational database. Indexes are added for the real queries only: meal days by date and cook, tasks by rider and date, alerts by state, ledger by customer and month, outbox by state and age. Growth to 50 cooks needs no design change.

## 8. Migrations, backup and retention
- Versioned, reviewed migrations applied by the pipeline, forward and with a rollback plan; no manual changes in production. Existing data: none (OQ-029 assumes no existing system).
- Daily backups, a restore test on a schedule, and point-in-time recovery if the hosting supports it. Recovery targets are parameters (`[parameter]`).
- Retention: financial and case records `[parameter]` then anonymise (M1-FR-019); delivery log `[parameter]` (M8-FR-19); photos `[parameter]`; backups follow the same limit.

## 9. Risks specific to the data model
| ID | Risk | Mitigation |
|---|---|---|
| DB-1 | Two requests take the last place of a cook at the same moment | Guarded update in one transaction plus a check constraint; spike S-5 |
| DB-2 | A balance drifts from its entries | Balance derived from entries; a daily check; finance alert |
| DB-3 | A parameter change alters history | Dated values and "as of" reads (M1-FR-018) |
| DB-4 | Anonymisation breaks reconciliation | Records keep an anonymous key; amounts stay |
| DB-5 | Negative platform share not seen | Shown on the finance view and alerted daily (M7-FR-28) |
