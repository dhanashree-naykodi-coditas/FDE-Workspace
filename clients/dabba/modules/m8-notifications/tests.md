# M8 Notifications: Tests

Status: Draft · Last updated: 2026-12-21 · Owner of facts: test cases and results

Test cases only; nothing is run (no code exists). Channels, times, limits and languages are not set, so each test uses a **test value** that stands in for the client's value and is not a business value. "Held" means the test waits for an open question. The results column stays empty until implementation.

| ID | Type | Scenario | Expected result | Traces to | Result |
|---|---|---|---|---|---|
| TC-M8-01 | API | A module sends a request; the same action key is sent again; a non-module caller sends one. | First accepted; second is a duplicate with the first result and sends nothing; the third is refused. | AC-M8-01, M8-EC-03 | |
| TC-M8-02 | Integration (M1 mock) | Requests for an account, a list and a role (operations users). | Each recipient found with contact and language from M1; the sender never sees the contact details. | AC-M8-02 | |
| TC-M8-03 | Integration | A channel is "not set" for an audience and type. | No default is used; the notice waits; operations is alerted. | AC-M8-03, AC-M8-13 | |
| TC-M8-04 | Integration (channel mock) | A send succeeds; a send fails; a send fails then succeeds on retry; an urgent send fails on the main channel. | States recorded for each; retries up to the test limit; the urgent notice goes by the second channel. | AC-M8-04 | |
| TC-M8-05 | Integration (M4 mock) | M4 reports a cook unavailable and three meals moved for two customers; the request arrives twice. | Each of the two customers is notified once with the day and the new cook; the repeat sends nothing; "no cook found" is notified when M4 says so. | AC-M8-05, AC-005 | |
| TC-M8-06 | Integration (M4, M5, M6 mocks) | A delay, a missing meal, a cook unavailable and a delivery issue. | The operations role receives a message for each; M6 keeps the alert state. | AC-M8-06, AC-014 | |
| TC-M8-07 | Integration | An urgent allergen change for a customer with a restriction: delivered and confirmed within the test time; delivered but not confirmed; not delivered. And a safety incident raised by M6. | Sent at once on two channels with a request to confirm; an unconfirmed or undelivered notice counts as not delivered and operations is told at the test time before the meal; a safety incident reaches operations on two channels until an operations user acknowledges it in M6. | AC-M8-07, M8-EC-06 | |
| TC-M8-08 | Integration | A notice in an offered language; in a language not offered. | The recipient's language; the default for the other. | AC-M8-08, M8-EC-10 | |
| TC-M8-09 | Security | A sign-in code is requested, used, requested too often, and left to expire. | Sent by text to the verified phone (email as the alternative) with a short life; not stored or logged in clear; refused beyond the limit; expired codes fail. | AC-M8-09, M8-BR-05 | |
| TC-M8-10 | API | Inspect the delivery log after several attempts. | Each request and attempt has type, account, channel, times and result; no edit is possible. | AC-M8-10 | |
| TC-M8-11 | Integration | The same event requested twice for the same person. | She is told once. | AC-M8-11, M8-BR-02 | |
| TC-M8-12 | Security | Each role opens messages and the delivery log; a rider's task message. | Each sees only what is allowed; a rider's message holds no customer detail beyond the delivery address; a request to notify an unauthorised audience is refused. | AC-M8-12, M8-EC-11 | |
| TC-M8-13 | Integration | A setting such as the retry limit is "not set". | No default is used; operations is alerted. | AC-M8-13 | |
| TC-M8-14 | API | A user turns off a non-essential notice; an essential notice is then requested. | The first is not sent; the essential one is sent. Held until the essential list is defined (OQ-096). | AC-M8-14, M8-BR-04 | Held |
| TC-M8-15 | Failure | The channel provider is down; a recipient has no contact detail. | Retried; the second channel for urgent; failures visible; operations alerted for urgent; nothing silently dropped. | M8-EC-01, M8-EC-02, M8-NFR-03 | |
| TC-M8-16 | Integration | A role has no members when an alert is requested. | Not defined. Held until OQ-081. | M8-EC-04 | Held |
| TC-M8-17 | Performance | A lunchtime burst of 2,000 customers' notices and 50 cooks' notices with urgent ones among them. | No notice lost; urgent first. The time figure is open. Held. | M8-NFR-01, M8-NFR-02 | Held |
| TC-M8-18 | Integration | A customer would get many notices in a day. | Not defined: a per-person limit or a summary. Held until OQ-096. | M8-EC-09 | Held |
| TC-M8-19 | Integration | A customer changes her phone number while a notice is pending. | Not defined. Held. | M8-EC-07 | Held |
| TC-M8-20 | Integration | A notice for an event already past. | Delivered with the event time shown; not suppressed. | M8-EC-08 | |
| TC-M8-21 | Integration (all module mocks) | One request of each type in the catalogue. | Each type has a template and reaches the right audience. | AC-M8-08, catalogue | |
| TC-M8-22 | Integration | Operations learn that an allergen notice was not delivered or confirmed; they then call the customer and record the outcome (keep the meal with the change, swap it, or skip it without charge through the BR-013 exception route). | The operations alert names the customer, the day and the meal; each of the three outcomes is possible through existing M2, M4 and M6 routes; no new rule is needed. | AC-M8-07, M8-EC-06, DEC-033 | |

## DEC-035 working assumptions: tests (added 2026-12-21)

| ID | Type | Steps | Expected | Covers | Result |
|---|---|---|---|---|---|
| TC-M8-23 | Unit | Send a safety template with and without an approval record; send to a role. | Unapproved not sent; role resolved through M1. | AC-M8-15 | |
| TC-M8-24 | Integration | Turn off notices; send an essential notice, an operations alert and an urgent night notice. | All three sent; M6 state unchanged. | AC-M8-16 | |
| TC-M8-25 | API | Read the history as two recipients; attempt a reply. | Each sees only her own; no reply. | AC-M8-17 | |

## DEC-044 tests (added 2026-12-22)

| ID | Type | Steps | Expected | Covers | Result |
|---|---|---|---|---|---|
| TC-M8-26 | Integration | Request a breach notice for two accounts, one with optional notices off. | Both receive it. | AC-M8-18 | |
