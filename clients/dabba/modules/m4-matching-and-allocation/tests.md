# M4 Matching and Allocation: Tests

Status: Draft · Last updated: 2026-12-21 · Owner of facts: test scenarios and results

Scenarios and expected results are written before anything is built. No test has been run. Values are invented test values, not the client's.

| TC id | Level | Scenario | Expected result | Covers | Last result |
|---|---|---|---|---|---|
| TC-M4-01 | Integration (M2, M3 mocks) | A meal day whose subscribed cook is active, available and under capacity; a non-working day. | Allocated to the subscribed cook; nothing allocated on the non-working day. | AC-M4-01 | |
| TC-M4-02 | API (boundary) | A cook with capacity N: allocate meals 1 to N, then N+1. | N succeed; N+1 refused; load stays N. | AC-001, AC-M4-02 | |
| TC-M4-03 | Concurrency | Two requests for the last free place at the same moment; also three requests for two places. | Exactly one (and exactly two) succeed; the load never passes the capacity. | AC-M4-02, M4-NFR-02 | |
| TC-M4-04 | API | A cook who is suspended, left, unavailable that day, or has no capacity set. | No allocation to her in any case. | AC-M4-03, M4-EC-05 | |
| TC-M4-05 | API | Reserve room for a 20-day plan when she has room for all days; when one day is full; let a hold time out (test value). | Held; refused naming the day; room free again after the hold ends. | AC-M4-04 | |
| TC-M4-06 | API | Suggest cooks for a Jain customer, a peanut-allergic customer whose cook's menu has peanut that day, and a customer with no restriction; one cook whose areas do not include the customer's area. | Only Jain-declaring cooks with room and a matching area for the first, most free capacity first; the peanut cook is left out; the unrestricted customer gets every cook who passes the other filters. | AC-011, AC-M4-05 | |
| TC-M4-07 | API | Suggest cooks where none qualifies. | Empty list; no error. | M4-EC-12 | |
| TC-M4-08 | Integration | A cook marks tomorrow unavailable; another cook has room. | Meals move to the eligible cook within her capacity; customer notified once; new cook told; M5 shows the new cook; record keeps the old cook. | AC-005, AC-M4-06 | |
| TC-M4-09 | Integration | A Jain customer's cook is unavailable; one cook declares Jain, another does not; a third declares Jain but has peanut on the menu for a peanut-allergic customer. | Only the matching cook is chosen; never the others. | M4-BR-03, M4-EC-06 | |
| TC-M4-10 | Concurrency | Two cooks become unavailable at once; one other cook has three free places for five meals. | Three meals moved; two Unfulfilled; the third cook never passes capacity. | M4-EC-02, M4-NFR-02 | |
| TC-M4-11 | Integration (M6, M7, M8 mocks) | No cook passes the filters. | Meal Unfulfilled; M7 told not to charge; M6 told for the credit; M8 notifies the customer; operations alert raised. | AC-M4-07, AC-014 | |
| TC-M4-12 | Integration | A meal is skipped; also an approved exception; then a reassignment runs. | Allocation removed; the place is free; the removed meal is never allocated again. | AC-009, AC-M4-08, M4-EC-04 | |
| TC-M4-13 | Integration | A cook with 20 future meal days is suspended; another with 10 leaves. | All future meal days re-allocated or Unfulfilled in date order; customers told. | AC-M4-15, M4-EC-01 | |
| TC-M4-14 | Integration | The replacement cook then becomes unavailable. | The meal is moved again by the same rules until the latest time; no meal ends with an ineligible cook. | M4-EC-03, AC-M4-16 | |
| TC-M4-15 | API (permission) | A cook opens her day; another cook, a customer and a rider try the same. | Her own meals and dietary information only, without customer phone or address; the others refused. | AC-004, AC-M4-09 | |
| TC-M4-16 | API (permission) | M5, M7, M6, an operations user and a customer read the allocation of a day. | Each gets only the fields its role allows; the customer is refused; no edit is possible. | AC-M4-10 | |
| TC-M4-17 | API | Make allocation decisions of each kind; try to edit or delete the records. | Records show meal day, cook, previous cook, rule, values, who or what and when; edit and delete refused. | AC-M4-11 | |
| TC-M4-18 | Integration (M1) | The latest-time-to-try value is "not set"; then set; then changed. | No default is used and operations is alerted when it is unset; the set and changed values apply from their start date. | AC-M4-12 | |
| TC-M4-19 | Integration | The same M2 and M3 events twice; two events in the wrong order. | Same allocations as one event in the right order. | AC-M4-13 | |
| TC-M4-20 | Failure | M1 or M3 cannot answer during a replacement; M8 cannot deliver a notice. | No allocation on stale data; "cannot process now" and an operations alert; the notice is retried and the allocation stands. | design: Key flows | |
| TC-M4-21 | API | A cook lowers her capacity below the meals allocated for a day. | Behaviour per OQ-067. Held. | AC-M4-14, M4-EC-08 | |
| TC-M4-22 | API | Three eligible cooks with different area matches, free capacity and replacement counts; one more who has not accepted replacement meals; the chosen cook becomes unavailable before and after the test latest time. | Order: area match, then free capacity, then fewest replacements; the non-accepting cook never used; before the time the meal moves again, after it the meal is Unfulfilled. | M4-FR-06, M4-BR-05, AC-M4-16 | |
| TC-M4-26 | API | A redirect to an address outside the cook's areas. | Not refused; M5 gets the new address; operations alerted. | M4-FR-19, AC-M4-17 | |
| TC-M4-27 | Integration (M6, M5 mocks) | M6 asks for a replacement for a wrong meal; a second request finds no eligible cook; a third is an allergy meal with one matching cook. | First: allocated within capacity, M5 told, M6 answered; second: "none found" answered; third: only the matching cook is used. | AC-M4-18, M4-FR-20 | |
| TC-M4-23 | API | A meal added after the cook started cooking or the rider picked up. | Per OQ-069. Held. | M4-EC-09 | |
| TC-M4-24 | API | Ratings influence the order of suggestions; manual allocation by operations. | Per OQ-013 and OQ-070. Held. | M4-FR-16, M4-FR-17 | |
| TC-M4-25 | Performance | 2,000 meals and 50 cooks; one cook with 130 meals becomes unavailable. | The re-allocation finishes in time for lunch; the figure is not known (OQ-065, OQ-032). | M4-NFR-01, M4-NFR-03, M4-NFR-04 | |

## Test data
Invented cooks, customers, diets, menus and capacities. No real personal data.

## Results log
| Date | Scope | Result | Notes |
|---|---|---|---|
| | | | No tests run yet. |

## DEC-035 working assumptions: tests (added 2026-12-21)

| ID | Type | Steps | Expected | Covers | Result |
|---|---|---|---|---|---|
| TC-M4-28 | Unit | Allocate beyond a day's declared capacity; reduce total capacity below demand. | Refused; shortfall alert. | AC-M4-19 | |
| TC-M4-29 | Integration | Hold room for a payment; check capacity while held; let the hold time pass; repeat with a failed payment. | Counts against capacity while held; released at expiry and at once on failure. | AC-M4-20 | |
| TC-M4-30 | Integration (M8 mock) | Allocate a replacement cook. | M8 asked to notify the customer; charged once. | AC-M4-21 | |
| TC-M4-31 | Unit | Add a meal after the cutoff and after pickup, directly and through an exception. | Direct add refused; exception accepted. | AC-M4-22 | |
| TC-M4-32 | Unit | Manual allocation to a cook failing each filter in turn, then a valid one. | Each failing case refused with its reason; the valid one recorded as manual. | AC-M4-23 | |
