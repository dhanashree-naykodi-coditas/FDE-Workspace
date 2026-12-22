# M2 Customer Subscriptions: Specification

Status: Draft · Last updated: 2026-12-21 · Owner of facts: expected behaviour and acceptance

All content is `Proposed`. Open points carry their OQ. Project criteria AC-002, AC-004, AC-009, AC-010, AC-017 and AC-018 apply and are not repeated here.

## Overview
A customer subscribes to a cook and then manages individual days. M2 keeps, for every subscription and working day, one **meal day** record saying what the customer wants. Requests to skip, pause or redirect change meal days if they arrive before the cutoff. The meal list for each day is read from the meal days by the modules that allocate and deliver.

## Actors
- Customer (own subscription only, M1 role table).
- Operations user (sees and, for exceptions, acts for the customer; see W5).
- Other modules: M1 (access and values), M7 (payment), M4 (allocation, cook suggestion), M6 (exceptions), M8 (notices).

## Workflows
### W1 Subscribe
1. Trigger: a customer chooses a plan (one lunch per working day, one month from the start date) and one cook from the suggestions of M4 (REQ-018, DEC-021). The customer takes the cook's published weekly menu; there is no per-day dish choice at launch.
2. Steps: M2 creates the subscription in "awaiting advance"; M7 collects the advance (how: OQ-023); when M7 confirms, the subscription becomes active and meal days exist for the working days of the plan.
3. Outcome: an active subscription with meal days in state "scheduled".
4. Failure: advance not confirmed → no meal days are scheduled. Cook not available or at capacity: M3/M4 decide (BR-003); behaviour toward the customer: not defined.

### W2 Skip a meal day
1. Trigger: the customer asks to skip a day. The screen shows the cutoff for that day (M2-NFR-06).
2. Steps: M2 stamps the time received (M2-NFR-02), reads the cutoff from M1 (M2-BR-03; a clock time on an earlier day, M2-BR-06), compares. Before the cutoff: the meal day becomes "skipped", the request and outcome are recorded, M7 is told once, M8 is asked to notify.
3. Outcome: the day leaves the meal list.
4. Alternative: at or after the cutoff → W5. Day already skipped → no change (M2-EC-04). Cutoff not set → M2-EC-08.

### W3 Pause for a period
1. Trigger: the customer gives a start and end day.
2. Steps: each day in the period is judged on its own cutoff (M2-BR-02). Days before their cutoff become "paused"; days after their cutoff stay "scheduled" and are delivered (BR-012). The customer is shown which days were paused and which were not.
3. Outcome: paused days leave the meal list; M7 is told once per changed day.
4. Open: longest pause (OQ-035); ending a pause early, extending it, automatic resume, effect on the plan end date or price (OQ-051).

### W4 Redirect a day's meal
1. Trigger: the customer picks a day and another address (saved or new).
2. Steps: judged like W2. Before the cutoff: the meal day takes the new address for that day only; the next day returns to the usual address.
3. Outcome: the meal list shows the address for that day.
4. Open: address outside the cook's delivery area, several days at once, price difference (OQ-052, OQ-023).

### W5 Late request and exception
1. Trigger: a skip, pause or redirect request arrives at or after the cutoff for a day.
2. Steps: the request is recorded as "not accepted: cutoff passed" and the customer is told the meal will be delivered and counts as received (BR-012). The customer or operations may raise an exception (for example fever, EC-001). Operations decides in M6 (BR-013, approver and limit: OQ-037).
3. Outcome: if approved, M6 calls M2 and the meal day becomes "skipped by exception"; the customer is not charged and the platform pays the cook (BR-013, in M6/M7). If not approved, nothing changes.
4. Alternative: the meal day has already been allocated or picked up when the exception arrives; effect on the cook and rider: M6 and M4, not defined here.

### W6 Update the profile
1. Trigger: the customer adds or changes an address, allergy or dietary preference.
2. Steps: M2 saves it with the time of change; the allergy and preference are shown to the cook of allocated meals as M1's role table allows (DEC-019).
3. Open: format of the list (fixed or free text), from which meal day a change applies, responsibility for a wrong meal (OQ-053, OQ-039).

### W7 Daily meal list
1. Trigger: M4 or M5 asks for the meals of a day.
2. Steps: after M1 confirms the caller may see them, M2 returns the meal days of that day that are "scheduled" or "redirected", with cook, meal, address and dietary information.
3. Outcome: the same list for every reader; once the cutoff for that day has passed the list changes only by an approved exception.

### W11 Renew, end and change cook (DEC-021)
1. Trigger: a plan period is ending, or the customer or operations wants another cook.
2. Steps: the plan ends at its period end unless the customer pays the next advance through M7 (no automatic charging). A change of cook is made at the start of a new period through the W1 flow; operations may move a customer at any time. If a cook leaves, M4 covers the days and the customer picks a new cook. A customer is never moved to a different price or menu without confirming.
3. Outcome: the subscription points to one cook for each period.
4. Open: calendar or rolling month, leftover balance, leaving or changing cook mid-period (OQ-049, OQ-050, OQ-041, OQ-051).

### W8 Shared subscription, W9 Free trial, W10 Referral (held)
Not specified. Waiting for the sharing rules (OQ-054), trial length, meals, trial-to-paid steps (OQ-007, OQ-055) and the reward (OQ-008). When specified, W9 asks M1 `FindCustomerByIdentifier` and refuses a second trial (AC-003).

## Behaviour rules
M2-BR-01 to M2-BR-05 (`requirements.md`); BR-002, BR-012, BR-013, BR-001 at project level. Values come only from M1.

## States and transitions
Subscription:
| From | Event | To | Conditions |
|---|---|---|---|
| (new) | Customer chooses plan and cook | Awaiting advance | |
| Awaiting advance | M7 confirms the advance | Active | |
| Active | Plan ends, customer leaves, account deactivated | Ended | Not defined: OQ-049, OQ-046, OQ-041 |

Meal day (one per subscription and working day):
| From | Event | To | Conditions |
|---|---|---|---|
| Scheduled | Skip accepted | Skipped | Before the cutoff |
| Scheduled | Pause accepted for the day | Paused | Before the cutoff |
| Scheduled | Redirect accepted | Redirected (scheduled to another address) | Before the cutoff |
| Scheduled / Redirected | Approved exception (M6) | Skipped by exception | Operations approved (BR-013) |
| Skipped / Paused | Customer withdraws the request | Not defined | Open question (OQ-051); a later request would follow the same cutoff |
| any | Cutoff passed | Locked (changes only by approved exception) | M2-BR-04 |
Delivery states of a meal day belong to M5.

## Acceptance criteria
Module-level. Project criteria are not repeated.

| AC id | Criterion (Given / When / Then) | Covers |
|---|---|---|
| AC-M2-01 | Given a subscription awaiting its advance payment, When M7 has not confirmed the advance, Then no meal day is scheduled; When M7 confirms, Then the subscription is active and meal days exist for the plan's working days. | M2-FR-01 |
| AC-M2-02 | Given any skip, pause or redirect request, When M2 decides it, Then a record holds its type, the days, the time received, the cutoff used and the outcome, and the record cannot be changed. | M2-FR-08, M2-BR-04 |
| AC-M2-03 | Given the same skip request sent twice for one day, When the second arrives, Then the day is skipped once, M7 is told once, and the customer is told it was already recorded. | M2-EC-02, M2-FR-11 |
| AC-M2-04 | Given a pause whose first day's cutoff has passed and later days' cutoffs have not, When the request is decided, Then the first day stays scheduled and is delivered, the later days are paused, and the customer sees which days were paused. | M2-FR-04, M2-BR-02, M2-EC-03 |
| AC-M2-05 | Given a pause with an end day, When the period is over, Then meal days after the end day are scheduled again (automatic resume held until OQ-051). | M2-FR-04 |
| AC-M2-06 | Given an accepted redirect for one day, When the meal list is read, Then that day shows the new address and the next day shows the usual address. | M2-FR-05 |
| AC-M2-07 | Given operations has approved an exception for a day after its cutoff, When M6 tells M2, Then the meal day becomes "skipped by exception", leaves the meal list, and M7 is told once. | M2-FR-07 |
| AC-M2-08 | Given a day whose cutoff has passed, When M4 asks for the meal list, Then it holds every scheduled and redirected meal of that day with cook, address and dietary information, and none that is skipped, paused or skipped by exception; and a later skip request for that day is not accepted. | M2-FR-10, M2-FR-06 |
| AC-M2-09 | Given a customer saves allergies, preferences or an address, When it is saved, Then it is stored with the time of change and is visible only as the M1 role table allows. | M2-FR-02 |
| AC-M2-10 | Given the cutoff value is changed in M1 with a start date, When a request is received after that date, Then the new cutoff is used without any change to M2; and given the value is "not set", Then no default is used and the request is not decided automatically (M2-EC-08). | M2-FR-09, M2-BR-05 |
| AC-M2-11 | Given an accepted change of a meal day, When it is saved, Then exactly one notice per changed day reaches M7. | M2-FR-11 |
| AC-M2-12 | Given a customer opens the request screen, When it is shown, Then it states the cutoff for each selectable day and shows only the customer's own subscription. | M2-FR-12, M2-NFR-06 |
| AC-M2-13 | Given a request received exactly at the cutoff instant or later, When it is decided, Then it is not accepted as a skip (BR-012). | M2-EC-01 |
| AC-M2-14 | Given the cutoff is set to time T on the day N days before a meal day (test values), When a skip, pause or redirect for that meal day is received before T on that day, Then it is accepted; at or after T, Then it is not accepted; and the same cutoff applies to all three request types and all cooks. | M2-BR-06, M2-FR-03 to 05 |
| AC-M2-15 | Given a subscription with a cook, When the customer asks to change cook, Then the change takes effect from the start of the next plan period through the subscribe flow; given operations moves a customer, Then it takes effect when operations sets it; and a customer is not moved to a cook with a different price or menu without confirming. | M2-FR-16, M2-FR-17 |
| AC-M2-16 | Given a plan whose period has ended, When the customer has not paid the next advance, Then the subscription ends and no meal days are scheduled after the period; when M7 confirms the next advance, Then the next period's meal days are scheduled. | M2-FR-18 |

## Not covered yet
- The cutoff time, number of days before and calendar-or-working-day rule (OQ-048); calendar or rolling month, leftover balance, mid-period leaving or cook change (OQ-049, OQ-050); pause and redirect limits (OQ-035, OQ-051, OQ-052); dietary details (OQ-053); request channel (OQ-056). The form of the cutoff, one lunch per working day, one-month plans, renewal by payment and the cook model are working assumptions (DEC-021).
- Shared subscription (OQ-054); free trial and referral (OQ-007, OQ-008, OQ-055); AC-003 stays Proposed.
- The values of every parameter (all unset).

## DEC-035 working assumptions: acceptance criteria (added 2026-12-21)

| ID | Criterion | Covers |
|---|---|---|
| AC-M2-17 | Given a pause, When its length is above `[parameter]`, Then it is refused; When it is ended or extended before its cutoff, Then the days and balance adjust; it resumes on its end date. | M2-FR-19 |
| AC-M2-18 | Given a redirect for several days, When each day is before its own cutoff, Then each day is redirected; a day past its cutoff is not; a redirect outside the cook's areas is accepted and operations is alerted. | M2-FR-20 |
| AC-M2-19 | Given a changed diet, When the next meal day is before its cutoff, Then it applies from that day; a meal already allocated goes to operations. | M2-FR-21 |
| AC-M2-20 | Given a shared subscription, When a member who is neither the payer nor named by her requests a skip, Then it is refused; each member's diet is kept apart. | M2-FR-22 |
| AC-M2-21 | Given a new customer, When she starts a trial without a verified phone and email, Then it is refused; a second trial with the same identity is refused (BR-007). | M2-FR-23 |
| AC-M2-22 | Given an operations user entering a skip for a calling customer, When the customer's message time is before the cutoff, Then it is accepted with that time recorded; after the cutoff it is not accepted unless BR-013 is used. | M2-FR-24 |
| AC-M2-23 | Given a delivered meal, When the customer opens a report with more photos than `[parameter]`, Then the extra photos are refused. | M2-FR-25 |
| AC-M2-24 | Given a start date whose cutoff has passed, When the customer subscribes, Then the first meal day is the next working day with an open cutoff and she is told. | M2-FR-26 |
| AC-M2-25 | Given a payment problem reported by M7 for a subscription, Then the customer sees it, no meal day is created after the paid period, and meals already delivered or in preparation stay; When M7 sends AdvanceConfirmed, Then the problem clears; a repeated PaymentProblem event changes nothing. | M2-FR-27 |
| AC-M2-26 | Given a customer subscribing to a cook with room on every plan day, Then M2 holds the room, and When M7 confirms the advance, Then the subscription starts and the hold becomes the allocation; given a day without room, Then the customer is told which day and nothing is created; given the advance is not confirmed or the customer cancels, Then the hold is released; a repeated request with the same key changes nothing. | M2-FR-28 |
| AC-M2-27 | Given a skip, pause or redirect accepted or refused for cutoff, or an exception outcome, Then one notice request goes to M8 with an action key; a repeated request creates no second notice. | M2-FR-29 |
