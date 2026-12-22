# M8 Notifications: Requirements

Status: Draft · Last updated: 2026-12-21 · Owner of facts: what the module must do and obey

Project items are linked by ID, not copied. Approved items M8 serves: REQ-015, REQ-023, REQ-026, REQ-027, AC-005, AC-014, EC-003, DEC-019, DEC-021, DEC-023 (urgent allergen notice), DEC-029.
Every `M8-` item is **Proposed**: it is my wording of an approved item or a consequence of one; the DEC-033 items are working assumptions the client has not confirmed. Nothing here sets a channel, a time or a language.

## Functional requirements
| ID | Requirement | Source | Status | Acceptance |
|---|---|---|---|---|
| M8-FR-01 | M8 accepts a notice request from another module: type, audience (an account, a list of accounts, or a role), the data fields, priority (urgent or normal) and an action key. It answers "accepted" or, for a repeated key, "duplicate" with the first result. Only modules, not apps, may send a request. | REQ-015, REQ-023 | Proposed | AC-M8-01 |
| M8-FR-02 | M8 finds the recipients: an account directly, or a role (operations users, the lead, finance) from M1. It reads an account's contact details and language from M1 and never shows them to the sending module. | REQ-015, REQ-026, DEC-019 | Proposed (working assumption, DEC-033: a read-only M1 operation, GetContactDetails, that only M8 may call and that returns the phone, email and language and nothing else) | AC-M8-02 |
| M8-FR-03 | M8 chooses the channel for each audience and notice type from configuration (DEC-033: at most two kinds of channel, a push notification in the app of the person and a text message that does not depend on the app being open; operations: alert inbox plus push; customers: push; cooks and riders: push first, text as the fallback; finance: in the app plus email). A channel that is "not set" gets no default; operations is alerted and the notice waits. | REQ-027, OQ-018 | Proposed (working assumption, DEC-033; the channels per audience, provider, budget and languages are open: OQ-093) | AC-M8-03 |
| M8-FR-04 | M8 delivers the notice and tracks its state: queued, sent, delivered (when the channel reports it), failed, expired. A failed notice is retried up to a set limit and, for an urgent notice, sent by a second channel. | AC-014, DEC-021 | Proposed (working assumption, DEC-033: a few retries with growing waits; the numbers and provider are open: OQ-093) | AC-M8-04 |
| M8-FR-05 | When a cook is unavailable and the meal is reassigned, M8 notifies each affected customer once, telling her the day and the new cook (or that no cook could be found), when M4 asks. | REQ-023, AC-005, M4-FR-07 | Proposed (channel: OQ-093) | AC-005, AC-M8-05 |
| M8-FR-06 | M8 delivers alerts to the operations team for a delay, a missing meal, a cook unavailable and a delivery issue when M4, M5 or M6 ask. M6 owns the alert and its state; M8 delivers the message that points to it. | REQ-015, AC-014, M6-FR-01 | Proposed (channel, who must act, how fast: OQ-018, OQ-081) | AC-014, AC-M8-06 |
| M8-FR-07 | An urgent notice is sent immediately with a fallback channel. It covers an allergen or diet change for customers with a restriction (M3-FR-16) and a safety incident (M6-FR-11). Delivered means the delivery report of the channel; an allergen or diet change also asks the customer to confirm, and an unconfirmed notice counts as not delivered. If it is not delivered or confirmed by a set time before the meal, M8 tells operations. For a safety incident the alert goes to operations on two channels until an operations user acknowledges it in M6. | DEC-021, DEC-023, M3-FR-16, M6-FR-11 | Proposed (working assumption, DEC-033; the time, whether confirmation is wanted and the operations policy are open: OQ-094) | AC-M8-07 |
| M8-FR-08 | M8 keeps one message template per notice type and language, and fills it from the request data. It lists the types in the catalogue in `spec.md`. Wording and languages are not decided. | OQ-022 | Proposed (wording, languages, who approves: OQ-095) | AC-M8-08 |
| M8-FR-09 | M8 delivers sign-in verification codes for M1. A code is short-lived, is not stored or logged in clear, and is limited in how often it can be requested. | M1 spec W1 | Proposed (working assumption, DEC-033: lives minutes, single use, limited attempts, numbers in M1; text, with email as an alternative) | AC-M8-09 |
| M8-FR-10 | M8 keeps a delivery log: for each request and attempt, the notice type, the recipient account, the channel, the times and the result. The log is append-only and does not hold message text beyond what is needed to explain a delivery. | REQ-026 | Proposed (retention, who reads: OQ-096, OQ-046) | AC-M8-10 |
| M8-FR-11 | M8 never sends the same notice to the same person twice for the same event, even if the request arrives twice. | REQ-023, M4-FR-07 | Proposed | AC-M8-11 |
| M8-FR-12 | Operations users see the delivery log of a notice as M1 allows. A customer, cook or rider sees only messages sent to her. A message holds only the data its recipient is allowed to see (for example a rider's task does not carry customer details beyond the delivery address). | REQ-026, DEC-019 | Proposed | AC-M8-12 |
| M8-FR-13 | M8 reads every setting from M1 and hard-codes none: channels, retry limits, wait before the fallback, escalation time, code life. A value that is "not set" gets no default; operations is alerted. | REQ-027 | Proposed (not yet confirmed parameters: OQ-047) | AC-M8-13 |
| M8-FR-14 | A user may turn off a non-essential notice. An essential notice (sign-in, safety, payment, a change to her own meal) cannot be turned off. | DEC-021 | Proposed (my proposal; which notices are essential: OQ-096). Refined by M8-FR-19 (DEC-035) | AC-M8-14 |
| M8-FR-15 | A customer notice history or in-app inbox, replies to notices, and delivery status shown to customers. | OQ-078, OQ-097 | Held. Notice history is now M8-FR-20 (DEC-035); replies and delivery status stay held | none yet |
| M8-FR-16 | Quiet hours: no non-urgent notice at night. | OQ-096 | Held | none yet |
| M8-FR-17 | Marketing, referral and promotional messages. | REQ-012 | Held (REQ-012 is Proposed) | none yet |

## Parameters M8 may read from M1 (no value is set)
| Parameter | Used for | Source | Value |
|---|---|---|---|
| Channel for each audience and notice type (and a second channel for urgent notices) | M8-FR-03, M8-FR-04, M8-FR-07 | OQ-018, OQ-093 | Not set |
| Retry limit and wait between retries | M8-FR-04 | OQ-093 | Not set; not yet a confirmed parameter (OQ-047) |
| Time after which an undelivered urgent notice is escalated to operations | M8-FR-07 | OQ-094 | Not set; not yet a confirmed parameter (OQ-047) |
| Verification code life and how often a code may be requested | M8-FR-09 | OQ-093 | Not set; not yet a confirmed parameter (OQ-047) |
| Languages offered and the default | M8-FR-08 | OQ-022, OQ-095 | Not set |
| Limit on messages to one person per day | M8-FR-11 | OQ-096 | Not set (proposal) |
| Time zone and quiet hours | M8-FR-16 | OQ-047, OQ-096 | Not set (held) |

## Non-functional requirements
| ID | Requirement (measurable where the client gave a number) | Source | Status |
|---|---|---|---|
| M8-NFR-01 | Handles 2,000 customers, 15 cooks, the riders and about three operations users at launch, and the growth to 50 cooks; no design limit below that. | REQ-017, DEC-004, D-030 | Proposed |
| M8-NFR-02 | A burst of notices at lunchtime is delivered without losing any; a slow channel never blocks an urgent notice. | D-030 | Proposed |
| M8-NFR-03 | Each notice is delivered once or reported failed; a notice is never silently dropped. | REQ-023, AC-014 | Proposed |
| M8-NFR-04 | An urgent notice and an operations alert reach the person in time to act before lunch. The figure is not known. | D-030, OQ-094 | Proposed (value open) |
| M8-NFR-05 | Messages carry the least personal data that works. Contact details and codes are sensitive; access is by role (M1). Retention is not decided. | REQ-026, DEC-019 | Proposed (open) |
| M8-NFR-06 | A message is readable by a low-tech user: short, plain language. The language is not decided (my inference about cooks from D-003, not a stated fact). | OQ-022 | Proposed (open) |

## Business rules (module level)
| ID | Rule | Source | Status | Approved by |
|---|---|---|---|---|
| M8-BR-01 | M8 never decides whether a notice is needed; the sending module does. | M8-DEC-001 | Proposed | |
| M8-BR-02 | One event notifies one person once. | REQ-023, M4-FR-07 | Proposed (restates an approved wish) | |
| M8-BR-03 | M6 owns the state of an alert; M8 only delivers the message about it. | M6-FR-01, M8-DEC-004 | Proposed (working assumption, DEC-033) | |
| M8-BR-04 | An essential notice is never suppressed by a preference. | DEC-021 | Proposed | |
| M8-BR-05 | A verification code is never stored or logged in clear and expires. | security | Proposed | |
| M8-BR-06 | An urgent notice that is not delivered in time is escalated to operations. | DEC-021, M8-DEC-005 | Proposed (working assumption, DEC-033) | |

## Edge cases (module level)
| ID | Situation | Proposed handling | Source | Status |
|---|---|---|---|---|
| M8-EC-01 | A recipient has no contact detail or no working channel. | Not delivered; failed state; operations alerted for an urgent notice. | M8-FR-04 | Proposed |
| M8-EC-02 | The channel provider is down. | Retry; the fallback channel for an urgent notice; operations alerted. | M8-NFR-03 | Proposed |
| M8-EC-03 | The same request arrives twice. | One delivery; the second answer repeats the first (M8-FR-01). | M8-FR-11 | Proposed |
| M8-EC-04 | A role has no members (no operations user on duty). | Not defined: queue, escalate to a lead, or alert an administrator. | M8-FR-02, OQ-081 | Open |
| M8-EC-05 | A burst of alerts at lunch to a few people. | Not defined: group or limit alerts; M6 groups alerts about the same meal. | M6-FR-01, OQ-081 | Open |
| M8-EC-06 | An urgent allergen notice cannot reach a customer with a restriction. | Escalated to operations (M8-BR-06): they call her, then keep the meal with the change, swap it for a fitting meal, or skip it without charge through the BR-013 exception route. | DEC-021, OQ-094, DEC-033 | Proposed (working assumption) |
| M8-EC-07 | A customer changes her phone number or email. | The new contact is used from then; an old pending notice is sent to the new one only if still relevant (not defined). | M1 | Open |
| M8-EC-08 | A notice is requested for an event already past (for example a late reassignment). | Delivered with the event time shown; not suppressed. | AC-005 | Proposed |
| M8-EC-09 | A customer would get many notices in a day (several reassignments). | Not defined: a per-person limit or a summary. | M8-FR-11, OQ-096 | Open |
| M8-EC-10 | The recipient's language is not offered. | The default language is used. | OQ-095 | Proposed (open) |
| M8-EC-11 | A sending module asks to notify someone it should not reach (for example a rider about a customer's details). | Refused: the audience and data are checked against the M1 role table. | M8-FR-12 | Proposed |
| M8-EC-12 | A sign-in code is not received. | A new code may be requested within the limit; the old one expires. | M8-FR-09 | Proposed |

## Handed over to other modules (not specified here)
- **M1:** a read of an account's contact details and language (new), the role lookup, channel and limit parameters, the role table.
- **M2 to M7:** each sends notice requests with a type, audience, data and an action key; each owns whether a notice is needed.
- **M6:** the alert inbox and the alert state.

## DEC-035 working assumptions (added 2026-12-21)

Working assumptions from DEC-035 and DEC-037, not approved business rules. Values stay `[parameter]`. They sit beside DEC-033; M6 keeps alert state and M8 only delivers (M8-BR-03).

| ID | Requirement | Source | Status | Acceptance |
|---|---|---|---|---|
| M8-FR-18 | Recipients are found by role from M1 (operations users, the lead, finance). Notice languages are `[parameter]`. The wording of a safety or money notice is approved by a named person of the owner before it is used. | REQ-015, REQ-023, OQ-095, M8-FR-08 | Working assumption (DEC-035). The named approver is a project-owner matter. | AC-M8-15 |
| M8-FR-19 | Essential notices cannot be turned off. The proposed list is sign-in, safety, payment and a change to her own meal (M8-FR-14). Operations alerts go by role configuration, not user preference, and a preference never changes alert state, which stays in M6. The delivery log is kept for `[parameter]` and read as M1 allows. An urgent notice is never delayed by quiet hours (M8-FR-16, Held). | OQ-096, M8-FR-14, M8-FR-10, M8-BR-04 | Proposed new business rule (the essential list), working assumption (DEC-035) | AC-M8-16 |
| M8-FR-20 | A recipient sees a simple history of notices sent to her. There are no replies in the first release. | OQ-097, M8-FR-15 | Working assumption (DEC-035); replies Held | AC-M8-17 |

## DEC-044 working assumptions (added 2026-12-22)

| ID | Requirement | Source | Status | Acceptance |
|---|---|---|---|---|
| M8-FR-21 | A personal-data breach notice is an essential notice and cannot be turned off. It is sent to the accounts named in M1's incident record, with the wording approved as in M8-FR-18. | P-3, M1-FR-023, M8-FR-19 | Working assumption (DEC-044) | AC-M8-18 |
