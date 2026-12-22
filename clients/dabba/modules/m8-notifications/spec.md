# M8 Notifications: Specification

Status: Draft · Last updated: 2026-12-21 · Owner of facts: behaviour (what happens, for whom, in what order)

Everything here is `Proposed`. Requirements are in `requirements.md`; project-level rules are linked by ID, not copied. No channel, time or language is set.

## Actors
- **Customer, cook, rider:** receive notices about their own meals, tasks and money.
- **Operations user, lead, finance user:** receive alerts and urgent notices; see the delivery log as M1 allows.
- **Sending modules:** M1 to M7 ask M8 to notify. **M1** also supplies contact details and roles.
- **External channel or provider:** not decided.

## Notice catalogue (what other modules may ask M8 to send)
| Source | Notice | Audience | Priority | Source item |
|---|---|---|---|---|
| M1 | Sign-in verification code | the person signing in | urgent | M1 spec W1 |
| M2 | Outcome of a skip, pause or redirect; "not accepted: cutoff passed"; exception outcome | the customer | normal | M2-FR |
| M2, M7 | Advance confirmed; payment problem | the customer; finance for a problem | normal; urgent | M7-FR-02 |
| M3 | Cook unavailable (to M4 and M8) | affected customers | normal | M3-FR-05 |
| M3 | Allergen or diet change for a day | customers with a restriction and that day's meal | urgent | M3-FR-16 |
| M4 | Meal moved to another cook; meal could not be fulfilled | the customer; the new cook; operations | normal; urgent for unfulfilled | M4-FR-07, M4-FR-08, REQ-023 |
| M4 | A meal added to a cook's list | the cook | normal | M3-FR-18 |
| M5 | Delivery at risk; delivery late | operations | urgent | M5-FR-07, M5-FR-08, REQ-015 |
| M5 | A task assigned or changed | the rider | normal | M5-FR-06 |
| M6 | Alert about a case or a problem | operations | urgent or normal | M6-FR-01, M6-FR-02 |
| M6 | Safety incident (allergy or Jain) | operations | urgent | M6-FR-11 |
| M6 | Remedy applied; decision made; request for a reply; contest outcome | the customer; the cook; the rider | normal | M6-FR-04 to M6-FR-09 |
| M7 | Payout calculated or paid; a deduction or a held amount; refund | the cook; the customer | normal | M7-FR-09, M7-FR-19 |
| M7 | Negative balance; payout waiting on a missing value; a reconciliation difference | finance | normal | M7-FR-11, M7-FR-13 |
The catalogue is not final: each sending module owns whether a notice is needed, and the wording is open (OQ-095).

## Workflows

### W1 Request and deliver a notice
1. Trigger: a module sends a request (type, audience, data, priority, action key).
2. Steps: M8 checks the sender and the action key (a repeated key returns the first result). It resolves the recipients (an account, a list, or a role from M1), reads their contact details and language from M1, chooses the channel from configuration, fills the template, and sends. It records each attempt in the delivery log and tracks state: queued, sent, delivered (if the channel reports it), failed or expired.
3. Outcome: the recipient is told once; the sender can ask for the state.
4. Failure: a failed notice is retried up to the set limit; for an urgent notice a second channel is tried; a notice that still fails is marked failed and, if urgent, operations is told (W6).
5. Channels (DEC-033): at most two kinds, a push notification in the app of the person and a text message that does not depend on the app being open. Operations: alert inbox (M6) plus push, urgent alerts also by the second channel. Customers: push; urgent notices and sign-in codes also by text. Cooks and riders: push first, text as the fallback. Finance: in the app plus email. Text messages are kept for codes, urgent notices and fallbacks.
6. Open: the channels per audience, the provider, the budget, the retry numbers, wording and languages (OQ-093, OQ-095).

### W2 Customer told when her meal is moved
1. Trigger: M4 asks M8 to notify a customer that her cook is unavailable and the meal moved (REQ-023, M4-FR-07), or that no cook could be found.
2. Steps: M8 sends one notice per affected customer for that meal day with the day and the new cook (or "no cook found"). A second request for the same event is a duplicate (M8-FR-11).
3. Outcome: each affected customer is told once (AC-005).
4. Open: the channel and the wording (OQ-093, OQ-095).

### W3 Operations alert
1. Trigger: M4, M5 or M6 asks M8 to alert operations about a delay, a missing meal, a cook unavailable or a delivery issue.
2. Steps: M8 resolves the role "operations users" from M1 and delivers the message that points to the alert in the operations app. M6 owns the alert and its state (M8-BR-03); M8 only carries the message. A burst is not grouped by M8; M6 groups alerts about the same meal.
3. Failure: if no operations user is on duty or the role is empty, the handling is not defined (M8-EC-04).
4. Open: who must act and how fast, the channel, alert storms (OQ-081, OQ-093).

### W4 Urgent notice
1. Trigger: a module sends an urgent request: an allergen or diet change (M3-FR-16) or a safety incident (M6-FR-11).
2. Steps (DEC-033): M8 sends it at once on the main channel and the fallback channel. "Delivered" means the delivery report of the channel; an allergen or diet change also asks the customer to confirm, and an unconfirmed notice counts as not delivered. If it is not delivered or confirmed by the set time before the meal, M8 tells operations (M8-BR-06). Operations call her, then keep the meal with the change, swap it for a fitting meal, or skip it without charge through the BR-013 exception route. For a safety incident that already happened, the alert goes to operations on two channels until an operations user acknowledges it in M6.
3. Outcome: a customer with a restriction is told and has confirmed, or operations knows she was not.
4. Open: the escalation time, whether customer confirmation is wanted, the operations policy and the wording (OQ-094, OQ-095).

### W5 Sign-in verification code
1. Trigger: M1 asks M8 to send a code for a sign-in.
2. Steps: M8 sends the code to the phone or email on the account, with a short life. The code is not stored or logged in clear (M8-BR-05). Requests are limited in how often they may be made.
3. Failure: if the code does not arrive the person may request a new one inside the limit; the old one expires (M8-EC-12).
4. The code is sent by text to the verified phone, with email as the alternative (DEC-033); it lives minutes, is single-use and has limited attempts, with the numbers held in M1.
5. Open: the numbers and the provider (OQ-093).

### W6 Failure and fallback
1. Trigger: a send fails, the recipient has no working channel, or the provider is down.
2. Steps: M8 retries; for an urgent notice it uses the second channel; if all fail it marks the notice failed, records it, and alerts operations for an urgent notice (M8-EC-01, M8-EC-02).
3. Outcome: a failure is always visible; nothing is silently dropped (M8-NFR-03).

### W7 Delivery log view
1. Trigger: an operations user asks what happened to a notice (for example a customer says she was not told).
2. Steps: M8 shows the request, the recipient, each attempt, the channel and the result, to a user M1 allows. Message text is shown only as needed to explain a delivery.
3. Open: who may read it and for how long (OQ-096, OQ-046).

## Roles and what they see
| Role | Own messages | Delivery log of a notice | Settings | Source |
|---|---|---|---|---|
| Customer, cook, rider | her own | none | her own non-essential preferences | DEC-019 |
| Operations user | her own | as M1 allows | none | REQ-026 |
| Lead, finance user | her own | as M1 allows | none | BR-016, OQ-031 |
| Administrator | her own | all | channels and limits (M1 parameters, second approver for money-related values only) | DEC-019, M1-FR-013 |

## Acceptance criteria (module level)
| ID | Criterion | Traces to |
|---|---|---|
| AC-M8-01 | Given a request with an action key, When it arrives from a module, Then M8 accepts it; given the same key arrives again, Then it answers "duplicate" with the first result and sends nothing; given the sender is not a module, Then it is refused. | M8-FR-01, M8-FR-11 |
| AC-M8-02 | Given an audience that is an account, a list or a role, When M8 resolves it, Then each recipient is found from M1 with her contact details and language, and the sending module never sees the contact details. | M8-FR-02 |
| AC-M8-03 | Given a channel is "not set" for an audience and type, When a notice is requested, Then no default is used, the notice waits and operations is alerted. | M8-FR-03, M8-FR-13 |
| AC-M8-04 | Given a notice is sent, When it succeeds or fails, Then its state is recorded; given it fails, Then it is retried up to the limit and an urgent notice also uses the second channel. | M8-FR-04 |
| AC-M8-05 | Given a cook is unavailable and meals are moved, When M4 asks, Then each affected customer is notified once with the day and the new cook (or "no cook found"). | M8-FR-05, AC-005 |
| AC-M8-06 | Given a delay, a missing meal, a cook unavailable or a delivery issue, When a module asks, Then the operations team receives the message and M6 keeps the alert state. | M8-FR-06, AC-014 |
| AC-M8-07 | Given an urgent allergen or diet change, When it is requested, Then it is sent at once on two channels and asks the customer to confirm; given it is not delivered or confirmed by the set time before the meal, Then operations is told; given a safety incident, Then operations receives it on two channels until an operations user acknowledges it in M6. | M8-FR-07, M8-BR-06 |
| AC-M8-08 | Given a notice type and a language, When M8 fills the template, Then the message uses the request data and the recipient's language, or the default if hers is not offered. | M8-FR-08, M8-EC-10 |
| AC-M8-09 | Given a sign-in, When M1 asks for a code, Then it is sent with a short life, is not stored or logged in clear, expires after use or time, and repeated requests beyond the limit are refused. | M8-FR-09, M8-BR-05 |
| AC-M8-10 | Given any request or attempt, When it happens, Then the delivery log records the type, recipient account, channel, times and result, and the log is never edited. | M8-FR-10 |
| AC-M8-11 | Given one event and one person, When the request arrives twice, Then she is told once. | M8-FR-11 |
| AC-M8-12 | Given each role, When it opens messages or the delivery log, Then it sees only what is allowed, and a message holds only the data its recipient may see. | M8-FR-12, M8-EC-11 |
| AC-M8-13 | Given a setting is "not set", When M8 needs it, Then no default is used and operations is alerted. | M8-FR-13 |
| AC-M8-14 | Given a user turned off a non-essential notice, When one is requested, Then it is not sent; given the notice is essential, Then it is sent whatever her preference. | M8-FR-14, M8-BR-04 |

## Out of scope for this spec
Notice history or inbox, replies, delivery status for customers, quiet hours and marketing messages are held (M8-FR-15 to 17).

## DEC-035 working assumptions: acceptance criteria (added 2026-12-21)

| ID | Criterion | Covers |
|---|---|---|
| AC-M8-15 | Given a safety or money notice template, When it has no recorded approval, Then it is not sent; given a role recipient, Then M1 supplies the accounts. | M8-FR-18 |
| AC-M8-16 | Given a user who turns off notices, Then an essential notice is still sent; an operations alert is still sent by its role configuration; her preference leaves the M6 alert state unchanged; an urgent notice is sent at night. | M8-FR-19 |
| AC-M8-17 | Given a recipient, Then she sees the notices sent to her and no one else's, and she cannot reply. | M8-FR-20 |

## DEC-044 acceptance criteria (added 2026-12-22)

| ID | Criterion | Covers |
|---|---|---|
| AC-M8-18 | Given a breach notice request for two accounts, When one has turned off optional notices, Then both still receive it. | M8-FR-21 |
