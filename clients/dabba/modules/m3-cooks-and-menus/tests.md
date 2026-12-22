# M3 Cooks and Menus: Tests

Status: Draft · Last updated: 2026-12-21 · Owner of facts: test scenarios and results

Scenarios and expected results are written before anything is built. No test has been run. Values are invented test values, not the client's.

| TC id | Level | Scenario | Expected result | Covers | Last result |
|---|---|---|---|---|---|
| TC-M3-01 | API | An active cook publishes a menu for a week; a customer views her; view a week with no menu. | Menu shown for the published week; none for the other; earlier menus still readable. | AC-015, AC-M3-02 | |
| TC-M3-02 | API (boundary) | A cook sets capacity N from a start date; read days before, on and after. | Before: previous value or "not set"; on and after: N. | AC-001, AC-M3-03 | |
| TC-M3-03 | Integration (M4 mock) | Capacity N with N meals already allocated; M4 tries one more. | M4 refuses (the check is M4's; M3 supplies N). | AC-001, BR-003 | |
| TC-M3-04 | API | A cook with no capacity set. | Day view returns "not set"; nothing is allocated to her. | AC-M3-03, M3-EC-08 | |
| TC-M3-05 | API | A cook sets price P1, then P2 from a later date; read before and after. | P1 then P2; both readable. No limit is applied to the amount. | AC-016, AC-M3-04 | |
| TC-M3-06 | Integration | A cook marks tomorrow unavailable; call twice. | Day view shows unavailable; M4 and M8 each told once; one change record. | AC-005, AC-M3-05 | |
| TC-M3-07 | API (permission) | Another cook, a customer and a rider try to change a cook's menu, capacity, price, availability and diets. | All refused. | AC-M3-06 | |
| TC-M3-08 | Integration | Operations sets a cook to suspended; she tries to publish; M4 reads her day view for the next days. | Unavailable for every day; her publish is refused; she can read her own data; change recorded. | AC-M3-01, M3-EC-10 | |
| TC-M3-09 | Integration | A cook's account is deactivated in M1. | Treated as left: unavailable for all days. | M3-EC-09, M3-BR-04 | |
| TC-M3-10 | API | A cook declares Jain; M4 asks for suggestions for a Jain customer, and for a cook with no declaration. | Declaring cook included; the other not suggested. M3-FR-06 approved (DEC-023); the diet list is open (OQ-062). | AC-M3-07, M3-BR-05 | |
| TC-M3-11 | API (permission) | A customer views a cook; an operations user views her. | Customer: name, menu, allergens, diet tags and area only (ratings after the ratings decision, M3-FR-23); operations: all. | AC-M3-08 | |
| TC-M3-12 | API | M4 reads the cook-and-day view; try to edit through it. | All fields present; edit refused. | AC-M3-09 | |
| TC-M3-13 | API | Make one change of each kind; try to edit or delete the records. | Records with who, what, when, old and new; edit and delete refused. | AC-M3-10 | |
| TC-M3-14 | Integration (M1) | Change a deadline value in M1; use it after its start date; also "not set". | New value used without change to M3; "not set" gives no default. | AC-M3-11 | |
| TC-M3-15 | Failure | M1 unavailable during a change; an event fails once. | Change refused with "cannot process now"; the event is retried and M4 gets one notice. | design: Key flows | |
| TC-M3-16 | API | Lower capacity below the meals allocated for a day. | Behaviour per OQ-059. Held. | M3-EC-01 | |
| TC-M3-17 | API | Change a menu after publication; a customer with an allergy has that day's meal. | After the change deadline only operations approves, an allergen change gives an urgent notice to that customer, and operations can approve an exception (M3-FR-15, M3-FR-16; same as TC-M3-21 and TC-M3-22). | M3-EC-02 | |
| TC-M3-18 | UI | A cook opens the app for capacity, menu, price and unavailability. | Each is reachable with few steps; to be defined with the client (OQ-064). | M3-NFR-02 | |
| TC-M3-19 | Performance | Load 50 cooks with menus, prices and availability; read day views as M4 would at allocation time. | Within the figures the client gives (not known). | M3-NFR-01, M3-NFR-04 | |

| TC-M3-20 | Integration | Operations invites a cook; try to set her active without a check; record a check; set her active; she publishes. | Refused without a check; after the check she is active with who, when and kind recorded; she can publish. | AC-M3-12, M3-FR-14 | |
| TC-M3-21 | API | Edit a published menu before the test change deadline, then after it; operations approves a change after it with a reason. | Before: saved as a new version. After: the cook's edit refused; operations' approved change saved with a reason; all versions readable. | AC-M3-13, M3-FR-15 | |
| TC-M3-22 | Integration (M8 mock) | Add peanut to one day's menu when a customer with a peanut restriction has that meal and another customer has none. | Urgent notice only to the customer with the restriction; operations can then approve an exception for them. | AC-M3-14, M3-FR-16 | |
| TC-M3-23 | Integration | A cook has not published by the test publication deadline. | Operations alerted; customers see "menu not yet published"; nothing removed. | AC-M3-15, M3-EC-07 | |
| TC-M3-24 | API (permission) | An operations user suspends a cook; the same user tries to reinstate her; the operations lead reinstates her. | Suspension immediate with a reason; the user's reinstatement refused; the lead's succeeds with a reason. | AC-M3-16 | |
| TC-M3-25 | API (permission) | A cook sets "accepts replacement meals" to yes and then no; a customer and a rider try to change it. | Saved with time and recorded; M4's view shows the current value; the others are refused. | AC-M3-17, M3-FR-18 | |
| TC-M3-26 | API (permission) | Operations assigns delivery areas to a cook; the cook tries to assign herself areas. | Saved and recorded; M4's view shows the list; the cook's attempt is refused. | AC-M3-18, M3-FR-19 | |

## Test data
Invented cooks, menus, prices and capacities. No real personal data.

## Results log
| Date | Scope | Result | Notes |
|---|---|---|---|
| | | | No tests run yet. |

## DEC-035 working assumptions: tests (added 2026-12-21)

| ID | Type | Steps | Expected | Covers | Result |
|---|---|---|---|---|---|
| TC-M3-27 | Integration (M4 mock) | Lower weekday capacity below allocated meals, before and after the deadline. | M4 moves the excess and an alert is raised; later change needs approval. | AC-M3-19 | |
| TC-M3-28 | Integration | Report unavailability with a short and a long notice. | Short notice alerts operations; the case is listed. | AC-M3-20 | |
| TC-M3-29 | Unit | Set a price starting before the next period. | Refused or moved; paid customer keeps her period's price. | AC-M3-21 | |
| TC-M3-30 | API | Read a cook's profile as a customer. | Only the permitted fields; no ratings. | AC-M3-22 | |
| TC-M3-31 | Integration | Operations enters a menu and capacity for a cook. | Recorded as operations entry. | AC-M3-23 | |
| TC-M3-32 | UI and unit | Mark one meal of several ready; try to backdate. | Only that meal marked with its own time; backdating refused; no mark-all control. | AC-M3-24 | |

## DEC-044 tests (added 2026-12-22)

| ID | Type | Steps | Expected | Covers | Result |
|---|---|---|---|---|---|
| TC-M3-33 | Integration | Activate a cook with and without the number; mark it invalid; read her public profile. | Refused without it; unavailable when invalid; number shown. | AC-M3-25 | |
