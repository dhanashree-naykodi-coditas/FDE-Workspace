# M6 Operations: Tests

Status: Draft · Last updated: 2026-12-21 · Owner of facts: test cases and results

Test cases only; nothing is run (no code exists). Values such as the window, the late credit and the contest period are not set, so each test uses a **test value** that stands in for the client's value and is not a business value. "Held" means the test waits for an open question. Results column stays empty until implementation.

| ID | Type | Scenario | Expected result | Traces to | Result |
|---|---|---|---|---|---|
| TC-M6-01 | Integration | Events from M4 and M5 arrive for the same meal; the same event arrives twice. | One alert per cause, grouped by meal; the repeat is counted, not listed again. | AC-M6-01, M6-EC-12 | |
| TC-M6-02 | Integration (M8 mock) | A delay, a missing meal, a cook unavailable and a delivery issue; an alert left open past the test time. | An alert for each before any customer report; another alert for the one left open. | AC-M6-02, AC-014 | |
| TC-M6-03 | API | A customer reports a delivered meal day within the test window. | A case holding the report, its time, the delivery record and the allocation. | AC-M6-03 | |
| TC-M6-04 | API | Not delivered, within the window. | Accepted automatically; not charged; credited; M7 told once; customer told. | AC-M6-04, AC-019 | |
| TC-M6-05 | API | Late, within the window, with the test credit. | Credit of the test amount to the advance balance; no cash payout. | AC-M6-04, AC-021 | |
| TC-M6-06 | Integration (M4, M5 mocks) | Wrong meal with a photo, reported before the test replacement limit; the same after it; the same for an allergy meal. | Before: M4 asked for a replacement, M5 creates an urgent task, charged once; after: not charged and the customer told; allergy meal only to a matching cook. | AC-M6-04, AC-M6-16, AC-020 | |
| TC-M6-26 | Integration (M4 mock) | M4 answers "none found" for a replacement. | The meal is not charged automatically and the customer is told; operations is alerted. | AC-M6-16 | |
| TC-M6-07 | API | A meal both wrong and late. | Only the larger of the two remedies. | AC-M6-04, AC-021 | |
| TC-M6-08 | API | The same report sent twice. | One remedy; the second is linked to the first case. | M6-EC-01, M6-NFR-03 | |
| TC-M6-09 | API | Wrong-meal report with no photo; report after the window; an operations user accepts one and refuses the other. | No automatic remedy; accepted gets the remedy; refused is closed with a reason. | AC-M6-05, AC-022 | |
| TC-M6-10 | Integration | An operations user decides a cause when the cook marked "ready"; and when she did not; and tries to decide without a reason. | Cause, one-line reason, frozen evidence and deciding user stored in both cases; the decision without a reason is refused. | AC-M6-06, AC-023, AC-027 | |
| TC-M6-11 | Integration | The cook replies; the rider does not reply. | The cook's reply stored with its time; the decision can still be made. | AC-M6-07 | |
| TC-M6-12 | Integration (M7 mock) | Cause: cook; cause: platform; cause: rider; cause: customer. | M7 told: deduction; platform; platform and rider's fault recorded; no compensation. | AC-M6-08, AC-026, AC-033 | |
| TC-M6-13 | Integration | The cook contests inside the test period; the lead reviews. | Deduction held; the reviewer is not the deciding user; a change is a new entry and the first stays. | AC-M6-09, AC-024, AC-032 | |
| TC-M6-14 | API | A contest after the test period. | Refused; the decision is final. | AC-M6-09, M6-EC-07 | |
| TC-M6-15 | Integration | The only lead decided the case and it is contested; and no other lead exists. | Another lead reviews it; with none, an administrator reviews it; the deciding user is never the reviewer. | M6-BR-04, M6-EC-08, AC-M6-09 | |
| TC-M6-16 | Integration (M2, M7 mocks) | An operations user approves an exception; another is refused. | M2, M7, M4 and M5 told once and the customer told; the refused one changes nothing and stores the reason. | AC-M6-10, AC-018 | |
| TC-M6-17 | Integration | The exception arrives after the meal was picked up. | Refused if already delivered; otherwise M4 and M5 are told. Held until M2 and M5 define it. | M6-EC-09 | Held |
| TC-M6-18 | Integration | An allergy wrong meal. | Urgent alert; the cook's incident count rises; the money case also runs. | AC-M6-11, DEC-021 | |
| TC-M6-19 | API | Edit a decision; delete an alert note. | A decision is never edited, a change adds a new entry; every change shows who, what, when, old, new. | AC-M6-12 | |
| TC-M6-20 | Security | Each role opens a case; an operations user opens a customer's data. | Each sees only its allowed fields; M1 records the operations view. | AC-M6-13 | |
| TC-M6-21 | API | A parameter is "not set". | No default is used; operations is alerted. | AC-M6-14 | |
| TC-M6-22 | Integration | A case and a contest each wait past the test time. | An alert is raised for each. | AC-M6-15 | |
| TC-M6-23 | Integration (M7 mock) | The cause cannot be decided from the evidence. | Recorded as "undecided"; M7 told the platform bears the cost; the customer is unaffected; the case is on the lead's weekly list. | AC-M6-06, M6-EC-04, M6-DEC-009 | |
| TC-M6-24 | Integration | A parameter changes while cases are open. | Not defined whether old or new value applies. Held until OQ-045. | M6-EC-10 | Held |
| TC-M6-25 | Failure | M7 or M8 cannot receive a message. | Retried; the case or alert shows "not delivered"; no remedy is applied twice. | M6-NFR-03, design | |

## DEC-035 working assumptions: tests (added 2026-12-21)

| ID | Type | Steps | Expected | Covers | Result |
|---|---|---|---|---|---|
| TC-M6-27 | Unit and API | Approve with and without a reason, at and below the limit, and on a request the same user entered. | Each rule enforced as in AC-M6-17. | AC-M6-17 | |
| TC-M6-28 | Unit | Push a customer past the monthly total. | Flag raised; no remedy refused. | AC-M6-18 | |
| TC-M6-29 | Integration (M8 mock) | Leave an alert unacknowledged; read the daily view. | Moves to the lead; state only in M6; view correct. | AC-M6-19 | |
| TC-M6-30 | Integration | Reply late; contest a decision by the deciding user. | Reply marked late; same-user review refused. | AC-M6-20 | |
| TC-M6-31 | Unit | Submit wrong-meal and late reports with and without photos. | Wrong-meal without photo not paid automatically; late without photo accepted. | AC-M6-21 | |
