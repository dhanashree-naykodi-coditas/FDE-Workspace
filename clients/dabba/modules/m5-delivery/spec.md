# M5 Delivery: Specification

Status: Draft · Last updated: 2026-12-21 · Owner of facts: expected behaviour and acceptance

All content is `Proposed`. Open points carry their OQ. Project criteria AC-006, AC-013, AC-014, AC-025, AC-027, AC-028, AC-029 and AC-030 apply and are not repeated here.

## Overview
M5 follows each meal from the kitchen to the customer. M4 says which cook cooks it, M2 says where it goes, and M5 records the cook's "ready" mark, the rider's pickup and delivery, and the steel boxes. It watches the clock against the lunch deadline and tells operations early. Its records are the evidence for deciding who caused a problem.

## Actors
- Cook: marks meals ready.
- Rider: sees her tasks, picks up, delivers, collects and returns boxes, works offline.
- Operations user: sees all tasks, assigns riders, receives alerts.
- Other modules: M1 to M4 (inputs); M6, M7, M8 (receive results).

## Workflows
### W1 Create the day's delivery tasks
1. Trigger: M4's allocation for a day exists (state Planned or Confirmed) and M2's meal list for the day.
2. Steps: for each allocated meal M5 creates one task with the cook's kitchen (M3), the delivery address and handover instruction (M2, including a redirect), and the lunch deadline (M1). Unfulfilled or Removed meals get no task (M5-BR-01).
3. Outcome: a list of tasks ready for assignment.

### W2 The cook marks a meal ready
1. Trigger: the cook finishes a meal.
2. Steps: she marks it ready in the cook app; M5 records the meal and the time (AC-025). Riders and operations see it.
3. Open: the exact steps, and whether she may mark a batch at once (OQ-077, OQ-025). A missing mark never blocks pickup (M5-BR-04).

### W3 Assign riders
1. Trigger: tasks exist and a rider's day is being planned.
2. Steps (DEC-027): M5 groups unassigned tasks by kitchen and by the customer's delivery area and suggests the groups. An operations user confirms or changes each group and assigns it to a rider. A run is one rider's list for the day. A rider covers tasks at several kitchens (D-020). The cook's pickup window, kept in M3's pickup details, is shown on the rider's task. Tasks still unassigned at the set time before pickup raise an alert to operations.
3. Open: how many riders, standby cover, the real pickup windows, the time to assign by (OQ-071).

### W4 Pickup
1. Trigger: the rider reaches the kitchen.
2. Steps: she marks the meal picked up (AC-028); M5 records the time. A rider with no network records it on the phone (W6).
3. Outcome: the task is Picked up.

### W5 Deliver or hand over at reception
1. Trigger: the rider reaches the address.
2. Steps: she marks the meal delivered, or handed over at reception when she cannot go further (REQ-024, AC-006, AC-029); M5 records which and the time. M7 is told the meal was received (M5-BR-03); M8 may tell the customer (OQ-078).
3. Late: a delivery after the lunch deadline, or none by then, is flagged late and operations is alerted (AC-030).
4. Open: proof of delivery (OQ-074).

### W6 Work with poor or no network
1. Trigger: any rider action with a weak or missing connection.
2. Steps (DEC-027): when connected, the app saves the rider's tasks for the day on the phone and notes how far its clock is from the platform's. Every action then works offline: the app saves it with the phone's time, shows "saved on phone", sends it when a connection returns, and shows "received" when the platform has it; if sending keeps failing it shows "not sent, retrying", and the rider can see how many actions are waiting (M5-FR-09). The platform keeps the phone's time, the clock difference and its own received time; the phone's time adjusted by the difference is the time that counts for "late"; a difference larger than the allowed value is flagged (M5-BR-02). An action sent twice is applied once. At the end of the day the saved customer details are removed from the phone.
3. Open: which phones riders have, the allowed difference, the wait before "not sent" (OQ-072).

### W7 Steel boxes
1. Trigger: a meal is sent in a steel box; a box is collected; a box is returned to the kitchen.
2. Steps: the rider records each event with the meal's task; M5 lists boxes outstanding per customer and per cook (M5-FR-10, AC-013).
3. Open: identification of single boxes, when a box is collected, who bears a loss (OQ-073, OQ-015).

### W8 Alert operations before and when a meal is late
1. Trigger: the clock reaches an early-warning time (not assigned, not ready, not picked up) or the lunch deadline passes.
2. Steps: M5 raises an alert for operations through M8 (REQ-015, AC-014). After the deadline an undelivered meal is flagged late and M6 is told.
3. Open: the times and who receives alerts (OQ-076, OQ-018, OQ-036).

### W9 A meal moves or changes
1. Trigger: M4 MealReassigned or MealUnfulfilled; M2 redirect or skip before the cutoff.
2. Steps: the task's kitchen or address changes and the rider is told; after pickup operations is alerted; an Unfulfilled or Removed meal's task is cancelled.

### W10 Could not deliver
1. Trigger: the rider cannot deliver (customer not reachable, wrong address, other).
2. Steps: she marks "could not deliver" with a reason; operations is alerted; M6 is told. The meal's fate, redelivery and charge are open (OQ-075).

### W11 Rider status
1. Trigger: operations invites, activates, suspends or removes a rider.
2. Steps (DEC-027, same model as cooks, DEC-023): operations invites a rider, checks her, records who did it and when, and activates her. Any authorised operations user can suspend her at once; the operations lead or an administrator reinstates or removes her. Every status change records a reason; a suspended rider's open tasks go back to unassigned and operations is alerted (M5-EC-05).
3. Open: vetting criteria and engagement (OQ-044, OQ-038).

## Behaviour rules
M5-BR-01 to M5-BR-05 (`requirements.md`); BR-016, BR-017 at project level. Values come only from M1.

## States and transitions
Delivery task of one meal:
| From | Event | To | Conditions |
|---|---|---|---|
| (new) | Meal allocated | Waiting | Task created (W1) |
| Waiting | Rider assigned | Assigned | Rider active |
| Assigned | Rider picks up | Picked up | Ready mark not required (M5-BR-04) |
| Picked up | Rider delivers | Delivered | Time recorded |
| Picked up | Rider hands over at reception | Handed over at reception | Time recorded; counts as received (M5-BR-03) |
| Picked up | Rider cannot deliver | Not delivered | Reason recorded; consequences open (OQ-075) |
| Any open state | M4 Unfulfilled or M2 Removed | Cancelled | Rider told |
The "ready" mark is a separate fact on the task, not a state.

## Acceptance criteria
Module-level. Project criteria are not repeated.

| AC id | Criterion (Given / When / Then) | Covers |
|---|---|---|
| AC-M5-01 | Given M4 has allocated a meal and M2 lists it, When tasks are created, Then one task holds the kitchen, the address and instruction (including a redirect) and the lunch deadline; given a meal is Unfulfilled or Removed, Then no task exists for it. | M5-FR-01, M5-BR-01 |
| AC-M5-02 | Given a cook with a meal, When she marks it ready, Then M5 records the meal and the time and riders and operations can read it; given she has not marked it, Then pickup is still possible. | M5-FR-02, M5-BR-04, AC-025 |
| AC-M5-03 | Given unassigned tasks, When M5 groups them, Then the groups are by kitchen and delivery area and an operations user confirms or changes each before it is assigned; given tasks are still unassigned at the set time before pickup, Then operations is alerted and sees them; given every task has a rider, Then no alert. | M5-FR-03 |
| AC-M5-04 | Given an assigned task, When the rider marks pickup, Then the time is recorded and the state is Picked up; a rider not assigned to it cannot mark it. | M5-FR-04, AC-028 |
| AC-M5-05 | Given a picked-up meal, When the rider marks delivered, or handed over at reception, Then the outcome and time are recorded and M7 is told the meal was received. | M5-FR-05, M5-BR-03, AC-006, AC-029 |
| AC-M5-06 | Given a rider with assigned tasks, When she opens her day, Then she sees for each the kitchen and cook name, the customer's display name, address, handover instruction and a way to reach the customer, and not allergies or payment data; another rider and a customer see none of it. | M5-FR-06, M5-NFR-05, DEC-019 |
| AC-M5-07 | Given a meal delivered after the lunch deadline, or not delivered by it, When the deadline passes, Then it is flagged late, operations is alerted and M6 is told once; a meal delivered on time is not flagged. | M5-FR-07, AC-030 |
| AC-M5-08 | Given a meal with no rider, not ready, or not picked up by an early-warning time, When the time passes, Then operations is alerted before the lunch deadline; given a value is "not set", Then no default is used and operations is alerted. | M5-FR-08, M5-FR-16 |
| AC-M5-09 | Given a rider with no network, When she records pickup, delivery, handover at reception, could not deliver or a box event, Then the app saves it on the phone and shows "saved on phone", and when the connection returns the platform receives it once, the app shows "received", and the phone time, the clock difference and the received time are kept; given sending keeps failing, Then the app shows "not sent, retrying" and the number of waiting actions; given the action is sent twice, Then it is applied once; given the day has ended, Then the saved customer details are removed from the phone. | M5-FR-09, M5-NFR-02, EC-004 |
| AC-M5-17 | Given an action's phone time and the last known clock difference, When M5 decides whether a delivery is late, Then it uses the phone's time adjusted by that difference; given the difference is larger than the allowed value, Then operations is shown a flag. | M5-BR-02, AC-030 |
| AC-M5-18 | Given M4 allocates a replacement for a wrong meal, When M5 receives it, Then it creates one urgent delivery task marked replacement, shows it first in the operations list, and does not create a second task if the message is repeated. | M5-FR-19, DEC-029 |
| AC-M5-10 | Given a meal sent in a steel box, When the box is collected and when it is returned to the kitchen, Then each event is recorded with who and when, and boxes outstanding can be listed per customer and per cook. | M5-FR-10, AC-013 |
| AC-M5-11 | Given a rider is assigned, When M4 moves the meal to another cook or M2 changes the address before the cutoff, Then the task's kitchen or address changes and the rider is told; given the meal was already picked up, Then operations is alerted. | M5-FR-11, M5-EC-04, M5-EC-10 |
| AC-M5-12 | Given a picked-up meal, When the rider marks "could not deliver" with a reason, Then the reason and time are recorded, operations is alerted and M6 is told. | M5-FR-12 |
| AC-M5-13 | Given a delivered meal, When M6, M7 or an operations user reads the delivery record, Then each gets the fields its role allows (cook, rider, ready, pickup and delivery times, outcome, boxes); a role without access is refused; nobody can edit through the view. | M5-FR-13 |
| AC-M5-14 | Given a rider is suspended, When any authorised operations user suspends her, Then it takes effect at once with a reason, her open tasks go back to unassigned, operations is alerted, and she can no longer be assigned; given an invited rider, Then she cannot be set active without a recorded check; given anyone other than the operations lead or an administrator tries to reinstate or remove her, Then it is refused. | M5-FR-14, M5-EC-05 |
| AC-M5-15 | Given any change to a task, When it is saved, Then the record shows who, what, phone time, received time, old and new value, and cannot be edited or deleted. | M5-FR-15, M5-NFR-06 |
| AC-M5-16 | Given a value M5 needs is "not set", When M5 needs it, Then M5 uses no default and operations is alerted; given it is set or changed in M1, Then the new value applies after its start date. | M5-FR-16 |

## Not covered yet
- Number of riders, standby cover, real pickup windows, vetting and pay (OQ-071, OQ-044, OQ-038); which phones riders have and the time values (OQ-072); box details (OQ-073); proof of delivery (OQ-074); failed deliveries (OQ-075); early-warning times (OQ-076); the "ready" mark steps (OQ-077); customer-visible status and live location (OQ-078).
- Rider pay and deductions (OQ-038); deposit, penalty and loss of boxes (OQ-015).
- Acceptance for M5-FR-17 and 18 (held).
- All parameter values (unset).

## DEC-035 working assumptions: acceptance criteria (added 2026-12-21)

| ID | Criterion | Covers |
|---|---|---|
| AC-M5-19 | Given a failed delivery, When the rider picks a reason from the list, Then it is recorded with the time; the meal is held for a same-day attempt and then returned; no charge decision is made by M5. | M5-FR-20 |
| AC-M5-20 | Given a handover at reception, When the rider has not added a photo, Then it is not accepted; a direct delivery is accepted with her mark. | M5-FR-21 |
| AC-M5-21 | Given a customer at the box limit `[parameter]`, When a new box would be added, Then operations is alerted; a box returned with the next meal reduces the count. | M5-FR-22 |
| AC-M5-22 | Given a meal not delivered `[parameter]` minutes after the lunch deadline, Then M6 receives a late event; given an early-warning time reached, Then M6 receives a warning event; M5 holds no alert state. | M5-FR-23 |
| AC-M5-23 | Given a completed or failed delivery, Then its task, times and outcome are readable later, and no rider pay is calculated. | M5-FR-24 |
