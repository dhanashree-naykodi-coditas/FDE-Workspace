# M6 Operations: Research and Recommended Defaults

Status: **All three recommendations were confirmed by the user in chat on 2026-12-21 (DEC-029): sections 1 and 2 as working assumptions, and M6-BR-04 as an approved rule.** The client has not confirmed them yet; the "still open" items remain open. The text below is the original recommendation, kept as written. Each section separates:
- **Approved basis:** what approved items already say.
- **Recommendation:** my suggested default.
- **Still open:** what only the client can answer.
No value (time, amount, limit) is invented; those stay the client's to set.

Covers the two High findings of `review.md` (M6-F-001, M6-F-002) and one item that needs your approval (M6-BR-04).

---

## 1. OQ-079 (M6-F-001): the replacement meal after a wrong-meal report

**Approved basis**
- BR-014 / AC-020: for a wrong meal reported within the window with a photo, a replacement is sent if there is time before the delivery deadline; otherwise the meal is not charged. When a replacement is sent the customer is charged once for that meal day, and the replacement's cost follows the cause (BR-008).
- D-013 / DEC-025: a cook is never pushed beyond her declared capacity; replacement meals are taken only by cooks who opted in, within capacity, in the area, with a latest time to attempt (a time limit held in M1).
- DEC-021: an allergy or Jain wrong meal is a safety incident.

**Recommendation**
- **Who cooks it:** M6 does not choose. It asks M4 for a replacement allocation for that meal day, and M4 uses the replacement rule it already has (opt-in cooks, delivery area, free capacity, then fewest replacement meals). The original cook is not preferred; she may no longer be cooking or may be the cause. If M4 finds nobody, the approved "not charged" path runs.
- **Who delivers it:** M5 creates a delivery task for it, marked as a replacement and urgent, and operations assigns a rider as for any task.
- **"Is there time":** M6 compares the report time with a latest time to start a replacement. I suggest reusing the M4 replacement time limit instead of adding a new one, and adding one new M1 parameter only if the client wants a separate figure. The value is the client's.
- **Capacity:** a replacement meal counts against the replacing cook's capacity and never exceeds it.
- **No answer in time:** if no replacement is arranged by the latest time, the meal is not charged and the customer is told, with no manual step.
- **Safety incident:** for an allergy or Jain meal, send the replacement only to a cook whose declaration matches (M3-BR-05).
- **Practical note:** reports are counted from the delivery, so many wrong-meal reports will arrive after the deadline. Most will end as "not charged". The client should say how common an in-time report is.

**Still open (client)**
- The time value, and whether a separate parameter is wanted.
- Whether a customer may choose "refund instead of replacement".
- Wording to the customer.

**Impact**
- M4 and M5 each need a new logical operation (request a replacement allocation, create a replacement task). Both modules are past Gate A, so this is a change after Gate A that I would record in their reviews.
- AC-020 stays partly untestable (TC-M6-06) until the time value is set.

---

## 2. OQ-080 (M6-F-002): deciding a cause and an undecided case

**Approved basis**
- BR-016: any operations user decides the cause using the times recorded by the apps and the replies of the cook and the rider, and stores the decision and evidence. A contest goes to a lead.
- BR-008: four causes: cook, rider, platform, customer. The customer-caused case gives no compensation; rider-caused is borne by the platform for now.
- AC-027: if the cook did not mark "ready", decide from the remaining records and replies.
- BR-014: the customer has the remedy first, so an undecided cause never delays the customer.

**Recommendation**
- **Evidence order (guidance shown in the app, not a rule):**
  1. The recorded times: the cook's ready time, the rider's pickup and delivery times, compared with the lunch deadline and the pickup window (M5).
  2. For a wrong meal: the customer's photo against the menu version the cook published and the diet declaration (M3).
  3. The address on the meal day against the customer's recorded address (for a customer-caused case).
  4. The allocation history (M4), for example a late replacement.
  5. The replies of the cook and the rider.
- **A reason is mandatory:** the user picks one of the four causes and writes one line saying which evidence decided it. This keeps decisions comparable without a second decider.
- **If the cause cannot be decided from the evidence:** record the case as "undecided" and let the platform bear the cost. Reason: the customer is already paid (BR-014), and a cook or rider should not be charged without evidence (BR-008 already puts platform and rider-caused costs on the platform). The cook's payout is unaffected.
- **Alternative:** split the cost between the cook and the platform. It looks fair but is harder to explain and to reconcile (BR-011).
- **Review of "undecided" cases:** list them for the lead weekly so patterns (a cook or a rider who is often involved) are visible.

**Still open (client)**
- Whether "platform bears an undecided case" is acceptable, and any limit.
- Whether guidance should also say anything about the minutes of delay that make a cook or rider at fault (that is the same open figure as OQ-036).

**Impact**
- M6-EC-04 and TC-M6-23 move from held to a defined behaviour.
- The customer is never affected by this choice.

---

## 3. M6-BR-04: the reviewer of a contest is not the user who decided

**Approved basis:** BR-016 says a contested decision is reviewed by a designated lead, and that who the lead is, is a configured assignment. It does not say the lead may not be the person who decided.

**Recommendation:** approve M6-BR-04 as written. If the only lead made the decision, the review goes to another user who holds the lead role, and if there is none, to an administrator (M1). A second lead or a named backup should be set before launch, as M1-F-015 already advises for approvals. With about three operations users (D-030), the client should name at least two people who can review.

**Still open (client):** who the leads and backups are, and how many (OQ-037); the target time for a review (OQ-040).

**Impact:** M6-EC-08 and TC-M6-15 move from held to defined; the lead assignment in M1 needs at least two people.

---

## What I would do if you confirm
Record the three items as working assumptions in `DECISIONS.md`, mark M6-F-001 and M6-F-002 as resolved as working assumptions, mark M6-BR-04 Approved, update the M6 requirements, spec, design, tests and tasks, add the new operations to M4 and M5 (noted as a change after Gate A), and mark OQ-079 and OQ-080 Partly answered. The client still has to confirm.

## Proposed recommendations for open questions (recorded 2026-12-21)

The full recommendations live in the project `OPEN_QUESTIONS.md`, section "Proposed recommendations for the Open questions", and are not copied here. They are working assumptions (DEC-035), not approved rules, and the client has not confirmed them. Questions that affect this module: OQ-037, OQ-040, OQ-081, OQ-082, OQ-083, OQ-084, OQ-085, OQ-086.
