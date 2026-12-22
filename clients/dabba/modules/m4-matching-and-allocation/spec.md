# M4 Matching and Allocation: Specification

Status: Draft · Last updated: 2026-12-21 · Owner of facts: expected behaviour and acceptance

All content is `Proposed`. Open points carry their OQ. Project criteria AC-001, AC-004, AC-005, AC-009, AC-011 and AC-014 apply and are not repeated here.

## Overview
M4 turns "who wants a meal" (M2) and "who can cook" (M3) into "who cooks this meal today". Most days it does nothing visible: each customer's meal goes to the cook she subscribed to. It acts when a customer is choosing a cook, when a cook cannot cook, and when a meal is skipped.

## Actors
- Customer (through the app): gets suggestions.
- Cook: sees her list for the day.
- Operations user: sees allocations and alerts; manual allocation is held (OQ-070).
- Other modules: M1, M2, M3 (inputs); M5, M6, M7, M8 (receive results).

## Workflows
### W1 Suggest cooks and hold room for a new subscription
1. Trigger: a new customer asks for cooks near her (REQ-018).
2. Steps: M4 takes the customer's location and recorded diets (from M2); filters cooks by the rule chain: active, free capacity, can serve the customer's diets, no allergen conflict in her menu, can deliver to the location (M4-FR-05); returns the cooks that pass. "Can deliver" means the area of the customer's default address is on the cook's delivery list (DEC-025). The list is ordered by most free capacity until ratings are decided (OQ-013).
3. When the customer picks a cook, M2 asks M4 to hold room for every working day of the plan (M4-FR-04). The hold ends when the subscription starts (after M7 confirms the advance, M2-FR-01) or when it times out.
4. Outcome: a subscription for a cook who can take it; or "no cook available" (M4-EC-12).
5. Open: the real areas and who keeps them, the final order, how room is counted and for how long it is held (OQ-066, OQ-013, OQ-067).

### W2 Allocate the day's meals
1. Trigger: M2's meal list for a day (meal days that are not skipped or paused).
2. Steps: for each meal day M4 allocates the subscribed cook if she passes the capacity and availability checks (M4-FR-02, M4-FR-03). If not, W3 runs for that meal. After the cutoff has passed, the day's allocation is Confirmed: skips are final (BR-012).
3. Outcome: each meal day has a cook and a state.
4. Open: whether and how a Confirmed day may still change (OQ-069).

### W3 Replace a cook who is unavailable, suspended or left
1. Trigger: M3 sends CookAvailabilityChanged or CookStatusChanged (D-016, EC-003); or the cook has no capacity set (M4-EC-05).
2. Steps: for each affected meal day M4 re-runs the rule chain without the unavailable cook, using only cooks who accepted replacement meals (M4-FR-06, DEC-025). The order is best delivery-area match, then most free capacity that day, then fewest replacement meals this month. The first eligible cook receives the meal; the previous cook stays in the record. M4 then tells M8 (customer notified once, REQ-023), the new cook, and M5. Operations sees the change (AC-014).
3. Outcome: the meal is covered; AC-005.
4. Alternative: nobody qualifies, W4.
5. M4 keeps trying until the latest time to attempt a replacement, kept in M1; if the replacement cook becomes unavailable the meal moves again (DEC-025).
6. Open: the time value, whether the client accepts this order and the opt-in (OQ-065); price, menu and diet differences shown to the customer (OQ-068).

### W4 No replacement
1. Trigger: W3 finds no eligible cook.
2. Steps: the meal is marked Unfulfilled. M4 sends an event to M7 (customer not charged), to M6 (credit under BR-014, counted as a platform-caused not-delivered meal, BR-004, BR-008), to M8 (customer notice) and raises an operations alert (AC-014). A meal is never given to a cook who is over capacity or has not declared the customer's diet (M4-BR-04).
3. Outcome: the approved remedy applies without the customer reporting anything.
4. Nobody has to confirm for the approved credit to apply (DEC-025). Whether operations may still arrange a meal by hand is open (OQ-070).

### W5 Free capacity when a meal is skipped
1. Trigger: M2 sends MealDayChanged for a skip, pause or redirect, or applies an approved exception.
2. Steps: for a skip, pause or exception M4 removes the allocation; the place becomes free for others that day. A redirect only changes the delivery address (M5); if the new address is outside the cook's areas it is not refused and operations is alerted (M4-FR-19, DEC-025). Whether it is allowed is open (OQ-066).
3. Outcome: the meal day has state Removed and is never allocated again.

### W6 Show a cook her day
1. Trigger: a cook opens her list for a day.
2. Steps: M1 CheckAccess; M4 returns the number of meals and for each the dietary information (REQ-021, AC-004). No customer phone or address (DEC-019).
3. Open: when the list is final, how she is told of a late change (OQ-069).

### W7 Read the allocation
1. Trigger: M5 plans pickups; M7 totals meals received; M6 decides a cause; operations looks at a day.
2. Steps: M1 CheckAccess; M4 returns meal, cook, state, reason, and the history of cooks for that meal. Fields per the M1 role table.

### W8 A cook leaves or is suspended
1. Trigger: M3 CookStatusChanged to suspended or left.
2. Steps: W3 runs for every future meal day of that cook, in date order. Customers are told and, for a cook who has left, pick a new cook through W1 (DEC-021).

### W9 A cook lowers her capacity (open)
1. Trigger: M3 reports lower capacity than meals allocated for a day.
2. Steps: M4 cannot keep the excess (BR-003). Which meals move, who is told and by when are not defined (OQ-067). Held.

## Behaviour rules
M4-BR-01 to M4-BR-04 (`requirements.md`); BR-003, BR-004 at project level. Values come only from M1.

## States and transitions
Allocation of one meal day:
| From | Event | To | Conditions |
|---|---|---|---|
| (new) | Meal day appears in M2's list | Planned | Subscribed cook eligible; otherwise W3 |
| Planned | Cutoff passes | Confirmed | Skips are final (BR-012) |
| Planned / Confirmed | Cook unavailable, suspended or left | Planned (new cook) | Another cook found; previous cook kept in the record |
| Planned / Confirmed | No cook qualifies | Unfulfilled | W4 |
| Planned / Confirmed | Skip, pause or approved exception | Removed | W5 |
| Confirmed | Late change | not defined | OQ-069 |

## Acceptance criteria
Module-level. Project criteria are not repeated.

| AC id | Criterion (Given / When / Then) | Covers |
|---|---|---|
| AC-M4-01 | Given a meal day that is not skipped and whose subscribed cook is active, available and under capacity, When the day is allocated, Then it goes to the subscribed cook; given the day is not a working day, Then nothing is allocated. | M4-FR-01 |
| AC-M4-02 | Given a cook with capacity N and N meals allocated for a day, When one more meal is allocated, including two requests at the same moment for the last place, Then the meal is refused when she is full, only as many requests succeed as there are free places (one for one place), and the number allocated never exceeds N. | M4-FR-02, M4-NFR-02, AC-001 |
| AC-M4-03 | Given a cook who is suspended, left, unavailable that day, or has no capacity set, When any meal is allocated, Then she receives none. | M4-FR-03, M4-BR-01 |
| AC-M4-04 | Given a cook with room for the plan's working days, When M2 asks for room, Then M4 holds it; given she has no room for one of the days, Then it is refused; given the hold ends without a subscription, Then the room is free again. | M4-FR-04 |
| AC-M4-05 | Given a customer with a recorded Jain preference, When she asks for cooks, Then only cooks who declared Jain, have free capacity and whose delivery areas include the area of her default address are returned, most free capacity first; a cook whose menu that day contains an allergen the customer recorded is not returned; a customer with no restriction gets cooks who pass the other filters. | M4-FR-05, M4-BR-03, AC-011 |
| AC-M4-06 | Given a cook becomes unavailable for a day and another cook passes every filter, When M4 reassigns, Then each affected meal goes to an eligible cook who stays within capacity, the customer is notified once through M8, the new cook is told, M5 sees the new cook, and the previous cook is kept in the record. | M4-FR-06, M4-FR-07, AC-005 |
| AC-M4-07 | Given no cook passes the filters for a meal, When M4 reassigns, Then the meal is Unfulfilled, M7 is told not to charge, M6 is told for the credit, M8 notifies the customer, an operations alert is raised, and the meal is not given to an ineligible cook. | M4-FR-08, M4-BR-04, AC-014 |
| AC-M4-08 | Given an allocated meal, When M2 reports a skip, a pause or an approved exception, Then the allocation is removed, the place is free for others that day, and the meal is never allocated again. | M4-FR-09, AC-009 |
| AC-M4-09 | Given a cook with meals allocated, When she opens her day, Then she sees the number of meals and each meal's dietary information and not the customer's phone or address; another cook sees none of it. | M4-FR-10, AC-004, DEC-019 |
| AC-M4-10 | Given an allocation, When M5, M7, M6 or an operations user reads it, Then each gets the fields its role allows; a role without access is refused; nobody can edit through the view. | M4-FR-11 |
| AC-M4-11 | Given any allocation decision, When it is saved, Then the record shows the meal day, cook, previous cook, rule used, values used, who or what decided and when, and cannot be edited or deleted. | M4-FR-12, M4-NFR-05 |
| AC-M4-12 | Given a value M4 needs (for example the latest time to attempt a replacement) is "not set", When M4 needs it, Then M4 uses no default and operations is alerted; given it is set or changed in M1, Then the new value applies after its start date. | M4-FR-13 |
| AC-M4-13 | Given the same M2 or M3 event arrives twice, or two events arrive in the wrong order, When M4 handles them, Then the allocations are the same as with one event in the right order. | M4-FR-14, M4-EC-04 |
| AC-M4-14 | Given a cook lowers her capacity below the meals allocated for a day, When M4 reads the change, Then M4 does not keep more than the new capacity; which meals move is held (OQ-067). | M4-FR-15 |
| AC-M4-15 | Given a cook is suspended or leaves, When M4 handles the status change, Then every future meal day of hers is re-allocated or marked Unfulfilled, in date order, and the customers are told. | M4-EC-01, W8 |
| AC-M4-16 | Given several eligible cooks and one who has not accepted replacement meals, When a meal is replaced, Then only cooks who accepted are used, the order is best area match, then most free capacity, then fewest replacement meals this month, no cook goes beyond her capacity, and if the replacement cook becomes unavailable before the latest time the meal moves again; after that time it is Unfulfilled. | M4-FR-06, M4-BR-05, M4-EC-03 |
| AC-M4-17 | Given a redirect to an address whose area is not on the cook's list, When M2 reports it, Then the redirect is not refused, M5 gets the new address, and operations is alerted. | M4-FR-19, AC-010 |
| AC-M4-18 | Given M6 asks for a replacement for a wrong meal, When M4 finds an eligible cook by its replacement rule, Then it allocates the meal to her within her capacity, tells M5 (urgent replacement task) and answers M6; given none is found, Then it answers "none found" and M6 does not charge the meal; given an allergy or Jain meal, Then only a cook whose declaration matches is considered. | M4-FR-20, DEC-029 |

## Not covered yet
- The time values and client acceptance of the replacement model (OQ-065); the real areas, redirects outside them and the final order (OQ-066, OQ-013); room counting and hold length, capacity lowering (OQ-067); price, menu and diet differences (OQ-068); the cook's list timing and late changes (OQ-069); manual allocation (OQ-070).
- Ratings (held, OQ-013); shared subscriptions (REQ-005); acceptance for M4-FR-16 to 18.
- All parameter values (unset).

## DEC-035 working assumptions: acceptance criteria (added 2026-12-21)

| ID | Criterion | Covers |
|---|---|---|
| AC-M4-19 | Given a working day with declared capacity 'C', When allocation would give a cook more than 'C', Then it is refused; When total capacity is below meals expected for a day, Then operations is alerted. | M4-FR-21 |
| AC-M4-20 | Given a subscription being paid, When the room-hold time `[parameter]` ends without payment, Then the held room is released; When the payment fails, Then it is released at once; While it is held, Then it counts against the cook's capacity. | M4-FR-22 |
| AC-M4-21 | Given a replacement cook allocated, Then M8 is asked to tell the customer the day and the new cook, and the meal is charged once. | M4-FR-23 |
| AC-M4-22 | Given the cutoff has passed, When someone tries to add a meal to a cook's list after the rider collected, Then it is refused unless it comes from an approved exception or a replacement. | M4-FR-24 |
| AC-M4-23 | Given a manual replacement, When the chosen cook is inactive, unavailable, not opted in, at capacity, not matching the diet or allergen, or the latest replacement time has passed, Then it is refused with the reason; otherwise it is made and recorded as manual with who, when and why. | M4-FR-25 |
