# M5 Delivery: Research (recommended defaults for the two High findings)

Status: **All three recommendations were confirmed by the user in chat on 2026-12-21 (DEC-027): sections 1 and 2 as working assumptions, and REQ-010 as an approved requirement.** The client has not confirmed them yet; the "still open" items remain open. The text below is the original recommendation, kept as written. Each section separates:
- **Approved basis**: what approved project items already say.
- **Recommendation (R-)**: my suggested default, favouring simplicity and evidence that can be explained.
- **Still open**: what only the client or the user can answer, and the impact if it stays open.

Findings: `review.md` (`M5-F-001`, `M5-F-002`). Questions: `OPEN_QUESTIONS.md`. No value is invented: every time, number and limit below is for the client to set.

---

## 1. OQ-071: assigning riders and planning the day (M5-F-001)

**Approved basis**
- AC-028 (Approved): a meal allocated to a cook and a rider assigned to it; the rider's pickup is recorded.
- REQ-008, D-020 (Approved, discovery): riders pick up from several kitchens and deliver before lunch.
- REQ-015, AC-014 (Approved): operations is alerted about delays and missing meals.
- DEC-019 (Approved): rider accounts are created by operations; a rider sees only her assigned deliveries.
- D-030 (discovery): operations is "me and two more".
- BR-008 (Approved): the platform bears rider-caused costs for now; rider engagement and pay are open (OQ-038).
Nothing approved says how a rider is assigned, how a run is grouped, or who covers an absent rider.

**Recommendation**
- R-071-1: **operations assigns, with grouped suggestions.** For the first launch operations assigns each meal to a rider. To keep that workable for about three people, M5 groups the unassigned meals by kitchen and by the customer's delivery area (the same areas used for matching, DEC-025) and suggests the groups; an operations user confirms or changes each one. A "run" is one rider's list for the day.
- R-071-2: **no fixed rider capacity.** How many meals a rider can carry is not known; operations judges it. M5 only shows the count in each run.
- R-071-3: **assign by a set time.** Meals still unassigned at a time before pickup, kept in M1, raise an alert (this is AC-M5-03).
- R-071-4: **an absent rider.** Her open meals go back to unassigned and operations is alerted; operations assigns them again. Whether there are standby riders is the client's decision.
- R-071-5: **pickup windows.** A cook's pickup window (when her meals are ready for collection) is part of the pickup details already kept for her in M3, set by operations with the cook. M5 shows the window in the rider's task. The values are the client's.
- R-071-6: **rider onboarding follows the cook model (DEC-023).** M5 owns the rider profile and status; operations invites a rider, checks her (the way is the client's), records who did it, and activates her; any authorised operations user can suspend her at once; the operations lead or an administrator reinstates or removes her; every status change records a reason. Pay and engagement stay with OQ-038 and M7.

**Alternatives:**
- Fully automatic assignment from rider and kitchen locations (less daily work, but it needs rider capacity and location data that the client has not given, and live location is not requested).
- Riders choose their own runs (flexible, but harder to guarantee every meal is covered).
- Fixed rider-to-kitchen pairs (simple, but one absence uncovers a kitchen).

**Still open:** the number of riders, standby cover, the real pickup windows, the time to assign by, rider vetting and pay (OQ-044, OQ-038).
**Impact:** AC-M5-03, T-M5-005 and TC-M5-03 stay held until confirmed; AC-028 can only be tested with a method. Stays High.

---

## 2. OQ-072: offline actions and which time counts (M5-F-002)

**Approved basis**
- OQ-016 (Answered, user chat 2026-12-19): the rider app must work in poor or no network, with clear delivery-status handling. Which actions, and rider smartphones, were not stated.
- REQ-010 and EC-004 are still `Proposed`; they say the rider app supports poor or no network and always shows a clear delivery status.
- BR-016, AC-023, AC-028, AC-029 (Approved): the decision on cause uses the times recorded by the apps.
- D-022 (discovery): the pilot app hangs and the rider does not know whether an action was marked.
- BR-008 (Approved): rider-caused costs are borne by the platform for now.
Nothing approved lists the offline actions or says which time counts.

**Recommendation**
- R-072-1: **every rider action works offline:** pickup, delivered, handed over at reception, could not deliver, and box events. The rider's tasks for the day are saved on her phone when she is connected, so she can work in a basement; the saved customer details are removed at the end of the day (privacy, M5-NFR-05).
- R-072-2: **always one clear status per action:** "saved on phone" until the platform has it, then "received". If it has not been received after a set wait while the phone is connected, the app shows "not sent, retrying". The rider can always see how many actions are waiting. This answers D-022 directly.
- R-072-3: **which time counts: the phone's time, adjusted.** Each time the phone is connected it notes how far its clock is from the platform's. The platform keeps the phone's time, that difference, and the received time, and uses the phone's time as adjusted by the last known difference for "late". A difference larger than an allowed value is flagged to operations.
- R-072-4: **why not the received time alone:** a rider in a basement would look late because the network was bad, not because she was. **Why not the phone time alone:** it can be wrong or changed. While rider-caused costs are borne by the platform (BR-008) the incentive to change a clock is small; if a rider deduction is introduced later (OQ-038) this should be reviewed.
- R-072-5: **riders need smartphones.** I assume nothing; the client should confirm which phones riders have before design. If some riders do not have smartphones, another way to record is needed and is not specified.

**Alternatives:**
- Use the received time alone (simplest, but unfair to riders in poor network).
- Use the phone's time alone (fair, but easy to dispute).
- Online only, with a retry message (simplest to build, but it is exactly the pilot's problem).

**Still open:** the allowed time difference and the wait before "not sent", which phones riders have, whether the cook's "ready" mark needs the same treatment (cooks are likely at home with network; not asked, OQ-077).
**Impact:** AC-M5-09, T-M5-008, TC-M5-09 to TC-M5-11 stay held until REQ-010 is approved and the values are given. Stays High.

---

## 3. What the user needs to decide (in chat)
1. Is the assignment model in section 1 the working assumption (operations assigns with grouped suggestions, no fixed rider capacity, assign by a set time, absent rider returns meals to unassigned, pickup windows kept in M3's pickup details, rider onboarding following the cook model)?
2. Is the offline model in section 2 the working assumption (all rider actions offline, one clear status per action, the phone's time adjusted by the last known clock difference counts, large gaps flagged, riders have smartphones to be confirmed)?
3. Do you approve REQ-010 as written (the rider app supports poor or no network and always shows a clear delivery status), now that OQ-016 is answered? It is still `Proposed`.

If you confirm any of them, I would record it as a working assumption (a new decision), update the M5 documents and mark the finding resolved as a working assumption, as was done for M1 to M4. The client still has to confirm. Until then they stay Proposed.

## Proposed recommendations for open questions (recorded 2026-12-21)

The full recommendations live in the project `OPEN_QUESTIONS.md`, section "Proposed recommendations for the Open questions", and are not copied here. They are working assumptions (DEC-035), not approved rules, and the client has not confirmed them. Questions that affect this module: OQ-036, OQ-038, OQ-073, OQ-074, OQ-075, OQ-076, OQ-077, OQ-078.
