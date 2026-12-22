# M2 Customer Subscriptions: Requirements

Status: Draft · Last updated: 2026-12-21 · Owner of facts: what the module must do and obey

Project items are linked by ID, not copied. Approved items M2 serves: REQ-002, REQ-003, REQ-004, REQ-005 (rules open), REQ-019, REQ-020, REQ-017, BR-002, BR-012, AC-002, AC-004, AC-009, AC-010, AC-017, AC-018, EC-001, EC-002, REQ-027 (configurable values). Proposed and held: REQ-011, REQ-012, BR-007, AC-003, EC-007.
Every `M2-` item is **Proposed**: it is my wording of an approved item or a consequence of one. Nothing here sets a value.

## Functional requirements
| ID | Requirement | Source | Status | Acceptance |
|---|---|---|---|---|
| M2-FR-01 | A customer can subscribe to one named cook, chosen from M4's suggestions, on a plan of one month from its start date with one lunch per working day. The subscription starts only after the advance payment is confirmed by M7. | REQ-002, REQ-018, D-005, OQ-023, DEC-021 | Proposed (working assumption, DEC-021; month type, other meals open: OQ-049) | AC-M2-01 |
| M2-FR-02 | A customer's profile holds delivery addresses and their allergies and dietary preferences (for example Jain). | REQ-004, D-011 | Proposed (format open: OQ-053) | AC-004, AC-M2-09 |
| M2-FR-03 | A customer can skip a meal day by informing the platform before the cutoff. | REQ-003, BR-002 | Proposed | AC-002, AC-M2-03 |
| M2-FR-04 | A customer can pause the subscription for a period (a start day and an end day) by informing the platform before the cutoff. | REQ-019 | Proposed (length, extension, resume open: OQ-035, OQ-051) | AC-009, AC-M2-04, AC-M2-05 |
| M2-FR-05 | A customer can redirect one day's meal to another address by informing the platform before the cutoff. | REQ-020 | Proposed (limits open: OQ-052) | AC-010, AC-M2-06 |
| M2-FR-06 | After the cutoff, a skip, pause or redirect request is not accepted as a skip; the meal is delivered and counts as received. | BR-012, EC-002 | Proposed | AC-017 |
| M2-FR-07 | When operations approves an exception for a late request (decided by M6), M2 marks that meal day as skipped by exception, so the customer is not charged. | BR-013, EC-001 | Proposed | AC-018, AC-M2-07 |
| M2-FR-08 | For every request M2 records its type, the days, the time the platform received it, the cutoff used, and the outcome. The record cannot be altered afterwards. | BR-002, BR-011, BR-016 (explainability) | Proposed | AC-M2-02 |
| M2-FR-09 | M2 reads the cutoff, working days, plans and every other configurable value from the M1 registry and hard-codes none. | REQ-027, M1-BR-02 | Proposed | AC-M2-10 |
| M2-FR-10 | M2 provides, for each day, the list of meals needed: subscription, cook, meal, address for that day, and dietary information. Skipped, paused and exception-skipped days are left out. Other modules read it; none edits it. | REQ-007, REQ-018, REQ-003, REQ-019 | Proposed | AC-M2-08 |
| M2-FR-11 | For each accepted change of a meal day, M2 tells M7 once, so the advance balance can be adjusted. | REQ-025, AC-002, AC-009 | Proposed | AC-M2-11 |
| M2-FR-12 | A customer sees their own subscription, its state, their upcoming meal days and, before acting, the cutoff for each day. | UX checklist; M1-F-012; REQ-001 | Proposed | AC-M2-12 |
| M2-FR-16 | The customer takes the published weekly menu of the subscribed cook; there is no per-day dish choice at launch. | REQ-006, DEC-021 | Proposed (working assumption, DEC-021; OQ-050) | AC-M2-15 |
| M2-FR-17 | A change of cook is made at the start of a new plan period through the same subscribe flow. Operations may move a customer at any time. If the cook leaves, M4 covers the days and the customer picks a new cook. Nobody is moved to a cook with a different price or menu without the customer's confirmation. | REQ-007, REQ-018, DEC-021 | Proposed (working assumption, DEC-021; mid-period change open: OQ-050) | AC-M2-15 |
| M2-FR-18 | A plan ends at the end of its period unless the customer pays the next advance (through M7). There is no automatic charging until payments are decided. | REQ-002, OQ-023, DEC-021 | Proposed (working assumption, DEC-021; leftover balance open: OQ-041, OQ-051) | AC-M2-16 |
| M2-FR-13 | Shared subscription: family members or flatmates share one subscription; the sharing rules are configurable. Not specified until the rules are known. | REQ-005, DEC-005, OQ-054 | Held. Detail: M2-FR-22 (DEC-035) | AC-M2-20 |
| M2-FR-14 | Free trial: a new customer gets one free trial; identity checked through M1 by phone and email (starting proposal). Not specified until length and meals are known. | REQ-011, BR-007, OQ-007 | Held. Detail: M2-FR-23 (DEC-035) | AC-003 (Proposed), AC-M2-21 |
| M2-FR-15 | Referral: a customer who brings a friend gets a reward; the reward is configurable and undecided. | REQ-012, OQ-008 | Held | none yet |

## Parameters M2 reads from M1 (no value is set)
| Parameter | Used for | Source | Value |
|---|---|---|---|
| Skip, pause and redirect cutoff: a clock time on an earlier day (time and number of days before) | M2-FR-03 to 06 | BR-002, DEC-005, DEC-021 | Not set (calendar or working day: OQ-048; per cook: OQ-004) |
| Working days | which days have a meal day | BR-004, DEC-005 | Not set |
| Customer plans | M2-FR-01 | DEC-005, OQ-028, OQ-034 | Not set |
| Longest pause | M2-FR-04 | OQ-035 | Not set (not yet confirmed as a parameter, OQ-047) |
| Shared-subscription rules | M2-FR-13 | REQ-005, DEC-005 | Not set |
| Free-trial length and number of meals | M2-FR-14 | OQ-007 | Not set |
| Referral reward | M2-FR-15 | OQ-008, DEC-005 | Not set |

## Non-functional requirements
| ID | Requirement (measurable where the client gave a number) | Source | Status |
|---|---|---|---|
| M2-NFR-01 | Handles launch scale: about 2,000 subscribers, and does not block growth with 50 cooks. Meals per subscriber per day are not known (OQ-030, OQ-049). | REQ-017, DEC-004 | Proposed |
| M2-NFR-02 | The time a request is received is taken from one platform clock, not from the customer's device, and is stored with the request. | BR-002, M1-NFR-06 | Proposed |
| M2-NFR-03 | Requests can be submitted without loss or duplication around the cutoff, when many customers act together. The expected peak is not known. | BR-002, OQ-032 | Proposed (value open) |
| M2-NFR-04 | Request records and their outcomes are kept so a dispute can be explained with the cutoff in force then. Retention period not set. | BR-011, OQ-032 | Proposed (value open) |
| M2-NFR-05 | Addresses and allergy information are personal data, and allergy data is health-related. They are shown only as M1's role table allows. Classification, retention and law not set. | M1-NFR-04, DEC-019, OQ-032 | Proposed (values open) |
| M2-NFR-06 | The customer interface states the cutoff for a day before the customer submits a request. | D-005, D-007 | Proposed |

## Business rules
| ID | Rule | Source | Status | Confirmed by |
|---|---|---|---|---|
| BR-002 (project) | Skip, pause and redirect are accepted only before the cutoff; the cutoff is configurable; not so strict that customers leave. | D-005 to D-007 | Approved | User (chat, 2026-12-20) |
| BR-012 (project) | After the cutoff the request is not accepted as a skip; the meal is delivered and counts as received. | D-008, DEC-010 | Approved | User (chat, 2026-12-20) |
| BR-013 (project) | Operations may approve an exception; the customer is not charged and the platform pays the cook [parameter]. Owned by M6/M7; M2 only applies it. | DEC-010 | Approved | User (chat, 2026-12-20) |
| BR-001 (project) | A customer pays only for meals received. Charging is M7. | D-009 | Approved | User (chat, 2026-12-20) |
| BR-007 (project) | One free trial per customer; identity by phone and email as a starting proposal. | D-025, OQ-007 | Proposed (held) | |
| M2-BR-01 | The time that counts is the time the platform receives the request, not the time the customer intended to send it. | BR-002 ("tell us in time") | Proposed | |
| M2-BR-02 | Each meal day is judged against its own cutoff. A pause that spans several days can be accepted for some days and not for others. | BR-002, BR-012 | Proposed | |
| M2-BR-03 | The cutoff used for a request is the value in force when the request is received (read from M1). Whether a later change affects open requests: OQ-045. | M1-DEC-003, OQ-045 | Proposed | |
| M2-BR-04 | Once recorded, the outcome of a request is not changed. The only later change is an exception approved by operations (BR-013). | BR-012, BR-013 | Proposed | |
| M2-BR-05 | M2 never supplies a default for an unset value. | M1-BR-03, DEC-005 | Proposed | |
| M2-BR-06 | The cutoff for a meal day is a clock time on an earlier day; the same cutoff applies to skip, pause and redirect and to every cook at launch. Illness after the cutoff goes through the exception route (BR-013). | BR-002, D-006, DEC-021 | Proposed (working assumption, DEC-021) | |
| M2-BR-07 | Meal days are the configured working days; one lunch per working day per subscription. | BR-004, DEC-005, DEC-021 | Proposed (working assumption, DEC-021) | |

## Edge cases
| ID | Situation | Expected behaviour | Source | Status |
|---|---|---|---|---|
| EC-001 (project) | A customer has a fever and cannot give notice in time. | Not accepted as a skip (BR-012); operations may approve an exception (BR-013). | D-007 | Approved |
| EC-002 (project) | A customer cancels after the cook has bought ingredients. | The meal is still delivered and counts as received; an approved exception is paid by the platform. | D-008 | Approved |
| EC-007 (project) | One person starts the free trial several times. | Must not happen; check by phone and email (starting proposal). | D-025 | Proposed (held) |
| M2-EC-01 | A request arrives at the exact cutoff moment. | BR-002 says "before the cutoff": only requests received before the cutoff instant are accepted. | BR-002 | Proposed |
| M2-EC-02 | The same request is sent twice (double tap, retry). | One outcome, no second balance adjustment; the customer is told it was already recorded. | M2-FR-11 | Proposed |
| M2-EC-03 | A pause starts for tomorrow but the cutoff for tomorrow has passed. | Tomorrow's meal is delivered and counts as received; the days whose cutoff has not passed are paused (M2-BR-02). | BR-002, BR-012 | Proposed |
| M2-EC-04 | A skip is requested for a day already skipped, paused or redirected. | No change; the customer sees the current state. Conflicts (for example redirect on a paused day) are refused with a clear message. | M2-FR-03 to 05 | Proposed |
| M2-EC-05 | A redirect address is outside the cook's delivery area. | Not defined (OQ-052). | REQ-018, REQ-020 | Open |
| M2-EC-06 | The customer changes an allergy after the meal has been allocated or cooked. | Not defined (OQ-053). | REQ-004, OQ-039 | Open |
| M2-EC-07 | A member of a shared subscription asks to skip or pause. | Not defined (OQ-054). | REQ-005 | Open |
| M2-EC-08 | The cutoff (or another needed value) is "not set". | M2 supplies no default. Proposed: the request is not decided automatically; the customer is told the request cannot be processed now and operations is alerted. All M2 values must be set before launch. | M1-EC-01, M2-BR-05 | Proposed (behaviour to confirm) |
| M2-EC-09 | The customer's cook is unavailable or replaced for a meal day. | The meal day stays the customer's; M4 handles the replacement (REQ-007) and M8 the notice. | REQ-007, BR-004 | Proposed |
| M2-EC-10 | The customer's account is deactivated while a subscription is active. | Not defined (OQ-046, OQ-049). | M1-EC-07 | Open |
| M2-EC-11 | The subscription ends or the customer leaves with an unused balance. | A plan ends at its period end if not renewed (M2-FR-18). Leftover balance and leaving mid-period: not defined (OQ-041, OQ-049, OQ-051). | BR-011 | Open |

## Handover to other modules (from DEC-021)
Not M2 requirements; recorded so they are not lost. All Proposed.
- **M3:** cooks declare the diets and allergen exclusions they can serve (new requirement, needs approval when M3 is specified).
- **M4:** suggest only cooks that match the customer's recorded diet; cover the days when a cook leaves.
- **M6:** an allergy or Jain wrong meal raises an urgent safety incident; repeat incidents for a cook go to operations for review.
- **M7:** renewal by paying the next advance; leftover balance rule (OQ-041).

## Out of scope / parked
- Allocation, replacement, delivery, payments, compensation, messages (other modules).
- Plan prices, relation to cook price (OQ-034), platforms and languages (OQ-022), launch exclusions (OQ-033).
- Shared subscription, free trial, referral: held (M2-FR-13 to 15).

## DEC-035 working assumptions (added 2026-12-21)

Working assumptions from DEC-035 and DEC-037, not approved business rules. Values stay `[parameter]`.

| ID | Requirement | Source | Status | Acceptance |
|---|---|---|---|---|
| M2-FR-19 | A pause has a longest length of `[parameter]`. It can be ended or extended before its cutoff and resumes on its end date. The advance balance adjusts per REQ-025. | REQ-019, REQ-025, OQ-035, OQ-051 | Working assumption (DEC-035). Whether paused days extend the plan end date is a project-owner decision. | AC-M2-17 |
| M2-FR-20 | A redirect can cover one day or a range of days, each before its own cutoff. No fee is assumed. A redirect outside the cook's delivery areas is not refused; operations is alerted (DEC-025). | REQ-020, AC-010, OQ-052 | Working assumption (DEC-035) | AC-M2-18 |
| M2-FR-21 | A customer records allergies and diet from the same fixed list the cooks use, plus a free-text note. A change applies from the next meal day that has not passed its cutoff. A change that touches an already allocated meal goes to operations. | REQ-004, REQ-021, OQ-053, DEC-021, DEC-023 | Working assumption (DEC-035) | AC-M2-19 |
| M2-FR-22 | A shared subscription has one payer. Each member keeps her own diet. Only the payer, or a member she names, can skip, pause or redirect. | REQ-005, OQ-054 | Working assumption (DEC-035) | AC-M2-20 |
| M2-FR-23 | A free trial needs a verified phone and email and no payment. Trial meals may be skipped. A referral reward, if any, is credited after the friend's first paid plan. | OQ-055, BR-007, REQ-011, REQ-012 | Working assumption (DEC-035). REQ-011, REQ-012 and BR-007 stay Proposed; the trial and referral details are a project-owner decision. | AC-M2-21 |
| M2-FR-24 | An operations user can enter a skip, pause or redirect for a customer who calls. The time of the customer's own message is the time that counts against the cutoff, and that message is recorded with the entry. | BR-002, OQ-056 | Working assumption (DEC-035) | AC-M2-22 |
| M2-FR-25 | A customer reports a meal from that meal in her app, with up to `[parameter]` photos. M6 owns what happens to the report. | BR-015, OQ-084 | Working assumption (DEC-035) | AC-M2-23 |

### Added by the DEC-035 fixes (2026-12-21)

| ID | Requirement | Source | Status | Acceptance |
|---|---|---|---|---|
| M2-FR-26 | The first meal day of a new subscription is the first working day whose cutoff has not passed. A start date earlier than that is moved to it, and the customer is told. | M2-F-022, M4-FR-24, DEC-021 | Working assumption (DEC-035, fix of 2026-12-21) | AC-M2-24 |

## Added at the Gate B review, local scope (2026-12-22)

| ID | Requirement | Source | Status | Acceptance |
|---|---|---|---|---|
| M2-FR-27 | When M7 reports a payment problem on a subscription (event PaymentProblem, delivered at least once and de-duplicated, M1-FR-021), M2 shows the customer the problem on her subscription view and creates no new meal days after the period already paid. Meals already delivered or in preparation are not affected. When M7 later confirms the advance (AdvanceConfirmed), the problem clears. | M7-EC-02, M7-FR-02, DEC-031, BR-001 | Working assumption (DEC-031); closes the "not yet specified in M2" note in `DEPENDENCIES.md` | AC-M2-25 |
| M2-FR-28 | When a customer subscribes, M2 asks M4 for suggestions (SuggestCooks) and, for the chosen cook, asks M4 to hold room for every working day of the plan (ReserveCookRoom, with a request key). If M4 refuses for a day, M2 shows the customer which day has no room and creates nothing. When M7 confirms the advance, M2 starts the subscription and M4's hold becomes the allocation; if the advance is not confirmed, or the customer cancels, or the hold runs out, M2 releases it (ReleaseCookRoom). The length of the hold is M4's `[parameter]` (OQ-067). | BR-003, REQ-018, M4-FR-21, M4-FR-22, OQ-067 | Working assumption; closes a gap between the M4 design and M2 found at the Gate B review (2026-12-22) | AC-M2-26 |
| M2-FR-29 | M2 asks M8 (RequestNotice, with an action key) to tell the customer the outcome of a skip, pause or redirect, "not accepted: cutoff passed", and the outcome of an exception. M8 decides channel and wording (OQ-095). | M8 notice catalogue, M2-FR-03 to M2-FR-07, DEC-033 | Working assumption; closes a gap found at the Gate B review (2026-12-22) | AC-M2-27 |
