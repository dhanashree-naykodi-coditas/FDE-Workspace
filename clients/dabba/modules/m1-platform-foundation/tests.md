# M1 Platform Foundation: Tests

Status: Draft · Last updated: 2026-12-20 · Owner of facts: test scenarios and results

Scenarios and expected results are written before anything is built. No test has been run (no implementation exists). "Last result" stays empty until Gate C. Levels use the checklist terms; the tooling is not decided.

| TC id | Level | Scenario | Expected result | Covers | Last result |
|---|---|---|---|---|---|
| TC-M1-01 | API | Customer, cook and rider each request the operations/admin interface and one of its actions. | All refused. | AC-M1-01, AC-012, M1-EC-08 | |
| TC-M1-02 | API | An operations user requests the operations/admin interface. | Allowed. | AC-M1-01, AC-007 | |
| TC-M1-03 | API (permission) | Operations user requests customer and cook information. Then each other role requests the same. | Operations allowed; every other role denied (apart from the confirmed exceptions). | AC-007 | |
| TC-M1-04 | API (permission) | A request with no matching permission rule. | Denied; the reply does not reveal whether the person or record exists (compare with a non-existing record). | AC-M1-02, M1-EC-08 | |
| TC-M1-05 | API | A cook asks for the allergies of a customer whose meal she prepares, then for the same customer's phone number and address, then for an unrelated customer. | Allergies shown; phone and address denied; unrelated customer denied. Fields are a working assumption (DEC-019) until the client confirms (OQ-042). | AC-M1-03, AC-004 | |
| TC-M1-06 | API (permission) | Customer A asks for customer B's data; cook A for cook B; rider A for rider B. | All denied. | AC-M1-04 | |
| TC-M1-07 | Integration | Assign the operations role, send a request; remove it, send a request. Remove the role during a session. | Allowed after assigning; denied at the next request after removing. | AC-M1-05, M1-EC-06 | |
| TC-M1-08 | Failure | The access decision cannot determine the user's role. | Request denied (fail closed). | M1-NFR-01 | |
| TC-M1-09 | Unit/API | Parameter has value A until D and B from D. Read at D minus a moment, at D, and at a later time. | A, B, B. | AC-M1-06 | |
| TC-M1-10 | API | Change a role and a parameter value. | A record with who, what, when, old and new value exists. Trying to edit or delete the record fails. | AC-M1-07, M1-NFR-05 | |
| TC-M1-11 | API (permission) | A user without change authority sets a parameter value. | Refused; value unchanged; the attempt is recorded (TC-M1-22). Administrators per DEC-019. | AC-M1-08 | |
| TC-M1-12 | API | Assign the lead role to two users, then ask for holders of the lead role. Try to remove the last lead. | Exactly those two returned. Removing the last lead is refused (Proposed behaviour). | AC-M1-09, M1-EC-05 | |
| TC-M1-13 | Integration (cross-module) | Change the cutoff value with a future start date; run a skip request in M2 before and after that date. | M2 uses the old value, then the new value, without any change to M2. Held until M2's spec exists. | AC-M1-10, M1-BR-02 | |
| TC-M1-14 | API | Create a second customer account with a phone number, then with an email, already in use. | Both refused. Held until OQ-007 and OQ-044 are answered. | AC-M1-11, M1-EC-03 | |
| TC-M1-15 | API | Read a parameter that has no value, and an unknown parameter name. | "Not set" with no default; error for the unknown name. | AC-M1-12, M1-EC-01, W5 | |
| TC-M1-16 | API | Save a value of the wrong kind (text for a time of day). | Refused; the earlier value is unchanged. | W4 | |
| TC-M1-17 | API | Send the same AssignRole, ProposeParameterValue and ApproveParameterValue request twice. | No duplicate role or value row. | design idempotency | |
| TC-M1-18 | API | A user with two roles (if OQ-043 allows it) uses each interface. | Each interface is allowed. Held until OQ-043 is answered. | M1-EC-02 | |
| TC-M1-20 | API (permission) | An administrator proposes a money-related value; check it is not in effect; a different authorised person approves it; check it takes effect from its start date. | Not in effect until approved; then in effect. | AC-M1-13 | |
| TC-M1-21 | API (permission) | The proposer tries to approve their own change; a user tries to assign a role to themselves. | Both refused. | AC-M1-14 | |
| TC-M1-22 | API | A refused change attempt, and an operations user opening a customer record. | Two records exist with who, record and time, and no personal data content. | AC-M1-15 | |
| TC-M1-23 | API | A person tries to self-register as cook, rider and operations user; an authorised person creates each. | Self-registration refused; authorised creation succeeds. | AC-M1-16 | |
| TC-M1-24 | API | An operations user signs in with and without the second step; the session sits idle. | Without the second step refused; idle session ends. Idle time set at design. | AC-M1-17 | |
| TC-M1-25 | API | Repeated code requests and failed sign-ins up to the limit; an administrator deactivates an account in use. | Further attempts blocked for a time; deactivated account denied at the next request. | AC-M1-18, M1-EC-06 | |
| TC-M1-26 | API (permission) | M8 calls GetContactDetails for an account; another module and an operations user try the same call; an account has no phone. | M8 gets phone, email and language only; the others are refused and the refusal is recorded; the missing detail is reported as missing. | AC-M1-19, M1-FR-016 | |
| TC-M1-19 | Performance | Load 2,000 customer accounts, 15 cooks and sample riders and operations users; run access checks and parameter reads in the lunch-hour pattern. | Stays within the availability and response figures once the client gives them (OQ-032). | M1-NFR-02, M1-NFR-03 | |

## Test data
Invented accounts only (for example "Customer A", "Cook B", phone numbers and emails made up for the test). No real personal data. Parameter values used in tests are test values and must not be copied into real configuration.

## Results log
| Date | Scope | Result | Notes |
|---|---|---|---|
| | | | No tests run yet. |

## DEC-035 working assumptions: tests (added 2026-12-21)

| ID | Type | Steps | Expected | Covers | Result |
|---|---|---|---|---|---|
| TC-M1-27 | Unit and API | Give a user two roles; try to approve her own money change and to give herself a role. | Both refused, recorded. | AC-M1-20 | |
| TC-M1-28 | Integration | Change a parameter; process an older and a newer booking. | Old booking keeps the old value, the new one the new value; history shows both. | AC-M1-21 | |
| TC-M1-29 | Integration | Close an account before and after the retention period. | Records kept before; anonymised after. | AC-M1-22 | |
| TC-M1-30 | Unit | Read an unset parameter. | No default; an alert to operations. | AC-M1-23 | |
| TC-M1-31 | Integration | Send one event twice, and two events in reverse order, to a receiver mock. | The repeat is ignored; the final state is the same. | AC-M1-24 | |
| TC-M1-32 | Integration | Give and withdraw consent. | Version and time recorded; processing stops. | AC-M1-25 | |
| TC-M1-33 | Integration (M8 mock) | Record a breach for two accounts. | Administrators alerted; two essential notices requested. | AC-M1-26 | |
