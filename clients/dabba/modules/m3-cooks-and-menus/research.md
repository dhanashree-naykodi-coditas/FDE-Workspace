# M3 Cooks and Menus: Research (recommended defaults for the two High findings)

Status: **All three recommendations were confirmed by the user in chat on 2026-12-21 (DEC-023): sections 1 and 2 as working assumptions, and M3-FR-06 and M3-BR-05 (section 3) as approved requirements with a working-assumption format.** The client has not confirmed them yet; the "still open" items remain open. The text below is the original recommendation, kept as written. Each section separates:
- **Approved basis**: what approved project items already say.
- **Recommendation (R-)**: my suggested default, favouring simplicity and safety.
- **Still open**: what only the client or the user can answer, and the impact if it stays open.

Findings: `review.md` (`M3-F-001`, `M3-F-002`, and `M3-F-003` for section 3). Questions: `OPEN_QUESTIONS.md`. No value is invented. This is not legal advice; any food-safety registration or rule is for the client to name.

---

## 1. OQ-057: cook onboarding, vetting and status (M3-F-001)

**Approved basis**
- DEC-019 (Approved): cook accounts are invite-only, created or approved by operations.
- DEC-021 (Approved, working assumption): operations may move a customer at any time; if a cook leaves, M4 covers the days; repeat allergy incidents for a cook go to operations for review.
- D-003, D-013 (discovery): cooks are home cooks; the pilot lost two cooks by overloading them.
- BR-005 (Approved): cooks are paid weekly; bank details are M7's.
Nothing approved says how a cook is found, checked or removed.

**Recommendation**
- R-057-1: **ownership.** M3 owns the cook profile, status and onboarding steps; operations does them in the operations app; M1 only creates the account. This closes M1-F-016.
- R-057-2: **a short launch process for 15 cooks:** operations invites the cook; she sets up her profile (name, kitchen area, pickup details, the diets she can serve, her capacity); operations checks her (a call or a visit, as the client prefers) and then sets her active. Collect only what is needed; bank details go to M7. Any food-safety registration, inspection or training the client or the local rules require is for the client to define; M3 would record that the check was done and by whom.
- R-057-3: **status control.** Any authorised operations user can suspend a cook at once (a safety problem should not wait). Reinstating or removing her is done by the operations lead or an administrator, and every status change records a reason (this uses the change record, M3-FR-10, and the M1 roles of DEC-019).
- R-057-4: **when a cook is suspended or removed.** Her meals are covered by M4, operations contacts affected customers, and customers pick a new cook (DEC-021). Her last payout and any held deductions are handled by M7 (not defined here).

**Alternatives:** open self-registration with later approval (faster to grow, but the pilot's cook supply problems point to care; and DEC-019 already says invite-only); no formal check (simplest, weakest on safety).
**Still open:** the vetting criteria and who does them, any food-safety registration, training, reinstatement rule, the final payout.
**Impact:** blocks M3-FR-14 and T-M3-015 and the details of the status lifecycle (OQ-057); Gate B stays blocked until answered or accepted. Stays High.

---

## 2. OQ-058: menu content and changing a published menu (M3-F-002)

**Approved basis**
- REQ-006 / AC-015 (Approved): a cook publishes a weekly menu; the platform saves it.
- DEC-021 (Approved, working assumption): the customer takes the cook's published weekly menu; one lunch per working day.
- REQ-004 / REQ-021 (Approved): customers record allergies; the cook sees them.
- BR-013 (Approved): operations may approve an exception for a late request; the customer is not charged.
Nothing approved says what a menu entry holds or whether a published menu can change.

**Recommendation**
- R-058-1: **content.** One entry per working day: the meal's name, a short description of what is in it, the allergens it contains (chosen from a fixed list, extended by operations) and its diet tags (matching the diets she declared, section 3). A photo is optional. Free text is allowed for the description only, so that allergen checks use the list, not the text.
- R-058-2: **dishes per day.** One meal per day (one lunch, DEC-021). The meal may have several items (for example bread, vegetable, dal), described in one entry.
- R-058-3: **publishing.** The next week's menu is published by a deadline kept in M1 (the client sets the day and time). If a cook has not published by then, operations is alerted (REQ-015) and contacts her; customers see "menu not yet published". Nothing is removed automatically.
- R-058-4: **change after publishing.** Before a change deadline (also in M1) the cook may edit her menu. After it, only operations can approve a change, with a reason. A change that adds or alters an allergen or a diet tag for a day always triggers an urgent notice (M8) to customers with a recorded restriction who have that day's meal, and operations may approve an exception for them through the existing route (BR-013). Every version is kept, so a dispute can show what the customer was told (M3-DEC-003).
- R-058-5: **who sees what.** Customers see the published menu with allergens and diet tags before subscribing (part of the public view, DEC-019).

**Alternatives:** no changes after publishing at all (safest, but a missing ingredient forces a late change anyway); free-text allergens (flexible, but cannot be checked or filtered).
**Still open:** the allergen list, the two deadlines, whether all subscribers or only those with restrictions are notified, who verifies a cook's allergen entries (OQ-062).
**Impact:** AC-015 only checks saving; without this the spec cannot support the allergy safety assumption of DEC-021 (M2 dietary data, M4 filtering, M6 incidents). TC-M3-17 stays held. Stays High.

---

## 3. Diet declaration (M3-F-003): approval of M3-FR-06

DEC-021 made this a new requirement that needs your approval once M3 is specified. It is not High, but it depends on sections 1 and 2.

**Recommendation**
- R-062-1: approve M3-FR-06 as written: a cook declares the diets and allergen exclusions she can serve; M4 suggests only matching cooks to a customer with a recorded restriction (M3-BR-05).
- R-062-2: **format.** A fixed list of diets and allergens (the call named Jain and peanut), extended by operations when a new one is needed, plus an optional free-text note. The same list is used for menu allergens and for customers' profiles (OQ-053), so matching is exact.
- R-062-3: **checking.** The declaration is part of the onboarding check (section 1) and is visible to operations; a cook with a repeat incident is reviewed (DEC-021).
- R-062-4: **renewal.** She renews it when her kitchen or menu changes and when operations asks; any regular interval is the client's to set.
- R-062-5: the wording of what the customer is told about home kitchens is for the client's legal adviser (as in DEC-021).

**Still open:** the list itself, the renewal interval, the cross-contamination wording (OQ-062).

---

## 4. What the user needs to decide (in chat)
1. Is the onboarding and status model in section 1 the working assumption (M3 owns it, operations checks the cook, any operations user can suspend, lead or administrator reinstates or removes, reason recorded)?
2. Is the menu model in section 2 the working assumption (one meal per day with allergen list and diet tags, two deadlines in M1, after-deadline changes only by operations, urgent notice and exception route for allergen changes)?
3. Do you approve M3-FR-06 and M3-BR-05 (diet declaration) with the format in section 3?

If you confirm any of them, I would record it as a working assumption (a new decision), update the M3 documents and mark the finding resolved as a working assumption, as was done for M1 and M2. The client still has to confirm. Until then they stay Proposed.

## Proposed recommendations for open questions (recorded 2026-12-21)

The full recommendations live in the project `OPEN_QUESTIONS.md`, section "Proposed recommendations for the Open questions", and are not copied here. They are working assumptions (DEC-035), not approved rules, and the client has not confirmed them. Questions that affect this module: OQ-059, OQ-060, OQ-061, OQ-063, OQ-064, OQ-077.
