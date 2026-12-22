# M8 Notifications: Plan

Status: Draft · Last updated: 2026-12-21 · Owner of facts: scope, approach, order

Module approved in the candidate module list (DEC-018). Specified eighth and last, after M1 to M7 (Gate A approved for all seven, DEC-020 to DEC-032). All `M8-` items are `Proposed` until the user confirms them. Documentation only: no code, technology, message provider, channel or repository is decided.

Module-level ID prefixes: `M8-FR-` functional, `M8-NFR-` non-functional, `M8-BR-` module rule, `M8-EC-` edge case, `AC-M8-` acceptance criterion, `T-M8-` task, `TC-M8-` test, `M8-DEC-` module decision, `M8-F-` review finding.

## Objective
Get the right message to the right person, once, on time: the customer whose cook is unavailable, the operations team before a customer calls, the cook who gets a new meal, the rider with a task, the finance user with a payment problem. The pilot did this by hand in messaging groups (D-030). M8 is the one place that delivers messages for every other module, so each module can say what happened without knowing how a message travels.

## Scope
In scope:
- **Receive notice requests** from M1 to M7 (type, who, data, priority, action key) and apply each once.
- **Find the recipients:** a named account, or a role such as operations users, the lead or finance (from M1).
- **Choose the channel** from configuration and **deliver**, with state tracking, retries and a fallback.
- **Customer notice when a cook is unavailable and the meal is moved** (REQ-023, AC-005), once per customer.
- **Alerts to the operations team** for delays, missing meals, cook unavailability and delivery issues (REQ-015, AC-014). M6 owns the alert; M8 delivers the message about it.
- **Urgent notices:** an allergen or diet change to customers with a restriction (M3-FR-16) and safety incidents (M6-FR-11).
- **Notices from every module:** meal-day outcomes (M2), menu and availability (M3), replacement and unfulfilled meals (M4), tasks and delays (M5), remedy and decision notices, reply requests (M6), payment, payout and refund notices (M7).
- **Sign-in verification codes** for M1.
- **Delivery log:** who was sent what, when, on which channel, with what result.
- Held, placeholder only: a customer notice history or in-app inbox, replies to notices, delivery status shown to customers (OQ-078), quiet hours, marketing or referral messages.

Out of scope (owned elsewhere or undecided):
- Deciding what to notify and when: each sending module. Alert state and the inbox: M6. Contact details and accounts: M1.
- Which channel, which provider, which languages: not decided (OQ-093, OQ-095, OQ-022).
- The wording of safety and money notices for legal review: the client's adviser (OQ-095).

## Approach
Keep it small: 2,000 customers, 15 cooks, a few riders, about three operations users (D-030, REQ-017).
1. **Ask, do not decide.** Modules ask M8 to notify; M8 never decides whether to notify (`M8-DEC-001`).
2. **One request, one delivery per person.** An action key makes a repeat harmless (`M8-DEC-002`).
3. **A channel is configuration.** M8 treats a channel as a setting per audience and notice type, so the client's choice changes no module (`M8-DEC-003`).
4. **M6 owns the alert, M8 carries the message** (`M8-DEC-004`).
5. **Urgent means confirmed or escalated.** An urgent notice that is not delivered in time is escalated to operations (`M8-DEC-005`, pending OQ-094).
Alternatives and reasons: `decisions.md`.

## Dependencies
| Depends on | Type | Needed by (step) | Status |
|---|---|---|---|
| M1: access check, GetParameter (channels, retry limits, escalation time, code life), ListAccountsWithRole, and a read of an account's contact details and language (not yet in M1) | module | all workflows | Gate A approved; the contact read is new (`M8-F-008`) |
| M2: MealDayChanged outcomes, exception outcome, advance and payment-problem notices | module | W1 | Gate A approved; contracts Proposed |
| M3: CookAvailabilityChanged, MenuPublished, allergen or diet change | module | W1, W4 | Gate A approved; contracts Proposed |
| M4: MealReassigned, MealUnfulfilled, cook's daily list | module | W2, W3 | Gate A approved; contracts Proposed |
| M5: DeliveryAtRisk, DeliveryLate, rider task notices | module | W3 | Gate A approved; contracts Proposed |
| M6: alert notices, remedy and decision notices, reply requests, safety incidents | module | W3, W4 | Gate A approved; contracts Proposed |
| M7: advance confirmed, payment problem, payout and refund notices, finance alerts | module | W1 | Gate A approved; contracts Proposed |
| Message provider or channel (external) | external | all | Not decided (OQ-093) |
| Client answers OQ-093 to OQ-097 and OQ-018, OQ-022, OQ-036, OQ-046, OQ-076, OQ-081 | person | Spec sign-off, Gate B | Open |

## Execution sequence
1. Confirm channels and fallback per audience (OQ-093).
2. Confirm urgent notices and what happens when one is not delivered (OQ-094).
3. Confirm the notice list, wording and languages, contact data, consent and retention (OQ-095, OQ-096).
4. Finalise the contracts with M1 to M7 in `design.md`.
5. Gate B review; only then tasks `T-M8-*` may start.

## Risks and open questions
- **Channels** (OQ-093, `M8-F-001`): nothing says how any audience is reached; REQ-023 and AC-014 can't be tested without it.
- **Urgent notices** (OQ-094, `M8-F-002`): allergen changes and safety incidents need a rule for "delivered" and for what operations does when a customer can't be reached.
- **Sign-in codes** depend on M8 (`M8-F-008`): a slow or lost code blocks login.
- **Cost and vendor:** a per-message cost and an external provider are not decided.
- **Privacy:** messages carry personal data; consent, opt-out and retention are open (OQ-096, OQ-046).
- **Alert storms** at lunchtime: many alerts to three people (`M8-F-010`).
- **Held:** notice history, replies, customer delivery status, quiet hours.
