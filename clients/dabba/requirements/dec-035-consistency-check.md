# DEC-035 consistency check (2026-12-21)

Scope: the working assumptions added to M1 to M8 by DEC-035, DEC-036 and DEC-037. Result: no duplicate IDs; every new requirement has an acceptance criterion, a test and a task (checked by search); no invented numbers in the added sections (searched for numbers with units; none). **Gates are unchanged.** The added items have not had their own review, so no module is marked passed. Severity uses the project scale; none is Critical.

## Conflicts found and fixed in the documents
| # | Conflict | Fix |
|---|---|---|
| C-1 | M1-FR-002 said a finance role is added only if confirmed; M1-FR-017 adds it (OQ-043, DEC-035). | M1-FR-002 now points to M1-FR-017. |
| C-2 | M3-FR-07, AC-M3-08, TC-M3-11 and the design view `GetCookPublicView` showed ratings to customers; M3-FR-23 holds ratings back (OQ-013 open). | All four narrowed to M3-FR-23. |
| C-3 | M1 already listed the room-hold time (OQ-067); the new parameter table repeated it. | The duplicate row was removed. |
| C-4 | M4-FR-17 (Held manual allocation) and M4-FR-25 overlap. | M4-FR-17 marked Superseded by M4-FR-25. |
| C-5 | M6-FR-17 and M6-FR-19 (Held) overlap with M6-FR-21 and M6-FR-22. | Both Held rows now point to the new items and say what stays held. |
| C-6 | M8-FR-14 and M8-FR-15 overlap with M8-FR-19 and M8-FR-20. | Both now point to the new items. |

## Open details found (for the project owner or the next design pass)
| ID | Sev. | Finding | Where |
|---|---|---|---|
| X-1 | Medium | "Next plan period" for a price change (M3-FR-22) is ambiguous because each customer's period starts on her own date. DEC-031 pays the cook the price in force that day, so the start date of a price needs a rule for customers with different period starts. | M3, M7 |
| X-2 | Medium | A same-day redelivery attempt after a failed delivery (M5-FR-20) may fall after the lunch deadline. The latest attempt time is not set. | M5 |
| X-3 | Medium | M2-FR-25 (report screen) and M6-FR-03 (customer report) describe the same step. Which module owns the form and which the case should be fixed in design. | M2, M6 |
| X-4 | Low | M2-FR-24 uses the time of the customer's message as the cutoff time. How that time is proved (a message log, a call note) is not set. | M2, M6 |
| X-5 | Medium | M4-FR-22 needs the payment result from M7 to release a held room; this contract is not in M7 yet. | M4, M7 |
| X-6 | Medium | Whether paused days extend the plan (OQ-035) changes what M7 does with the balance; M2-FR-19 and M7 cannot be finished until it is set. | M2, M7 |
| X-7 | Medium | The charge for a customer-caused failed delivery (OQ-075) conflicts with BR-001. M5 only records; M7 and M6 have no rule. | M5, M6, M7 |
| X-8 | Low | M6-FR-21 flags credits above a monthly total; a hard cap would change BR-014. Only the flag is assumed. | M6 |
| X-9 | Low | The time zone and the currency are `[parameter]`; amounts in rupees are implied by the discovery call but not confirmed as a rule. | M1, M7 |

## Dependencies recorded
See `DEPENDENCIES.md`, section "DEC-035 additions". New contract needs: M7 to M4 payment result (X-5), M5 to M6 late and early-warning events, M4 to M8 replacement notice (reused).

## Project-owner decisions still needed
Revenue model (OQ-034), rider engagement and pay (OQ-038), unused credit on leaving (OQ-041), charge for a customer-caused failed delivery (OQ-075), whether paused days extend a plan (OQ-035, OQ-051), credit flag or cap (OQ-040), ratings visibility (OQ-063, OQ-013), free trial and referral details (OQ-055), consequences of repeated allergy incidents (OQ-085), price difference on a replacement (OQ-068), tax (OQ-091), retention and law (OQ-046), scope of the Proposed features (OQ-033), and every `[parameter]` value.

## Review of the added items (2026-12-21)
Result: **not passed.** Each module's `review.md` now holds the findings. The gap common to all eight is that no module's `design.md` covers the added requirements (M1-F-018, M2-F-018, M3-F-014, M4-F-015, M5-F-016, M6-F-014, M7-F-014, M8-F-014; all High). Besides X-1 to X-9, the review added: a privacy finding on retention (M1-F-019), the reception photo (M5-F-018), a UX finding on marking meals one by one (M3-F-016), a tension between M3-FR-22 and BR-006 (M3-F-015), an untestable acceptance criterion (M6-F-015), and a test gap for replacements after the cutoff (M4-F-017). No Critical finding. The edge-case register was not extended for the added items (a gap to close in design). Gate A stands where it was approved; Gate B stays held for M1 to M8.

## Design update (2026-12-21)
Each module's `design.md` now has a section "DEC-035 design additions" covering every new requirement (logical design, security and privacy, open point). The eight High design findings are marked "Design added; re-review pending". They are **not** closed: the new designs have not been reviewed. Their open points repeat the owner decisions and X-1 to X-9. No gate changed.

## Re-review of the designs (2026-12-21)
Every new requirement has a design row. The eight High design findings are closed. New findings, none Critical or High: M1-F-021 (Low, CheckSeparation is a change after Gate A), M2-F-022 (Medium, the first meal day must be a day with an open cutoff), M4-F-018 (Low, two design cases not tested), M6-F-017 (Medium, no read of monthly credit totals in M7), M7-F-017 (Medium, an unsupported payout claim, corrected in the design), M7-F-018 (Medium, a cook's price above the plan price gives a negative platform share), M7-F-019 (Low, delivery rule for the payment events). Cross-module: **X-10 (Low)** the new events (PaymentConfirmed, PaymentFailed, PaymentReversed, DeliveryLate, EarlyWarning, DeliveryFailed, CapacityShortfall, CapacityReduced, DietChangeNeedsReview, ParameterNotSet) need the same delivery rule as M4-FR-14 and M8-FR-11. The re-review is not a gate. No gate changed; Gate B stays held for M1 to M8.

## Fixes of 2026-12-21 (focused, not a new review cycle)
| Finding | Fix | Label |
|---|---|---|
| M1-F-021 | CheckSeparation written into the M1 design and DEPENDENCIES.md as a change after Gate A. | Working assumption |
| M2-F-022 | New M2-FR-26: the first meal day is the first working day with an open cutoff; AC-M2-24, TC-M2-32. | Working assumption |
| M4-F-018 | M4-FR-22, AC-M4-20 and TC-M4-29 now cover release on a failed payment and counting while held. | Working assumption |
| M6-F-017 | New M7-FR-27 (GetCreditTotals for M6); AC-M7-26, TC-M7-36; noted in the M6 design. | Working assumption |
| M7-F-017 | Payout rail: an external provider or bank channel chosen at T-M7-000; the platform keeps a reference to the payout account only. No claim rests on DEC-031. | Working assumption |
| M7-F-018 | New M7-FR-28: a negative platform share is recorded, shown, alerted once a day; cook and customer amounts unchanged; the platform bears it. The revenue model stays OQ-034. | Working assumption |
| M7-F-019, X-10 | One platform rule M1-FR-021 (at least once, unique key, receiver de-duplicates); each module's design points to it; AC-M1-24, TC-M1-31. | Working assumption |
Statuses: the seven findings are Closed in the module review files. X-10 is closed. No gate changed. Remaining genuine blockers are listed in PROGRESS.md (step 9).

## Gate B consolidated pass M2 to M8 (2026-12-22, local scope, DEC-047)
| ID | Finding | Severity | Fix | Status |
|---|---|---|---|---|
| X-11 | M4's design relies on M2 calling SuggestCooks and ReserveCookRoom; M2 never did, so BR-003's hold at subscribe had no owner. | Medium | M2-FR-28 with AC, test, task, design row. | Resolved |
| X-12 | M8's catalogue lists M2 request-outcome notices; M2 had no requirement to ask for them. | Medium | M2-FR-29 and its AC, test, task. | Resolved |
| X-13 | Same for M7's notices. | Medium | M7-FR-32 and its AC, test, task. | Resolved |
| X-14 | M2 receives PaymentProblem; M7 did not name or send it. | Medium | M7-FR-31 and its AC, test, task. | Resolved |
| X-15 | M1's design did not name the use of M8's SendVerificationCode. | Low | Design note. | Resolved |
| X-16 | M3's design sent MenuPublished to M2, which reads the menu on demand. | Low | Design and DEPENDENCIES corrected. | Resolved |
| X-17 | DEPENDENCIES said "M7 not yet specified". | Low | Text corrected. | Resolved |
Checks that passed: coverage of every active requirement, no open finding beyond DEC-038, no duplicate IDs, task dependencies point only from later modules to M1 or to named contracts (no cycle), no numeric value invented.
