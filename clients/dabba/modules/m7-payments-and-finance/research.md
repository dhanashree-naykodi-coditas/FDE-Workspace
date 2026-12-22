# M7 Payments and Finance: Research and Recommended Defaults

Status: **All three recommendations were confirmed by the user in chat on 2026-12-21 (DEC-031) as working assumptions.** The client has not confirmed them yet; the "still open" items remain open. The text below is the original recommendation, kept as written. Each section separates:
- **Approved basis:** what approved items already say.
- **Recommendation:** my suggested default.
- **Still open:** what only the client can answer.
No price, amount, fee or date is invented; those stay the client's to set. This is a system-design recommendation, not financial or tax advice.

Covers the two High findings of `review.md` (M7-F-001, M7-F-002) and one item that needs your confirmation (M7-DEC-002, which closes `M6-F-009`).

---

## 1. OQ-087 (M7-F-001): the money model

**Approved basis**
- BR-006 / AC-016: cooks set their own meal prices, and the platform saves the price she enters.
- REQ-027 / DEC-005: customer plans and platform charges are configurable; the values are undecided (OQ-028, OQ-034).
- BR-001: a customer pays only for meals received. AC-002: the balance is adjusted for a skipped meal.
- BR-010 (Proposed, held): no commission is assumed.
- BR-014 / AC-019: for a not-delivered meal, "the meal is not charged and the advance balance is credited for it".
- BR-008: the cost of an issue is borne by the party that caused it.

**Recommendation**
- **Do not decide the price relationship now; build it so it can be decided later.** For every meal, M7 keeps two separate amounts: what the customer is charged (from the customer plan in M1) and what the cook earns (her price in force that day, from M3). The platform's share is the difference, derived and shown, never typed in. Whether the customer price is the cook's price plus a platform charge, or a plan price set apart from the cook's price, is then only a configuration question for the client, and M7 needs no change.
- **"Not charged" and "credited" mean one result, once:** with a draw-down balance, a meal not charged draws nothing, so the customer keeps that meal's value in her balance. "Credited" is read as this: the balance shows the meal's value restored if it had been reserved, and nothing is added on top. The late credit (BR-014) is the only extra credit. If the client meant an extra credit on top of not charging, that is a separate amount and must be said.
- **What the cook earns when a meal is not received:** BR-008 says the cost follows the cause, so I recommend the cook earns for every meal she cooked and handed over (pickup recorded by M5), and the cost of a failed delivery is a platform-paid cost when the rider or the platform caused it. A meal she did not cook, or one where she was at fault, earns nothing or is deducted per the decision. This follows from BR-008 and is my reading, not an approved rule.
- **Ledger shape:** a charge entry for the customer, an earning entry for the cook, and a platform-paid-cost entry when the platform bears a cost, each linked to the meal day and the case.

**Still open (client)**
- Customer plan prices, the platform charge or share, and the revenue model (OQ-028, OQ-034, OQ-006, BR-010).
- Whether an extra credit on top of "not charged" was intended.
- Whether a cook is paid for a meal she cooked that the customer did not receive.

**Impact**
- M7-FR-03, M7-FR-05 and M7-FR-08 can be written without prices; AC-019 and TC-M7-06 stay held until the meaning is confirmed.
- The ledger needs no redesign whichever price model the client chooses.

---

## 2. OQ-088 (M7-F-002): collection, failed payments, an empty balance and refunds

**Approved basis**
- REQ-002: a customer subscribes on a monthly plan and pays in advance. OQ-023: the platform tracks advance payments and adjusts balances; how the advance is collected was not stated.
- DEC-021 (working assumption): the plan runs one month; renewal happens when the customer pays the next advance.
- BR-014 / DEC-012: credits go to the advance balance only, not cash. BR-011: refunds are one of the categories to reconcile.

**Recommendation**
- **Collection through an external payment provider** (a hosted payment page or equivalent), so the platform never stores card details. M7 receives a confirmation with a reference and records the advance. The provider and the methods are the client's choice, based on what their customers use; this is also a security recommendation (M7-DEC-007).
- **Start only after confirmed payment:** a subscription stays "awaiting advance" until M7 confirms the money (M2 already has this state).
- **A payment that fails before the start:** the subscription stays awaiting advance and the customer is told. **A payment that is reversed after the start:** M7 records a reversing entry, alerts finance, and the subscription is shown as having a payment problem; meals already delivered stay charged, and no new meal days are scheduled past the current period until it is resolved.
- **An empty or negative balance:** a meal that was delivered is charged anyway (BR-001), the balance is shown as negative, and finance is alerted; this should be rare because the advance covers the period. Renewal is only by a new advance (DEC-021).
- **Alternative:** stop deliveries when the balance reaches zero. It protects the platform but can leave a customer without lunch on the day; I do not recommend it as the default.
- **Refunds:** unused advance or credit goes back to a payment method only on a finance request approved by a second person (the same two-person approach as M1-FR-013). Compensation credits stay in the balance and are not refunded unless the client decides otherwise (OQ-041). Timing and any provider fees are the client's.

**Still open (client)**
- The provider, the methods, who bears provider fees, and the currency.
- Whether a negative balance is acceptable, or deliveries should stop.
- The refund policy for unused advance and credit (OQ-041).

**Impact**
- TC-M7-20 and TC-M7-21 become defined; T-M7-003 and T-M7-016 depend on the provider.
- M2 may need a small addition to show a payment problem; that would be a change after Gate A, which I would record in M2's review.

---

## 3. M7-DEC-002: M6 decides, M7 computes and applies (closes M6-F-009)

**Approved basis:** BR-016 puts the decision on cause with operations; BR-011 and REQ-016 put the books in one place; M6-DEC-005 proposed that M6 decides the remedy and bearer while M7 holds money. The split was left open until M7 was specified.

**Recommendation:** approve M7-DEC-002 as written. M6 sends the remedy, the cost bearer, the case link and an action key, and never an amount. M7 reads the credit, the exception payment and prices from M1, computes the amount, and applies it once. This keeps one place for amounts and means a changed parameter never needs a change in M6.

**Still open (client):** the values themselves (OQ-040, OQ-037).

**Impact:** M6's design wording changes so its instructions carry no amounts; `M6-F-009` is closed as a working assumption; M7-BR-03 becomes consistent with it.

---

## What I would do if you confirm
Record the three items as working assumptions in `DECISIONS.md`, mark M7-F-001 and M7-F-002 resolved as working assumptions, update the M7 requirements, spec, design, tests and tasks, adjust M6's instruction wording and close `M6-F-009`, note the possible M2 payment-problem addition, and mark OQ-087 and OQ-088 Partly answered. The client still has to confirm.

## Proposed recommendations for open questions (recorded 2026-12-21)

The full recommendations live in the project `OPEN_QUESTIONS.md`, section "Proposed recommendations for the Open questions", and are not copied here. They are working assumptions (DEC-035), not approved rules, and the client has not confirmed them. Questions that affect this module: OQ-034, OQ-041, OQ-061, OQ-089, OQ-090, OQ-031, OQ-091, OQ-092.
