# M1 Platform Foundation: Specification

Status: Draft · Last updated: 2026-12-20 · Owner of facts: expected behaviour and acceptance

All content is `Proposed`. Open points are marked with their OQ. Project-level criteria AC-007 and AC-012 apply and are not repeated here.

## Overview
M1 knows who each user is, which role they hold, what that role may see and do, and which value each configurable parameter has. The four apps and all other modules ask M1 instead of deciding these things themselves.

## Actors
- Customer, cook, rider: ordinary users with their own interface (REQ-001).
- Operations user: authorised to see customer and cook information (REQ-026).
- Operations lead: an operations user who is also the designated reviewer of contested cases (BR-016).
- Finance user: not confirmed (OQ-031, OQ-043).
- Other modules: ask M1 for access decisions, parameter values and role lookups.

## Workflows
### W1 Create an account and receive a role
1. Trigger: a customer signs up on their own; for a cook or rider, operations creates or approves the account; for operations users, an administrator creates it (M1-FR-015, DEC-019).
2. Steps: customer: a one-time code is sent to the phone and the email is verified; an account is created and the customer role assigned. Cook, rider, operations: the account is created by the authorised person and the role assigned. Operations users sign in with a second step.
3. Outcome: the account can use the interface of its role and nothing else.
4. Failure / alternative: phone number or email already in use, customer account → refused (M1-EC-03). Too many code requests or failed attempts → blocked for a time. A lost phone or email: a code at the new contact, or operations verifies the person and the action is recorded. Still open: vetting of cooks and riders, session lifetimes, the client's sign-in preference (OQ-044).

### W2 Check access (used by every request)
1. Trigger: a user asks for information or an action in any app.
2. Steps: the platform finds the user's roles and compares the request with the role's permission list (below).
3. Outcome: allowed or denied. Anything not listed is denied (M1-NFR-01).
4. Failure: if the role cannot be determined the request is denied. A denial gives no detail about the person or record asked for (M1-EC-08).

### W3 Assign or remove a role
1. Trigger: an authorised user changes a role, including the lead assignment (BR-016).
2. Steps: the change is made, effective for the user's next request (M1-EC-06), and recorded with who, what and when.
3. Outcome: the user's access changes; the lead list seen by M6 changes.
4. Failure: a person without authority is refused. Removing the last lead is refused (M1-EC-05, Proposed). Who is authorised: administrators (M1-FR-013, DEC-019); who they are: OQ-032; separate role or not: OQ-043.

### W4 Set or change a parameter value
1. Trigger: an administrator proposes a value and a start date for a named parameter.
2. Steps: for a money-related value, a second authorised person approves it first (never the proposer); then the value is saved as a new dated value; the earlier value is kept; the change is recorded.
3. Outcome: modules reading the parameter get the value in force at the time asked.
4. Failure: unauthorised user → refused, value unchanged, attempt recorded. Value of the wrong kind (for example text for a time) → refused. Effect on bookings already made: not defined (OQ-045).

### W5 Read a parameter (used by other modules)
1. Trigger: a module needs a value, for example M2 needs the cutoff.
2. Steps: the module asks for the parameter and the moment it cares about (now, or the time of a past event).
3. Outcome: the value in force then, or "not set" (M1-FR-012).
4. Failure: unknown parameter name → error naming the parameter; no default is returned.

## Behaviour rules
- M1-BR-01 to M1-BR-03 (see `requirements.md`); BR-016 for the lead assignment; REQ-027 for parameters.
- A role never grants more than the table below. A change to the table is a requirements change (change control, methodology §4).

### Role and permission summary (Proposed; confirm with OQ-042, OQ-043)
| Role | Interface (REQ-001) | May see or do (starting proposal) | Basis |
|---|---|---|---|
| Customer | Customer app | Own account, subscription and orders; a cook's public profile (name, menu, ratings), not her phone or exact kitchen address | M1-FR-006, DEC-019 |
| Cook | Cook app | Own account; for meals allocated to her: customer display name, meal and quantity, allergies and preferences. Not phone, email, full address, payment data or other customers. | REQ-021, AC-004, DEC-019 |
| Rider | Rider app | Own account; for her assigned deliveries: customer display name, delivery address, handover instruction, a way to reach the customer (preferably without showing the number); the pickup kitchen and cook name. Not allergies or payment data. | REQ-008, REQ-024, DEC-019 |
| Operations user | Operations/admin app | All customer and cook information (REQ-026); handles alerts and compensation cases (M6). Each view of personal data is recorded. | REQ-026, REQ-015, BR-016, DEC-019 |
| Operations lead | Operations/admin app | Everything an operations user can, plus review of contested cases | BR-016 |
| Administrator (a named operations user) | Operations/admin app | Creates operations accounts; assigns roles; sets parameters; approves a second person's money-related change | DEC-019, M1-FR-013 |
| Finance | Not decided | Not decided | OQ-031 |

Access ends when the assignment ends. The table is a working assumption (DEC-019); the exact fields wait for the client (OQ-042). AC-007 was reworded to match (DEC-019).

## States and transitions
| From | Event | To | Conditions |
|---|---|---|---|
| Account created | Role assigned | Active | At least one role (M1-FR-002) |
| Active | All roles removed | Without access | Access denied from the next request |
| Active | Suspend or close | Not defined | OQ-046 |
| Parameter value: scheduled | Start date reached | In effect | |
| Parameter value: in effect | A newer value reaches its start date | Superseded (still readable) | M1-FR-009 |

## Acceptance criteria
Module-level criteria. AC-007 and AC-012 (project level) are not repeated.

| AC id | Criterion (Given / When / Then) | Covers |
|---|---|---|
| AC-M1-01 | Given a user whose roles do not include operations, When the user requests the operations/admin interface or one of its actions, Then the platform refuses. The same applies between customer, cook and rider interfaces. | M1-FR-002, M1-FR-003 |
| AC-M1-02 | Given a request with no matching permission for the user's role, When the platform checks access, Then it is denied, and the refusal does not reveal whether the person or record exists. | M1-FR-004, M1-NFR-01, M1-EC-08 |
| AC-M1-03 | Given a cook is assigned a customer's meal, When she views it, Then she sees the allergies and preferences and no other profile data of the customer (working assumption, DEC-019; exact fields wait for the client, OQ-042). | M1-FR-005, REQ-021 |
| AC-M1-04 | Given two customers, When one asks for the other's account data, Then it is denied. The same holds for cooks and riders. | M1-FR-006 |
| AC-M1-05 | Given an authorised user assigns a role to an account, When that user next sends a request, Then access follows the new role; given the role is removed, Then access stops at the next request. | M1-FR-007, M1-EC-06 |
| AC-M1-06 | Given a parameter has value A until date D and value B from D, When a module asks for the value at a time before D, Then it gets A; at or after D it gets B. | M1-FR-009 |
| AC-M1-07 | Given a role or parameter is changed, When the change is saved, Then a record shows who, what, when, old value and new value, and the record cannot be edited. | M1-FR-010, M1-NFR-05 |
| AC-M1-08 | Given a user without parameter-change authority, When the user tries to change a value, Then the change is refused and the value is unchanged (who is authorised: administrators, DEC-019; who they are: OQ-032). | M1-FR-011 |
| AC-M1-09 | Given the lead role has been assigned to one or more users, When another module asks who holds the lead role, Then it receives exactly those users. | M1-FR-007, BR-016 |
| AC-M1-10 | Given a parameter listed in REQ-027, When its value is changed, Then the consuming module uses the new value for events after the start date without any change to its own configuration or release. | M1-FR-008, M1-BR-02 |
| AC-M1-11 | Given a customer account exists for a phone number or email, When a second customer account is created with the same phone number or email, Then it is refused (held with BR-007 and OQ-007, OQ-044). | M1-FR-001, M1-EC-03 |
| AC-M1-12 | Given a parameter with no value, When a module reads it, Then the answer is "not set" and no default value is supplied. | M1-FR-012, M1-BR-03, M1-EC-01 |
| AC-M1-13 | Given an administrator proposes a change to a money-related value, When no second authorised person has approved it, Then the value does not take effect; after a different authorised person approves it, it takes effect from its start date. | M1-FR-013 |
| AC-M1-14 | Given a user proposed a change or a role assignment, When the same user tries to approve it or assign a role to themselves, Then it is refused. | M1-FR-013 |
| AC-M1-15 | Given a refused change attempt or an operations user viewing customer or cook personal data, When it happens, Then a record shows who, which record and when, and holds no personal data content. | M1-FR-014 |
| AC-M1-16 | Given a person without an account, When they try to self-register as a cook, rider or operations user, Then it is refused; only an authorised person can create those accounts. | M1-FR-015 |
| AC-M1-17 | Given an operations account, When the user signs in, Then a second step is required; and given the session has been idle, Then it ends. The idle time is a value set at design (OQ-044). | M1-FR-015 |
| AC-M1-18 | Given repeated code requests or failed sign-in attempts, When the limit is reached, Then further attempts are blocked for a time; given an administrator deactivates an account, Then its access stops at the next request. The limit values are set at design. | M1-FR-015, M1-EC-06 |
| AC-M1-19 | Given the operation GetContactDetails, When M8 calls it for an account, Then it returns that account's phone, email and language and nothing else; given any other caller, Then it is refused and the refusal is recorded; given an account with no contact detail, Then it says so. | M1-FR-016 |

## Not covered yet
- Client confirmation of the sign-in model, vetting of cooks and riders, session lifetimes and limit values (OQ-044); suspension and deletion (OQ-046).
- Exact fields per role, finance role, multi-role accounts (OQ-042, OQ-043).
- Who the administrators are and the exact money-related group; retention; availability figure; applicable law (OQ-032).
- Effect of a parameter change on existing bookings (OQ-045); time zone and the extra parameters (OQ-047).

## DEC-035 working assumptions: acceptance criteria (added 2026-12-21)

| ID | Criterion | Covers |
|---|---|---|
| AC-M1-20 | Given a user with both operations and administrator roles, When she tries to approve a money-related change she made, Then it is refused; When she assigns herself a role, Then it is refused. A person with several roles sees only what each role allows. | M1-FR-017 |
| AC-M1-21 | Given a parameter changed on a date, When a booking, case or alert opened before that date is processed, Then the old value applies to it; When a new one is opened, Then the new value applies; the history shows both. | M1-FR-018 |
| AC-M1-22 | Given a user who closes her account, When the retention period `[parameter]` has not passed, Then her financial and case records stay; When it has passed, Then her personal data is anonymised and the records stay unlinked. | M1-FR-019 |
| AC-M1-23 | Given a parameter that is Not set, When a module needs it, Then no default is used and operations is alerted; the time zone and currency are not assumed. | M1-FR-020 |
| AC-M1-24 | Given an event sent twice with the same key, When the receiver handles both, Then the second changes nothing; Given two events that arrive in the reverse order, Then the result matches the order of the record's states. | M1-FR-021 |
| AC-M1-25 | Given a user who gave consent, Then the text version and the time are recorded; When she withdraws it, Then the withdrawal is recorded and the covered processing stops. | M1-FR-022 |
| AC-M1-26 | Given a breach is recorded, Then administrators are alerted and the affected accounts get an essential notice through M8. | M1-FR-023 |
