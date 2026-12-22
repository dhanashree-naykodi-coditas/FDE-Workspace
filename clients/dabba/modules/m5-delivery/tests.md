# M5 Delivery: Tests

Status: Draft · Last updated: 2026-12-21 · Owner of facts: test scenarios and results

Scenarios and expected results are written before anything is built. No test has been run. Values are invented test values, not the client's.

| TC id | Level | Scenario | Expected result | Covers | Last result |
|---|---|---|---|---|---|
| TC-M5-01 | Integration (M2, M3, M4 mocks) | Three allocated meals; one Unfulfilled; one redirected to another office. | Two tasks with kitchen, address, instruction and deadline (the redirected one with the new address); none for the Unfulfilled meal. | AC-M5-01, M5-BR-01 | |
| TC-M5-02 | API | A cook marks a meal ready; another meal is not marked; a rider picks up both. | Ready time recorded for the first; both pickups succeed. | AC-025, AC-M5-02, M5-BR-04 | |
| TC-M5-03 | Integration (M8 mock) | Unassigned tasks at three kitchens in two areas; an operations user confirms two groups and changes one; tasks left unassigned when the test assigning time passes; then all assigned. | Groups by kitchen and area; nothing assigned until confirmed; alert listing the unassigned tasks; none when all are assigned. | AC-M5-03 | |
| TC-M5-04 | API (permission) | The assigned rider, another rider and a customer try to mark pickup. | Only the assigned rider succeeds; time recorded; state Picked up. | AC-028, AC-M5-04 | |
| TC-M5-05 | Integration (M7 mock) | A rider marks delivered; another meal handed over at reception. | Outcomes and times recorded; M7 told both meals were received; the reception one recorded as such. | AC-006, AC-029, AC-M5-05, M5-BR-03 | |
| TC-M5-06 | API (permission) | A rider opens her day; another rider, a customer and a cook try the same. | Her own tasks with kitchen, cook name, display name, address, instruction and contact method; no allergies or payment data; the others refused. | AC-M5-06, M5-NFR-05 | |
| TC-M5-07 | Boundary | A meal delivered one minute before, exactly at, and one minute after the test deadline; one never delivered. | Flag only for the late and the undelivered; operations alerted and M6 told once each. What counts as late per OQ-036. | AC-030, AC-M5-07 | |
| TC-M5-08 | Integration (M1 mock) | Early-warning times set: a meal not ready, not picked up; then a value "not set". | Alerts before the deadline; with "not set" no default is used and operations is alerted. | AC-M5-08, AC-M5-16 | |
| TC-M5-09 | UI and API (offline) | The rider records pickup, delivery, handover at reception, could not deliver and a box event with no network, then the connection returns; also sending keeps failing; also the day ends. | Each shows "saved on phone", then "received" once; the platform has each action once with phone time, clock difference and received time; "not sent, retrying" and the waiting count when sending fails; the saved customer details are removed at day end. | EC-004, AC-M5-09 | |
| TC-M5-10 | API | The same action sent twice; "delivered" arrives before "picked up". | Applied once; the order gap flagged for operations. | M5-NFR-02, M5-EC-08 | |
| TC-M5-11 | API | A phone whose clock is five minutes fast (test value) sends a delivery recorded just before the test deadline; another phone with a difference above the test allowed value. | The adjusted phone time is used for "late"; the first is on time; the second is flagged to operations; all three times are kept. | AC-M5-17, M5-BR-02, M5-EC-09 | |
| TC-M5-12 | API | A box sent with a meal, collected, then returned to the kitchen; another never returned. | Each event recorded with who and when; outstanding list shows the unreturned one per customer and per cook. | AC-013, AC-M5-10 | |
| TC-M5-13 | Integration | M4 moves a meal to another cook after the rider is assigned, and another after pickup. | Kitchen changes and the rider is told; after pickup operations is alerted. | AC-M5-11, M5-EC-04 | |
| TC-M5-14 | Integration | A redirect arrives before the cutoff after a rider is assigned. | Task address updates and the rider is told. | AC-010, M5-EC-10 | |
| TC-M5-15 | Integration | A rider marks "could not deliver" with a reason. | Reason and time recorded; operations alerted; M6 told. The meal's fate and charge per OQ-075 (held). | AC-M5-12 | |
| TC-M5-16 | API (permission) | M6, M7, an operations user and a customer read the delivery record. | Each gets only the fields its role allows; the customer is refused; no edit possible. | AC-M5-13 | |
| TC-M5-17 | Integration | A rider is suspended while holding four open tasks; an invited rider is set active without a check and then with one; an operations user (not the lead) tries to reinstate her. | Immediate effect with a reason; the tasks go back to unassigned; operations alerted; she cannot be assigned; activation needs a recorded check; the reinstatement is refused. | AC-M5-14, M5-EC-05 | |
| TC-M5-18 | API | Make changes of each kind; try to edit or delete the records. | Records with who, what, both times, old and new value; edit and delete refused. | AC-M5-15 | |
| TC-M5-19 | Integration | A meal becomes Unfulfilled or Removed after its task exists. | Task cancelled and the rider told. | M5-EC-12 | |
| TC-M5-20 | API | The rider says the kitchen was late and the kitchen says the rider was late. | Ready, pickup and delivery times are readable by M6 together; M5 decides nothing. | EC-008, M5-BR-05 | |
| TC-M5-21 | API | The customer says not delivered but the rider marked delivered. | Both facts and times kept; the remedy follows BR-014 (M6, M7). | M5-EC-13 | |
| TC-M5-22 | Failure | M1 cannot answer; M7 or M6 cannot receive an event. | The rider keeps working on the phone and actions are held; events are retried; records stand. | design: Key flows | |
| TC-M5-23 | API | Proof of delivery (photo or code). | Per OQ-074. Held. | M5-FR-17 | |
| TC-M5-24 | UI | The customer sees the delivery status; the rider's live location. | Per OQ-078. Held. | M5-FR-18 | |
| TC-M5-25 | Integration | A box is lost; a failed delivery is charged or not. | Per OQ-015 and OQ-075. Held. | M5-EC-06, M5-EC-07 | |
| TC-M5-26 | Performance | 2,000 tasks in the lunch window; a burst of saved actions arriving together after riders leave a basement. | Every action applied once within the client's figures (not known; OQ-032, OQ-072). | M5-NFR-01, M5-NFR-02, M5-NFR-03 | |
| TC-M5-27 | Integration (M4 mock) | A replacement allocation arrives for a wrong meal; the same message arrives twice. | One urgent replacement task, first in the list; no second task. | AC-M5-18, M5-FR-19 | |

## Test data
Invented cooks, riders, customers, addresses and times. No real personal data.

## Results log
| Date | Scope | Result | Notes |
|---|---|---|---|
| | | | No tests run yet. |

## DEC-035 working assumptions: tests (added 2026-12-21)

| ID | Type | Steps | Expected | Covers | Result |
|---|---|---|---|---|---|
| TC-M5-28 | Integration | Fail a delivery with each listed reason. | Recorded with time; held, then returned; no charge made by M5. | AC-M5-19 | |
| TC-M5-29 | UI and unit | Hand over at reception with and without a photo. | Without a photo not accepted. | AC-M5-20 | |
| TC-M5-30 | Unit | Add boxes up to and past the limit; return one. | Alert past the limit; count falls on return. | AC-M5-21 | |
| TC-M5-31 | Integration (M6 mock) | Let a meal pass the late time and the early-warning time. | M6 gets both events; M5 keeps no alert state. | AC-M5-22 | |
| TC-M5-32 | Unit | Complete and fail deliveries; read the record. | Task, times and outcome readable; no pay figure. | AC-M5-23 | |
