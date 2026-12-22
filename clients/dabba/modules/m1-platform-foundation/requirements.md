# M1 Platform Foundation: Requirements

Status: Draft · Last updated: 2026-12-20 · Owner of facts: what the module must do and obey

Project-level items are linked by ID, not copied (`requirements/`). Approved project items this module serves: REQ-001, REQ-026, REQ-027, REQ-017 (scale), AC-007, AC-012, BR-016 (lead assignment). Held and Proposed: BR-007 (identity part; OQ-007).
Every `M1-` item below is **Proposed**: it is my wording of an approved project item, or a consequence of one, and waits for the user's confirmation (Gate A / B in `review.md`). Nothing here fixes a parameter value.

## Functional requirements
| ID | Requirement | Source | Status | Acceptance |
|---|---|---|---|---|
| M1-FR-001 | Every person who uses the platform has an account. A customer account is identified by phone number and email (starting proposal only). | REQ-001, BR-007 (identity part), OQ-007 | Proposed | AC-M1-11 |
| M1-FR-002 | Every account holds at least one role from: customer, cook, rider, operations user, operations lead. A finance role is added only if the user confirms it (OQ-031, OQ-043). | REQ-001, REQ-026, BR-016, D-030, D-031 | Proposed. The finance role and several roles per person are now covered by M1-FR-017 (DEC-035) | AC-M1-01 |
| M1-FR-003 | A user can use only the interface that belongs to their role: customer, cook, rider, or operations/admin. | REQ-001, AC-012 | Proposed | AC-M1-01, AC-012 |
| M1-FR-004 | For every request to see customer or cook information, the platform checks the user's role. Authorised operations users are allowed; every other role is denied, except the named visibility exceptions of M1-FR-005. | REQ-026, AC-007 | Proposed | AC-007, AC-M1-02 |
| M1-FR-005 | Task-based visibility is limited to the list in `spec.md` (role table): a cook sees the allergies and preferences of customers whose meals are allocated to her; a rider sees the delivery details of her assigned deliveries. Access ends when the assignment ends. | REQ-021, AC-004, REQ-008, DEC-019 | Proposed (working assumption, DEC-019; exact fields open: OQ-042) | AC-M1-03 |
| M1-FR-006 | A customer, cook or rider can see only their own account data and the data their task needs; never another person's. | REQ-026 | Proposed | AC-M1-04 |
| M1-FR-007 | Authorised users can assign and remove a role, including the designated lead who reviews contested compensation cases (BR-016). Who is authorised: administrators (M1-FR-013; working assumption, DEC-019; whether this is a separate role: OQ-043). | BR-016, REQ-026, OQ-037, DEC-019 | Proposed | AC-M1-05, AC-M1-09 |
| M1-FR-008 | The platform keeps one registry of configurable parameters. Every parameter named in REQ-027 is in it. Other modules read values from it; none hard-codes a value. | REQ-027, DEC-005 | Proposed | AC-M1-10 |
| M1-FR-009 | Each parameter value has a start date, the user who set it and the time it was set. Earlier values stay readable, so a past event can be explained with the value in force then. | REQ-027, BR-011, BR-012, BR-014 | Proposed | AC-M1-06 |
| M1-FR-010 | Changes to roles and to parameter values are recorded with who, what, when, old value and new value. | REQ-026, REQ-027, BR-011, OQ-032 | Proposed (open) | AC-M1-07 |
| M1-FR-011 | Only authorised users can change a parameter value (see M1-FR-013 for who and for the second approval). | REQ-027, DEC-019, OQ-032 | Proposed (working assumption, DEC-019) | AC-M1-08 |
| M1-FR-012 | When a parameter has no value, the platform answers "not set". It never supplies a default of its own. | REQ-027, DEC-005, project rule "do not assume values" | Proposed | AC-M1-12 |
| M1-FR-013 | Only a small named set of operations users (administrators) can change parameters and roles. A change to a money-related value (late credit, exception payment to the cook, payout day and deductions, platform charges, customer plans, referral reward) takes effect only after a second authorised person approves it. Nobody approves their own change or assigns themselves a role. | DEC-019, REQ-027, BR-011 | Proposed (working assumption, DEC-019; administrators and exact money group open: OQ-032) | AC-M1-13, AC-M1-14 |
| M1-FR-014 | The platform records each refused attempt to change a parameter or role, and each operations view of customer or cook personal data (who, which record, when; the log holds no personal data content). | DEC-019, REQ-026 | Proposed (working assumption, DEC-019) | AC-M1-15 |
| M1-FR-015 | Sign-in and accounts: customers self-register with a one-time phone code and a verified email; cook and rider accounts are created or approved by operations only; operations accounts are created by an administrator and need a second sign-in step and end when idle; changing a phone or email needs a code at the new one, and a lost one is handled by operations with the action recorded; code requests and failed attempts are limited; an administrator can deactivate any account. | DEC-019, REQ-001, BR-007 | Proposed (working assumption, DEC-019; client preference and session lifetimes open: OQ-044) | AC-M1-16, AC-M1-17, AC-M1-18 |
| M1-FR-016 | M1 offers a read-only operation, GetContactDetails, that returns the phone, email and language of an account and nothing else. Only M8 may call it; every other caller is refused. Added as a change after Gate A (DEC-033). | M8-FR-02, DEC-033 | Proposed (working assumption, DEC-033) | AC-M1-19 |

## Parameters the registry must hold
No value is set. "Source" shows why the parameter exists. The first group is named in REQ-027 (Approved, DEC-005). The second group is written as "[parameter]" in later approved rules or still open; whether they belong in the same registry needs the user's confirmation (OQ-047).

| Parameter | Used by (module) | Source | In REQ-027? |
|---|---|---|---|
| Lunch delivery deadline | M5, M6 | REQ-008, DEC-005 | Yes |
| Skip, pause and redirect cutoff (a clock time on an earlier day: time and number of days before; DEC-021) | M2 | BR-002, DEC-005, DEC-021 | Yes |
| Working days | M2, M4 | BR-004, DEC-005 | Yes |
| Referral reward | M2 | REQ-012, DEC-005 | Yes |
| Payout day | M7 | BR-005, DEC-005 | Yes |
| Payout deductions | M7 | BR-005, DEC-005 | Yes |
| Shared-subscription rules | M2 | REQ-005, DEC-005 | Yes |
| Customer plans | M2, M7 | DEC-005, OQ-028 | Yes |
| Platform charges | M7 | BR-010, DEC-005 | Yes |
| Platform payment to the cook for an approved late-cancellation exception | M6, M7 | BR-013, OQ-037 | Not named |
| Credit for a late meal | M7 | BR-014, OQ-040 | Not named |
| What counts as "late" (and as a delay for ops alerts) | M5, M6 | AC-030, OQ-036, OQ-040 | Not named |
| Reporting window for an issue (hours) | M6 | BR-015, OQ-040 | Not named |
| Contest period and the lead's target time | M6 | BR-016, OQ-040 | Not named |
| Free-trial length and number of meals | M2 | REQ-011, OQ-007 | Not named |
| Maximum length of a pause | M2 | REQ-019, OQ-035 | Not named |
| Latest time to attempt a replacement | M4 | OQ-065, DEC-025 | Not set; not yet a confirmed parameter (OQ-047) |
| How long room is held for a new subscription | M4 | OQ-067 | Not set; not yet a confirmed parameter (OQ-047) |
| List of delivery areas | M3, M4 | OQ-066, DEC-025 | Not set; the real areas are the client's |
| Time before pickup by which every delivery task must have a rider | M5 | OQ-071, DEC-027 | Not set; not yet a confirmed parameter (OQ-047) |
| Largest allowed difference between a rider phone's clock and the platform's | M5 | OQ-072, DEC-027 | Not set; not yet a confirmed parameter (OQ-047) |
| Wait before the rider app shows "not sent, retrying" | M5 | OQ-072, DEC-027 | Not set; not yet a confirmed parameter (OQ-047) |

## Non-functional requirements
| ID | Requirement (measurable where the client has given a number) | Source | Status |
|---|---|---|---|
| M1-NFR-01 | Deny by default: any action or information not explicitly allowed to a role is refused. | AC-007 | Proposed |
| M1-NFR-02 | Handles the launch scale: about 2,000 customer accounts and 15 cooks, plus riders and operations users (numbers not given; OQ-018), and does not block growth to 50 cooks. | REQ-017, DEC-004 | Proposed |
| M1-NFR-03 | Access checks and parameter reads stay available during lunch hours, when cooks, riders and operations work. The required availability figure is not set (OQ-032). | D-020, D-030, OQ-032 | Proposed (value open) |
| M1-NFR-04 | Phone numbers, emails, addresses and allergy data are personal data and are protected; classification, retention and the applicable law are not set (OQ-032, OQ-046). | REQ-004, OQ-032 | Proposed (values open) |
| M1-NFR-05 | Parameter and role changes cannot be altered or deleted after being recorded. | BR-011 | Proposed |
| M1-NFR-06 | Time-of-day parameters (lunch deadline, cutoff) are read in one stated time zone. The time zone is not stated (OQ-047). | D-005, D-014 | Proposed (value open) |
| M1-NFR-07 | Languages and accessibility of the sign-in and admin screens: parked until OQ-022 is answered. | OQ-022, OQ-032 | Parked |

## Business rules
| ID | Rule | Source | Status | Confirmed by |
|---|---|---|---|---|
| BR-007 (project) | A customer can use the free trial only once; identity is checked by phone number and email as a starting proposal. M1 only supplies the identity; the rule lives in M2. | D-025, OQ-007 | Proposed (held) | |
| BR-016 (project) | "Who is the lead is a configured assignment": M1 holds that assignment. | OQ-009, DEC-012 | Approved | User (chat, 2026-12-20) |
| M1-BR-01 | A role grants only what the spec lists for it; no permission exists unless written. | AC-007 | Proposed | |
| M1-BR-02 | No module may hard-code a value that REQ-027 lists as configurable. | REQ-027 | Proposed | |
| M1-BR-03 | M1 never invents a value for a parameter that has none. | project rule, DEC-005 | Proposed | |

## Edge cases
| ID | Situation | Expected behaviour | Source | Status |
|---|---|---|---|---|
| M1-EC-01 | A parameter has no value yet (at the moment every value is undecided). | M1 answers "not set" (M1-FR-012). What each consuming module does then is decided in that module's spec; not defined here. | REQ-027 | Proposed |
| M1-EC-02 | One person needs two roles (a cook who is also a customer, an operations user who is also the lead). | Not defined (OQ-043). The design must allow several roles on one account so the answer can go either way. | OQ-043 | Open |
| M1-EC-03 | A second account is created with a phone number or email already in use. | Refused for customer accounts. This goes beyond BR-007, which covers only the free trial, and is my proposal; confirm it with OQ-044 and OQ-007. Flatmates and families sharing one subscription are handled in M2 (OQ-020). | EC-007, OQ-007 | Proposed |
| M1-EC-04 | A parameter value is changed while bookings or open cases already exist (for example the cutoff moves). | Not defined (OQ-045). Dated values (M1-FR-009) make either answer possible. | OQ-045 | Open |
| M1-EC-05 | The only holder of the lead role, or the only operations user, is removed or unavailable. | Not defined. Proposed: the platform refuses to remove the last holder of the lead role, so a contested case (BR-016) always has a reviewer. | BR-016, OQ-037 | Proposed (open) |
| M1-EC-06 | A user's role is removed while they are using the app. | Access stops at their next request. | REQ-026 | Proposed |
| M1-EC-07 | A user loses access to their phone or email, or asks for their account to be closed. | Lost phone or email: handled as in M1-FR-015 (code at the new contact, or operations verifies the person and the action is recorded; working assumption, DEC-019). Closing an account on request: not defined (OQ-046). | DEC-019, OQ-046 | Proposed (closure open) |
| M1-EC-08 | A user with an unauthorised role asks for customer or cook information. | Denied, and the answer does not reveal whether the person exists. | AC-007 | Proposed |

## Out of scope / parked
- Free-trial, referral, plan and subscription logic (M2); money, credits and payouts (M7); delivery and alert logic (M5, M6); messages (M8).
- Finance users' application (OQ-031). Languages and platforms (OQ-022). Account recovery, suspension and deletion (OQ-044, OQ-046).
- Anything not stated by the client for the first launch (OQ-033).

## DEC-035 working assumptions (added 2026-12-21)

These are working assumptions from DEC-035 and DEC-037, not approved business rules. Values stay `[parameter]`. Source details: `OPEN_QUESTIONS.md`, section "Proposed recommendations for the Open questions".

| ID | Requirement | Source | Status | Acceptance |
|---|---|---|---|---|
| M1-FR-017 | The roles are customer, cook, rider, operations user, lead, administrator and finance. One person may hold several roles. Holding several roles never lets a person approve her own change (DEC-019) or review a case she decided (M6-BR-04). | OQ-043, DEC-019, M6-BR-04 | Working assumption (DEC-035) | AC-M1-20 |
| M1-FR-018 | A changed configurable value applies from the date it is set. It does not change a booking, case or alert that is already open. The old value and the date it applied are kept. | OQ-045, REQ-027 | Working assumption (DEC-035) | AC-M1-21 |
| M1-FR-019 | A user can close her account. Financial and case records are kept for `[parameter]`; after that, personal data is anonymised. An administrator can still deactivate any account (DEC-019). | OQ-046 | Working assumption (DEC-035; the period and the applicable law are a project-owner matter) | AC-M1-22 |
| M1-FR-020 | M1 holds every new configurable value listed in the table below, each "Not set" until the owner sets it. The business time zone and the currency are `[parameter]`; neither is assumed. | OQ-047, REQ-027, DEC-005 | Working assumption (DEC-035) | AC-M1-23 |

### New parameters introduced by DEC-035 (all Not set)

| Parameter | Used by | Source |
|---|---|---|
| Business time zone and currency | every module | OQ-047 |
| Retention period for financial and case records | M1-FR-019 | OQ-046 |
| Longest pause of a subscription | M2-FR-19 | OQ-035, OQ-051 |
| Number of photos allowed in a customer report | M2-FR-25, M6-FR-24 | OQ-084 |
| Deadline for a cook to change her capacity | M3-FR-20 | OQ-059 |
| Notice a cook gives when unavailable | M3-FR-21 | OQ-060 |
| Number of steel boxes allowed per customer | M5-FR-22 | OQ-073 |
| Minutes after the lunch deadline that make a meal late | M5-FR-23, M6 | OQ-036, OQ-076 |
| Lead time of the early warning before pickup | M5-FR-23 | OQ-036, OQ-076 |
| Limit of late-cancellation exceptions per customer | M6-FR-20 | OQ-037, OQ-082 |
| Valid reasons for an exception (a configurable list) | M6-FR-20 | OQ-082 |
| Response time for an alert | M6-FR-22 | OQ-081 |
| Time a cook or rider has to reply to a case | M6-FR-23 | OQ-083 |
| Monthly credit total per customer that triggers a review (new rule) | M6-FR-21 | OQ-040, OQ-085 |
| Minimum cook payout | M7-FR-23 | OQ-089 |
| Languages of notices | M8-FR-18 | OQ-095 |
| Retention of the notification delivery log | M8-FR-19 | OQ-096 |

### Added by the DEC-035 fixes (2026-12-21)

| ID | Requirement | Source | Status | Acceptance |
|---|---|---|---|---|
| M1-FR-021 | **Event delivery rule for the whole platform.** Every event one module sends to another is delivered at least once and carries a unique event key. The receiver keeps the keys it has handled and ignores a repeat, so a repeated event changes nothing. A receiver decides from the state of the record, not from the order of arrival (M4-FR-14, M8-FR-11 already say this for M4 and M8). Every module's events follow this rule; none restates it. | X-10, M4-FR-14, M8-FR-11, M8-NFR-03 | Working assumption (DEC-035, fix of 2026-12-21) | AC-M1-24 |

### Added by DEC-044 (2026-12-22)

| ID | Requirement | Source | Status | Acceptance |
|---|---|---|---|---|
| M1-FR-022 | M1 records, for each account, the consent and the notice shown (which text, which version, when). A user can withdraw consent; a withdrawal is recorded and stops the processing it covered. The wording and the legal basis are decided with an adviser. | P-3, OQ-106, OQ-046 | Working assumption (DEC-044); not legal advice | AC-M1-25 |
| M1-FR-023 | M1 keeps an incident record for a personal-data breach (what, when found, who is affected, what was done) and alerts the administrators. Affected users are told through M8 as an essential notice (M8-FR-21). | P-3, OQ-106 | Working assumption (DEC-044); not legal advice | AC-M1-26 |
