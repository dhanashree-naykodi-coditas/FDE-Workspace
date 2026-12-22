# M2 Customer Subscriptions: Research (recommended defaults for the four High findings)

Status: **All four recommendations were confirmed by the user in chat on 2026-12-21 as working assumptions (DEC-021).** They are not yet confirmed by the client; the "still open" items remain open. The text below is the original recommendation, kept as written. Each section separates:
- **Approved basis**: what approved project items already say.
- **Recommendation (R-)**: my suggested default, favouring simplicity and the stated business goals.
- **Still open**: what only the client or the user can answer, and the impact if it stays open.

Findings: `review.md` (`M2-F-001` to `M2-F-004`). Questions: `OPEN_QUESTIONS.md`. No value (hours, prices, amounts) is invented.

---

## 1. OQ-048: what the cutoff is measured from (M2-F-001)

**Approved basis**
- BR-002 (Approved): skip, pause and redirect are accepted only before the cutoff; it is configurable; it must not be so strict that customers leave.
- D-006 (Rahul, discovery): "in time matters because the cooks go to the market early". It is a stated reason, not a rule.
- REQ-027 / DEC-005 (Approved): the cutoff value is configurable.
Nothing approved says what it is measured from.

**Options**
| Option | Meaning | For | Against |
|---|---|---|---|
| A | A clock time on an earlier day ("by 8 pm the day before") | Easy to understand; gives the cook the evening to plan and shop (D-006) | Less flexible for a customer who wakes up ill (EC-001) |
| B | A number of hours before lunch or pickup | Customer-friendly, later cutoff | Falls in the early morning, after cooks have shopped, so it clashes with D-006 |
| C | Different per cook | Matches each cook's routine | More to configure and explain; per-cook values are open (OQ-004) |

**Recommendation**
- R-048-1: use option A: one clock time on an earlier day, and let the client set the time and how many days before (the value is theirs; this document sets none).
- R-048-2: the same cutoff for skip, pause and redirect, and the same for every cook at launch (consistent with M1-DEC-004; per-cook values can be added later through M1's scope field).
- R-048-3: "the day before" means the previous **calendar** day, even if that is a weekend, because customers act on weekends. Alternative: the previous working day. This sub-point needs the client.
- R-048-4: the exception route (BR-013) stays the way to handle sudden illness, so the cutoff itself can stay firm.

**Still open:** the time, the day offset, the weekend rule, whether cooks really shop the evening before.
**Impact:** M1's parameter kind must hold "time of day plus days before" (a small update to the M1 design). AC-002, AC-009, AC-010 and AC-017 can be tested only with this form. Stays High until answered.

---

## 2. OQ-049: what a subscription contains (M2-F-002)

**Approved basis**
- REQ-002 / D-005: a monthly plan, paid in advance.
- BR-004 / D-014: a lunch is guaranteed on every working day; working days are configurable.
- REQ-025: the advance balance is adjusted automatically when a meal is skipped, paused or redirected (so the advance behaves like a balance that is used as meals are received, BR-001).
- REQ-017: 15 cooks, 2,000 subscribers at launch.
Nothing approved says which meals, how many per day, how long a plan runs, or how it ends.

**Recommendation**
- R-049-1: **one lunch per working day** per subscription at launch. This follows the lunch guarantee and the scale check (OQ-030 assumes one meal a day). Other meals (breakfast, dinner) are out of scope until the client says otherwise (OQ-033). Several meals on one day only through a shared subscription (D-011, OQ-054).
- R-049-2: **meal days are the configured working days**; the customer does not pick weekdays separately at launch.
- R-049-3: **plan period: one month from the subscription start date**, paid in advance. (Alternative: calendar month, which suits month-end finance, D-031, but needs a part-month price for a mid-month start; prices are undecided.) This sub-point needs the client and finance.
- R-049-4: **renewal by the customer paying the next advance**, not automatic charging, until M7 decides how the advance is collected (OQ-023). Automatic renewal can be added when payments support it.
- R-049-5: **ending:** a plan ends at the end of its period if not renewed. What happens to a balance left over (skipped or paused days) is a finance decision: OQ-041 and OQ-051. Recommended to ask: carry over to the next plan, or refund. Leaving in the middle of a period is not defined by any approved item.

**Still open:** whether lunch-only is right, plan period type, renewal, leftover balance, leaving mid-period.
**Impact:** defines the plan parameter, how many meal days are created (T-M2-003), the balance logic in M7, and M2-EC-11. Stays High until answered.

---

## 3. OQ-050: how a customer gets a cook and meals (M2-F-003)

**Approved basis**
- REQ-002: a customer subscribes **to a cook**.
- REQ-018: the platform suggests cooks using location, availability, capacity, ratings and delivery feasibility (M4).
- REQ-006: a cook publishes a weekly menu. BR-006: cooks set their own prices. BR-003: capacity is never exceeded.
- REQ-007 / BR-004: if a cook is unavailable, another cook is found and the customer notified.
Dish choice, changing cook, and what happens when a cook leaves are not stated.

**Recommendation**
- R-050-1: the customer subscribes to **one named cook**, chosen from the suggestions M4 gives (REQ-018).
- R-050-2: the customer **takes the cook's published weekly menu**; no per-day dish choice at launch. The cook already declares capacity per day (BR-003), and a dish choice would multiply what the cook must plan. Revisit after the pilot-sized launch.
- R-050-3: **changing cook:** allowed at the start of a new plan period through the same subscribe flow; operations may move a customer at any time. A change mid-period is not recommended until balance and menu differences are decided.
- R-050-4: **a cook leaves for good:** M4 handles the days in the meantime as an unavailable cook (REQ-007); operations contacts the customer; the customer picks a new cook from suggestions. A customer is never moved to a cook with a different price or menu without their confirmation (differences: OQ-010, OQ-034).

**Still open:** dish choice, mid-period change, differences in price or menu, notice period for a leaving cook.
**Impact:** shapes M3 (menus) and M4 (suggestions, allocation); the subscription entity has one cook field. Stays High until answered.

---

## 4. OQ-039: who is responsible for a wrong allergy or Jain meal (M2-F-004)

This is a project-wide question that M2, M3, M4 and M6 touch. It is not legal advice; liability for harm needs the client's legal adviser.

**Approved basis**
- REQ-004 and REQ-021: the customer records allergies and preferences; the cooks concerned see them (shown only as the M1 role table allows, DEC-019).
- BR-014 (Approved, DEC-012, DEC-013): a wrong meal gets a replacement if there is time, otherwise the meal is not charged; a report needs a photo (BR-015).
- BR-008, BR-016 (Approved): the cost follows the cause, decided by operations using the records.
BR-014 covers the money remedy only. What else happens for a safety problem is not decided (OQ-039).

**Recommendation**
- R-039-1: treat an allergy- or diet-related wrong meal as a **safety incident**, not only a money case. It triggers an immediate operations alert marked urgent (REQ-015), operations contacts the customer, and the cause and evidence are stored as for any case (BR-016).
- R-039-2: **who does what:** the platform shows the recorded allergy clearly to the assigned cook, and the cook follows what is shown or marks the meal as one she cannot make; the customer keeps the profile accurate. The money cost follows the cause as already approved (BR-008).
- R-039-3: **cooks declare the diets and allergen exclusions they can serve** (for example Jain), and M4 suggests only matching cooks. This is a new requirement for M3 and M4 and needs your approval.
- R-039-4: **repeat incidents** for one cook go to operations for review. The consequence (warning, removal) is not defined here; ask the client.
- R-039-5: the client's legal adviser should review what the customer is told: home kitchens cannot guarantee an allergen-free meal. Text and liability are for the client, not for me.

**Still open:** who bears non-money consequences, the cook consequence for repeats, the customer-facing wording, applicable law.
**Impact:** M2 can only store the dietary data and show it per the M1 table. Until this is decided M2 cannot state what the platform promises about it, and M3, M4 and M6 cannot define filtering, labels or incident handling. Stays High.

---

## 5. What the user needs to decide (in chat)
1. Is option A (a clock time on an earlier day, same for all cooks and for all three request types) the working assumption for the cutoff form (section 1)?
2. Is the subscription shape in section 2 the working assumption (one lunch per working day, working-day meal days, one month from the start date, renewal by payment of the next advance)?
3. Is the cook and meal model in section 3 the working assumption (one named cook from suggestions, the cook's weekly menu, change at period start)?
4. Is the safety approach in section 4 the working assumption (urgent incident, cooks declare diets so M4 filters, repeat incidents reviewed), with liability wording left to the client's legal adviser?

If you confirm any of them, I would record it as a working assumption (a new decision), update the M2 documents (and the cutoff parameter kind in M1) and mark the finding resolved as a working assumption, as was done for M1. The client still has to confirm. Until then they stay Proposed.

## Proposed recommendations for open questions (recorded 2026-12-21)

The full recommendations live in the project `OPEN_QUESTIONS.md`, section "Proposed recommendations for the Open questions", and are not copied here. They are working assumptions (DEC-035), not approved rules, and the client has not confirmed them. Questions that affect this module: OQ-035, OQ-051, OQ-052, OQ-053, OQ-054, OQ-055, OQ-056, OQ-084.
