# M5 Delivery: Requirements

Status: Draft · Last updated: 2026-12-21 · Owner of facts: what the module must do and obey

Project items are linked by ID, not copied. Approved items M5 serves: REQ-008, REQ-009, REQ-010 (approved 2026-12-21, DEC-027), REQ-024, REQ-015, REQ-017, BR-016, BR-017, AC-006, AC-013, AC-014, AC-025, AC-027, AC-028, AC-029, AC-030, EC-005, EC-006, EC-008, DEC-019, DEC-027. Proposed: EC-004.
Every `M5-` item is **Proposed**: it is my wording of an approved item or a consequence of one. Nothing here sets a value.

## Functional requirements
| ID | Requirement | Source | Status | Acceptance |
|---|---|---|---|---|
| M5-FR-01 | M5 holds one delivery task for each meal that M4 has allocated: the meal day, the cook's kitchen, the delivery address and handover instruction (from M2, including a redirect), and the lunch deadline. No task exists for an Unfulfilled or Removed meal. | REQ-008, AC-010, AC-028 | Proposed | AC-M5-01 |
| M5-FR-02 | A cook marks each meal "ready" in the cook app; M5 records the meal and the time of the mark. Riders and operations can read it. A missing mark never blocks pickup. | BR-017, AC-025, AC-027 | Proposed (steps and who marks in bulk: OQ-077) | AC-M5-02 |
| M5-FR-03 | Every delivery task has one assigned rider before pickup. Operations assigns each task to a rider. M5 groups unassigned tasks by kitchen and by the customer's delivery area and suggests the groups; an operations user confirms or changes each. A run is one rider's list for the day; there is no fixed rider capacity. Tasks still unassigned at a set time before pickup raise an alert to operations. | AC-028, REQ-015, DEC-027 | Proposed (working assumption, DEC-027; number of riders, standby cover and the time to assign by open: OQ-071) | AC-M5-03 |
| M5-FR-04 | A rider marks a meal picked up at the kitchen; M5 records the time. | AC-028, BR-016 | Proposed | AC-028, AC-M5-04 |
| M5-FR-05 | A rider marks a meal delivered, or handed over at reception when direct delivery is not possible; M5 records which and the time. | REQ-024, AC-006, AC-029, EC-005 | Proposed | AC-006, AC-029, AC-M5-05 |
| M5-FR-06 | A rider sees her assigned tasks, in order: the pickup kitchen and cook name, the customer's display name, the delivery address, the handover instruction, and a way to reach the customer, without showing the number if possible. Not allergies or payment data. | REQ-008, DEC-019 | Proposed (order and the contact method: OQ-071) | AC-M5-06 |
| M5-FR-07 | A meal delivered after the lunch deadline, or not delivered by it, is flagged late and operations is alerted. | AC-030, REQ-015, AC-014 | Proposed (what counts as late: OQ-036, OQ-040) | AC-030, AC-M5-07 |
| M5-FR-08 | Operations is alerted when a meal is at risk before it is late: no rider assigned, not ready, or not picked up by a time before the lunch deadline. | D-030, REQ-015, AC-014 | Proposed (times and channel: OQ-076, OQ-018) | AC-M5-08 |
| M5-FR-09 | The rider app works with poor or no network: every rider action (pickup, delivered, handed over at reception, could not deliver, box events) works offline. The rider's tasks for the day are saved on her phone when she is connected, and the saved customer details are removed at the end of the day. Each action is saved on the phone first and sent when a connection returns. Each action shows one clear status: "saved on phone", then "received", or "not sent, retrying" if sending keeps failing; the rider can see how many actions are waiting. M5 keeps the phone's time, how far the phone's clock was from the platform's when it was last connected, and the time it received the action. | REQ-010, EC-004, D-022, BR-016, DEC-027 | Proposed (working assumption, DEC-027; which phones riders have, the wait before "not sent": OQ-072) | AC-M5-09 |
| M5-FR-10 | M5 records steel-box events: sent with a meal, collected from the customer, and returned to the kitchen, with who and when. Boxes outstanding can be listed per customer and per cook. | REQ-009, AC-013, EC-006 | Proposed (identification and timing: OQ-073; deposit, penalty, loss: OQ-015) | AC-013, AC-M5-10 |
| M5-FR-11 | When M4 moves a meal to another cook, the task's kitchen changes and the assigned rider is told. If the meal was already picked up, operations is alerted. | M4-FR-07, REQ-023 | Proposed | AC-M5-11 |
| M5-FR-12 | A rider can mark a meal "could not deliver" with a reason from a list. Operations is alerted. What follows is open. | BR-008 (wrong address), EC-005 | Proposed (reasons and consequences: OQ-075) | AC-M5-12 |
| M5-FR-13 | M6, M7 and operations read a delivery record per meal: cook, rider, ready time, pickup time, delivery time, outcome, boxes. Fields follow the M1 role table. Read-only. M7 is told for each meal whether it was received or not. | BR-016, BR-001, REQ-016 | Proposed | AC-M5-13 |
| M5-FR-14 | A rider has a profile linked to her M1 account with a status: invited, active, suspended or left. Only active riders can be assigned. Operations invites a rider, checks her (the way is the client's), records who did it and when, and activates her. Any authorised operations user can suspend a rider at once; the operations lead or an administrator reinstates or removes her; every status change records a reason. Rider pay and engagement are not here (OQ-038, M7). | REQ-001, DEC-019, DEC-023 (same model as cooks), DEC-027, M1-F-016 | Proposed (working assumption, DEC-027; vetting criteria and engagement open: OQ-044, OQ-038) | AC-M5-14 |
| M5-FR-15 | Every change to a task is recorded: who, what, phone time, received time, old and new value. The record cannot be altered. | BR-016, BR-011, M1-FR-010 | Proposed | AC-M5-15 |
| M5-FR-16 | M5 reads any configurable value it needs (lunch deadline, alert times) from M1 and hard-codes none. A value that is "not set" gets no default; operations is alerted. | REQ-027 | Proposed (not yet confirmed parameters: OQ-047) | AC-M5-16 |
| M5-FR-17 | Proof of delivery (for example a photo or a one-time code). | OQ-074 | Held | none yet |
| M5-FR-18 | The customer sees the delivery status, and the rider's live location. | OQ-078 | Held | none yet |
| M5-FR-19 | When M4 allocates a replacement for a wrong meal at the request of M6, M5 creates a delivery task for it, marked replacement and urgent, and operations assigns a rider as for any task. A change after Gate A, from DEC-029. | BR-014, AC-020, DEC-029 | Proposed (working assumption, DEC-029) | AC-M5-18 |

## Parameters M5 may read from M1 (no value is set)
| Parameter | Used for | Source | Value |
|---|---|---|---|
| Lunch delivery deadline | M5-FR-01, M5-FR-07 | REQ-008, OQ-003 | Not set |
| What counts as late (minutes after the deadline) | M5-FR-07 | OQ-036, OQ-040 | Not set |
| Early-warning times (not ready, not picked up) | M5-FR-08 | OQ-076, D-030 | Not set; not yet a confirmed parameter (OQ-047) |
| Largest allowed difference between the phone's clock and the platform's | M5-BR-02 | OQ-072, DEC-027 | Not set; not yet a confirmed parameter (OQ-047) |
| Wait before the app shows "not sent, retrying" | M5-FR-09 | OQ-072, DEC-027 | Not set; not yet a confirmed parameter (OQ-047) |
| Time before pickup by which every task must have a rider | M5-FR-03 | OQ-071, DEC-027 | Not set; not yet a confirmed parameter (OQ-047) |
| Pickup window of each cook (kept in M3's pickup details) | M5-FR-06 | OQ-071, DEC-027 | Not set; the real windows are the client's |
| List of failed-delivery reasons | M5-FR-12 | OQ-075 | Not set; the reasons are the client's |

## Non-functional requirements
| ID | Requirement (measurable where the client gave a number) | Source | Status |
|---|---|---|---|
| M5-NFR-01 | Handles about 2,000 meals a day at launch and the growth to 50 cooks; the number of riders is not known. | REQ-017, DEC-004 | Proposed |
| M5-NFR-02 | No rider action is lost: an action saved on the phone reaches the platform exactly once, even when it is sent twice or late. | REQ-010, D-022 | Proposed |
| M5-NFR-03 | Works at the busy lunch window. The availability figure is not known. | OQ-032 | Proposed (value open) |
| M5-NFR-04 | The rider app is simple to use in a hurry, in poor network and in a basement. Languages and platforms are open. | D-020, OQ-022 | Proposed (open) |
| M5-NFR-05 | A rider sees customer details only for her assigned tasks, and only for the day. No live location is collected unless approved. | DEC-019, REQ-026 | Proposed |
| M5-NFR-06 | Any delivery can be explained later from its record. Retention is not decided. | BR-016, OQ-046 | Proposed (value open) |

## Business rules (module level)
| ID | Rule | Source | Status | Approved by |
|---|---|---|---|---|
| M5-BR-01 | A task exists only for a meal that M4 allocated and M2 still lists. | M4-FR-01, M2-FR-11 | Proposed | |
| M5-BR-02 | The time that counts for "late" is the phone's time when the rider acted, adjusted by how far the phone's clock was from the platform's when it was last connected. The phone's time, that difference and the received time are all kept. A difference larger than an allowed value is flagged to operations. To be reviewed if a rider deduction is introduced (OQ-038). | BR-016, EC-004, DEC-027 | Proposed (working assumption, DEC-027; the allowed difference open: OQ-072) | |
| M5-BR-03 | A meal handed over at reception is recorded as handed over, and counts as received for M7 unless M7 decides otherwise. | AC-006, BR-001 | Proposed (to confirm with M7) | |
| M5-BR-04 | The cook's "ready" mark is evidence; it does not block pickup, and a missing mark does not block a decision on cause. | BR-017, AC-027 | Proposed | |
| M5-BR-05 | M5 records what happened and does not decide who caused it; that is M6 (BR-016). | BR-016, EC-008 | Proposed | |

## Edge cases (module level)
| ID | Situation | Proposed handling | Source | Status |
|---|---|---|---|---|
| M5-EC-01 | An office does not let riders past reception. | The rider marks handed over at reception (M5-FR-05). | EC-005, REQ-024 | Proposed |
| M5-EC-02 | The rider is in a basement with no network. | The action is saved on the phone and sent later; the rider sees "saved on phone" until it is received. | EC-004, D-022 | Proposed (actions open: OQ-072) |
| M5-EC-03 | The rider says the kitchen gave the meal late and the kitchen says the rider came late. | M5 keeps ready, pickup and delivery times; M6 decides. | EC-008, BR-016 | Proposed |
| M5-EC-04 | M4 moves the meal to another cook after a rider is assigned, or after pickup. | Kitchen changes and the rider is told; after pickup operations is alerted. | M5-FR-11 | Proposed |
| M5-EC-05 | A rider is sick or does not turn up. | Her open tasks go back to unassigned and operations is alerted; operations assigns them again (DEC-027). Standby cover is open. | REQ-015, OQ-071, DEC-027 | Proposed (working assumption) |
| M5-EC-06 | The customer is not reachable or the address is wrong. | The rider marks "could not deliver" with a reason (M5-FR-12); the meal's fate and charge are open. | BR-008, OQ-075 | Proposed (open) |
| M5-EC-07 | Steel boxes are not returned. | Events show where each box stopped; deposit and loss rules are M7's (OQ-015). | EC-006, REQ-009 | Proposed |
| M5-EC-08 | The same action arrives twice, or "delivered" arrives before "picked up". | Applied once; order problems are flagged for operations. | M5-NFR-02 | Proposed |
| M5-EC-09 | The rider's phone clock is wrong. | The phone's time is adjusted by the last known clock difference; all times are kept; a large difference is flagged (M5-BR-02, DEC-027). The allowed difference is open. | OQ-072, DEC-027 | Proposed |
| M5-EC-10 | A redirect changes the address after a rider is assigned (before the cutoff). | The task address updates and the rider is told. | AC-010 | Proposed |
| M5-EC-11 | The cook marks ready after the rider has picked up. | The mark is recorded with its time; pickup was not blocked (M5-BR-04). | BR-017 | Proposed |
| M5-EC-12 | A meal is Unfulfilled or Removed after its task exists. | The task is cancelled and the rider told. | M4-FR-08, M4-FR-09 | Proposed |
| M5-EC-13 | The customer says the meal never came but the rider marked it delivered. | The remedy follows BR-014; the records help decide the cause (M6). | BR-014, BR-016 | Proposed |

## Handed over to other modules (not specified here)
- **M2:** address, handover instruction and redirects per meal day; the customer's contact details for the rider.
- **M3:** the cook's kitchen and pickup details.
- **M4:** the allocation, and events when a meal moves or is unfulfilled.
- **M6:** the delivery record, late flags and failed deliveries, as evidence for the decision on cause and for compensation cases.
- **M7:** received and not-received meals; box rules, rider pay and deductions.
- **M8:** alerts to operations; notices to riders and cooks.

## DEC-035 working assumptions (added 2026-12-21)

Working assumptions from DEC-035, DEC-036 and DEC-037, not approved business rules. Values stay `[parameter]`.

| ID | Requirement | Source | Status | Acceptance |
|---|---|---|---|---|
| M5-FR-20 | A failed delivery is recorded with a reason from a fixed list (customer unreachable, wrong address, office closed, refused). The meal is held for a same-day redelivery attempt and then returned. M5 records only; whether the customer is charged is not decided here. By BR-001 the customer pays only for meals received. | EC-005, BR-001, BR-008, OQ-075 | Working assumption (DEC-035). Charging for a customer-caused failure is a project-owner decision and conflicts with BR-001 unless approved. | AC-M5-19 |
| M5-FR-21 | The rider's mark (delivered, or handed over at reception) is the proof of delivery. A handover at reception also carries a photo. | REQ-024, OQ-074 | Working assumption (DEC-035) | AC-M5-20 |
| M5-FR-22 | Steel boxes are counted per cook and per customer. A box is collected with the next meal. A customer can hold at most `[parameter]` boxes. A code label per box is added only if losses stay high; it is not built now. The deposit and the loss rule stay open (OQ-015). | REQ-009, EC-006, OQ-073 | Working assumption (DEC-035) | AC-M5-21 |
| M5-FR-23 | A meal is late when it is more than `[parameter]` minutes after the lunch deadline. An early warning is raised `[parameter]` before pickup. M5 sends the event to M6, which owns the alert and its state; M8 delivers the message. | REQ-015, OQ-036, OQ-076, M8-BR-03 | Working assumption (DEC-035) | AC-M5-22 |
| M5-FR-24 | For each delivery M5 keeps the task, its times and its outcome so that any later rider pay model can be calculated from it. M5 does not calculate or pay rider pay in the first release. | BR-008, OQ-038, DEC-036 | Working assumption (DEC-036). The engagement model and pay are a project-owner decision. | AC-M5-23 |
| M5-FR-25 | Live rider location and customer-facing delivery status beyond "delivered" or "handed over at reception". | OQ-078 | Held (deferred) | none |
