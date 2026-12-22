# M4 Matching and Allocation: Research (recommended defaults for the two High findings)

Status: **All three recommendations were confirmed by the user in chat on 2026-12-21 (DEC-025): sections 1 and 2 as working assumptions, and the two new M3 items (opt-in to replacement meals, delivery areas) as approved requirements.** The client has not confirmed them yet; the "still open" items remain open. The text below is the original recommendation, kept as written. Each section separates:
- **Approved basis**: what approved project items already say.
- **Recommendation (R-)**: my suggested default, favouring simplicity, explainability and the cook's trust.
- **Still open**: what only the client or the user can answer, and the impact if it stays open.

Findings: `review.md` (`M4-F-001`, `M4-F-002`). Questions: `OPEN_QUESTIONS.md`. No value is invented: every number, time and area below is for the client to set.

---

## 1. OQ-065: how a replacement is chosen and accepted (M4-F-001)

**Approved basis**
- REQ-007, BR-004, AC-005 (Approved): when a cook is unavailable the system finds another available cook with enough capacity; each affected customer is notified; if no meal can be provided the customer is not charged and is credited (BR-014), counted as a platform-caused not-delivered meal (BR-008).
- BR-003 (Approved): a cook is never allocated more than her declared capacity.
- DEC-021 (Approved, working assumption): if a cook leaves, M4 covers the days; nobody is moved to a different price or menu without confirming.
- D-013 (discovery): never push more than the cook declared; two cooks were lost in the pilot this way.
Nothing approved says how one cook is picked from several, or whether the replacement cook must agree.

**Recommendation**
- R-065-1: **who is tried first.** Among cooks who pass every filter, try first the one whose delivery area matches best (R-066-1), then the one with the most free capacity that day, then the one who has taken the fewest replacement meals this month. This is simple to explain in a dispute, and the last step spreads extra meals instead of always loading the same cook (D-028 asks that new cooks also get chances).
- R-065-2: **acceptance by opt-in, not per meal.** A cook states once, in her profile, that she accepts replacement meals up to her declared capacity (a new M3 setting, needs your approval). Only opted-in cooks are used. No per-meal accept step: she is told at once, and the capacity guard (M4-FR-02) already protects her limit. This respects "never push more than declared" without a reply being needed minutes before lunch.
- R-065-3: **latest time.** M4 keeps trying until a "latest time to attempt a replacement" held in M1, always before the lunch deadline. Operations is alerted when a cook becomes unavailable, and again for any meal still unfulfilled at that time.
- R-065-4: **no fixed count of moves.** If a replacement cook then becomes unavailable the meal moves again; the time limit stops the loop, so no extra count rule is needed.
- R-065-5: **nobody found.** The approved path runs by itself: not charged, credited, customer notified, operations alerted. Nobody has to confirm for the credit to apply. Whether operations may still arrange a meal by hand is a separate question (OQ-070).

**Alternatives:**
- No opt-in; any cook with spare capacity is used (simpler for operations, but a cook may be surprised by an extra meal).
- Per-meal accept by the cook (most respectful, but slow and may fail close to lunch).
- Order by rating (waits for OQ-013) or strict rotation (fair but harder to explain).

**Still open:** the time values, whether the opt-in is acceptable, the order preference, how the customer is told about price, menu or diet differences (OQ-068).
**Impact:** M4-FR-06, T-M4-006 and TC-M4-22 stay held; without a latest time, NFR-03 has no figure. Stays High.

---

## 2. OQ-066: "near", "can deliver" and the order of suggestions (M4-F-002)

**Approved basis**
- REQ-018, AC-011 (Approved): suggested cooks have free capacity and can deliver to the customer's location; suggestions use location, availability, capacity, ratings and delivery feasibility.
- REQ-008 (Approved): riders pick up from kitchens and deliver before lunchtime; the deadline is a parameter (value open, OQ-003).
- AC-010 (Approved): a redirect delivers that day's meal to the new address.
- D-020 (discovery): riders collect from several kitchens; some offices block riders at reception.
Nothing approved says how "near" or "can deliver" is decided.

**Recommendation**
- R-066-1: **service areas, not map distance.** Operations assigns each cook the delivery areas she serves (for example an office park or a named locality); a customer's address belongs to an area; a cook can deliver to an address if its area is on her list. With 15 cooks this is easy to keep, needs no map service, and is easy to explain. This adds delivery areas to the cook profile in M3 (new, needs your approval) and the list of areas as configuration kept in M1.
- R-066-2: **delivery time.** Suggestions use only the lunch deadline (REQ-008); pickup windows and rider capacity are M5's and are looked at when M5 is specified.
- R-066-3: **address types.** Home and office are both addresses; a suggestion uses the customer's default address. The customer may add other addresses for redirects.
- R-066-4: **redirects.** A redirect to an address outside the cook's areas is not refused (AC-010 says it is delivered), but operations is alerted until the client decides otherwise.
- R-066-5: **order of the list.** Until ratings are decided (OQ-013), show every eligible cook, most free capacity first. It is simple and gives new cooks a chance. It is a placeholder, not a ranking by quality.

**Alternatives:**
- Distance by map with a maximum radius (more precise, but needs a map service and address geocoding, and the client gives no radius).
- Areas now and distance later.
- Random rotation (fair but unexplainable).

**Still open:** the real areas and who maintains them, whether redirects outside the areas are allowed, the final order (OQ-013), pickup windows (M5).
**Impact:** AC-011 and TC-M4-06 cannot be finalised; T-M4-005, M4-EC-07 and M4-EC-10 stay blocked or open. Stays High.

---

## 3. What the user needs to decide (in chat)
1. Is the replacement model in section 1 the working assumption (order, opt-in with no per-meal accept, latest time kept in M1, move again until then, approved no-charge path when nobody is found)?
2. Is the suggestion model in section 2 the working assumption (service areas assigned by operations, lunch deadline only, redirects not refused but alerted, most free capacity first until ratings are decided)?
3. Do you approve the two new M3 items these need: a cook's opt-in to replacement meals, and delivery areas on her profile?

If you confirm any of them, I would record it as a working assumption (a new decision), update the M3 and M4 documents and mark the finding resolved as a working assumption, as was done for M1, M2 and M3. The client still has to confirm. Until then they stay Proposed.

## Proposed recommendations for open questions (recorded 2026-12-21)

The full recommendations live in the project `OPEN_QUESTIONS.md`, section "Proposed recommendations for the Open questions", and are not copied here. They are working assumptions (DEC-035), not approved rules, and the client has not confirmed them. Questions that affect this module: OQ-030, OQ-067, OQ-068, OQ-069, OQ-070.
