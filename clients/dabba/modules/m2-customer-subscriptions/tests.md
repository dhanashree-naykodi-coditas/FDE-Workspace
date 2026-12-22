# M2 Customer Subscriptions: Tests

Status: Draft · Last updated: 2026-12-21 · Owner of facts: test scenarios and results

Scenarios and expected results are written before anything is built. No test has been run. Cutoff values in tests are invented test values and are not the client's values.

| TC id | Level | Scenario | Expected result | Covers | Last result |
|---|---|---|---|---|---|
| TC-M2-01 | Integration (M7 mock) | Create a subscription; check meal days; M7 confirms the advance; check again. | No meal days before confirmation; after it the subscription is active with meal days for the working days. | AC-M2-01 | |
| TC-M2-02 | API | Skip a day one minute before the test cutoff. | Day skipped; the day leaves the meal list; one notice to M7; request record with time, cutoff and outcome. | AC-002, AC-M2-02 | |
| TC-M2-03 | API | Skip a day one minute after the test cutoff. | Not accepted; day stays scheduled and is in the meal list; customer told it will be delivered. | AC-017, AC-M2-13 | |
| TC-M2-04 | API (boundary) | Skip exactly at the cutoff instant. | Not accepted. | AC-M2-13, M2-EC-01 | |
| TC-M2-05 | API | Send the same skip twice (same request key). | One skip, one notice to M7, second reply says already recorded. | AC-M2-03, M2-EC-02 | |
| TC-M2-06 | API | Pause for five days where only the first day is past its cutoff. | First day scheduled and delivered; four days paused; customer sees which. | AC-009, AC-M2-04, M2-EC-03 | |
| TC-M2-07 | Integration | A pause ends; read the meal days after the end day. | Scheduled again. Held until OQ-051 confirms automatic resume. | AC-M2-05 | |
| TC-M2-08 | API | Redirect a day to another address; read the meal list for that day and the next. | New address that day; usual address next day. | AC-010, AC-M2-06 | |
| TC-M2-09 | API (conflict) | Redirect a day already skipped; skip a day already paused. | Refused or no change with a clear message. | M2-EC-04 | |
| TC-M2-10 | Integration (M6 mock) | After the cutoff, M6 applies an approved exception; call it twice. | Day skipped by exception once; leaves the meal list; one notice to M7; customer not charged (in M7). | AC-018, AC-M2-07 | |
| TC-M2-11 | API (permission) | A caller other than M6 calls ApplyApprovedException; a caller other than M7 calls AdvanceConfirmed. | Both refused. | AC-M2-07, AC-M2-01 | |
| TC-M2-12 | API | Read the meal list for a day after its cutoff with skipped, paused, redirected, exception and scheduled days. | Only scheduled and redirected meals, with cook, address and dietary information. A new skip for that day is not accepted. | AC-M2-08 | |
| TC-M2-13 | API (permission) | Customer A reads customer B's subscription; a rider asks for the meal list's dietary information. | Both denied for the fields not allowed (M1 role table). | AC-M2-09, AC-M2-12, AC-M1-04 | |
| TC-M2-14 | API | Save allergies and an address; read them as the assigned cook and as an unrelated cook. | Saved with the time; assigned cook sees the allergy only; unrelated cook sees nothing. | AC-004, AC-M2-09 | |
| TC-M2-15 | Integration (M1) | Change the cutoff in M1 with a future date; request before and after that date. | Old cutoff before the date, new after, no change to M2. | AC-M2-10, M2-BR-03 | |
| TC-M2-16 | Failure | The cutoff is "not set"; M1 unavailable. | Request not decided, no default, customer told it cannot be processed now, operations alerted (to confirm). Nothing recorded as accepted. | AC-M2-10, M2-EC-08 | |
| TC-M2-17 | Failure | The event to M7 fails once, then succeeds. | Retried; M7 receives one adjustment. | AC-M2-11 | |
| TC-M2-18 | UI | Open the request screen. | The cutoff is shown for each selectable day; only the customer's own subscription appears. | AC-M2-12, M2-NFR-06 | |
| TC-M2-19 | Performance | Submit requests for the launch population together around the cutoff. | No lost or duplicated requests; stays within the figures the client gives (not known). | M2-NFR-01, M2-NFR-03 | |
| TC-M2-20 | API | Try to edit or delete a recorded request. | Refused. | AC-M2-02, M2-NFR-04 | |
| TC-M2-21 | Regression (held) | Trial second start with the same phone or email (M1 identity). | Refused. Held until OQ-007 and OQ-055. | AC-003, EC-007 | |
| TC-M2-22 | API (boundary) | Cutoff set to a test time T, N days before. Submit skip, pause and redirect just before and just after T for one meal day, for two cooks. | Accepted before, not accepted at or after; identical for all three types and both cooks. | AC-M2-14, M2-BR-06 | |
| TC-M2-23 | API | Customer asks to change cook mid-period and at period start; operations moves a customer; a move to a cook with a different price or menu without confirmation. | Customer change applies from the next period; operations move applies when set; the different-price move is refused until confirmed. | AC-M2-15 | |
| TC-M2-24 | Integration (M7 mock) | A period ends without the next advance; then with it. | No meal days after the period; with the next advance the next period's meal days exist. | AC-M2-16 | |

## Test data
Invented customers, cooks, addresses and subscriptions. Invented cutoff and working-day values. No real personal data.

## Results log
| Date | Scope | Result | Notes |
|---|---|---|---|
| | | | No tests run yet. |

## DEC-035 working assumptions: tests (added 2026-12-21)

| ID | Type | Steps | Expected | Covers | Result |
|---|---|---|---|---|---|
| TC-M2-25 | Integration | Create, end and extend a pause; try one longer than the limit. | Adjusted by REQ-025; the long one is refused. | AC-M2-17 | |
| TC-M2-26 | Integration | Redirect a range of days with one day past its cutoff and one outside the cook's areas. | Past-cutoff day refused; outside-area day accepted with an alert. | AC-M2-18 | |
| TC-M2-27 | Integration | Change a diet before and after a cutoff; with an allocated meal. | Applies from the next open day; allocated meal goes to operations. | AC-M2-19 | |
| TC-M2-28 | Unit and API | Shared subscription: payer, named member and outsider request a skip. | Payer and named member accepted; outsider refused. | AC-M2-20 | |
| TC-M2-29 | Unit | Start a trial with and without verification, and a second time. | Without verification refused; repeat refused. | AC-M2-21 | |
| TC-M2-30 | Integration | Operations enters a skip before and after the cutoff for a customer. | Before: accepted with message time recorded; after: not accepted. | AC-M2-22 | |
| TC-M2-31 | Unit | Open a report with too many photos. | Extra photos refused. | AC-M2-23 | |
| TC-M2-32 | Unit | Subscribe with a start date before and after the cutoff of that day. | Before-cutoff start kept; after-cutoff start moved to the next open day with a notice. | AC-M2-24 | |
| TC-M2-33 | Integration (M7 mock) | Send PaymentProblem twice, then AdvanceConfirmed. | Problem shown once; no new meal day past the paid period; cleared after the advance. | AC-M2-25 | |
| TC-M2-34 | Integration (M4 and M7 mocks) | Subscribe with room, without room on one day, with no payment, and cancel. | Hold, refusal naming the day, release; repeat with the same key changes nothing. | AC-M2-26 | |
| TC-M2-35 | Integration (M8 mock) | Submit a skip before the cutoff and one after. | One notice request for each outcome, with action keys. | AC-M2-27 | |
