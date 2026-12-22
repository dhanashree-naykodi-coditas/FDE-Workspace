# M1 Platform Foundation: Technical Design

Status: Draft · Last updated: 2026-12-20 · Owner of facts: how it is built

**Logical design only.** No technology, platform, repository or database product is decided (project rule; OQ-022). Names below are logical. The technology choice belongs to the project architecture stage (`architecture/`, not started) and must not contradict this document. All content is `Proposed`.

## Architecture summary
M1 is a small shared capability, not a separate product. Five logical parts:

```
 Apps (customer, cook, rider, operations/admin)  +  Modules M2..M8
                 |                                      |
        [Access decision] <---- asks ----> [Parameter registry]
                 |                                      |
        [Roles and assignments]                 [Dated parameter values]
                 |                                      |
        [Accounts and identity]                         |
                 \______________ [Change record] ______/
```

Every request goes through the access decision (W2). Modules read parameters through the registry (W5). Every change to a role or a parameter goes to the change record.

## Components and responsibilities
| Component | Repo | Responsibility |
|---|---|---|
| Accounts and identity | not decided | Holds accounts and the identifiers (phone, email) used to recognise a person (M1-FR-001). |
| Roles and assignments | not decided | Fixed list of roles; who holds which role; lead assignment (M1-FR-002, M1-FR-007). |
| Access decision | not decided | One place that answers allow or deny from role, action and information type, default deny (M1-FR-004, M1-NFR-01). |
| Parameter registry | not decided | Named parameters with dated values and "not set" (M1-FR-008, 009, 012). |
| Change record | not decided | Append-only record of role and parameter changes (M1-FR-010, M1-NFR-05). |

## Data / database changes
Logical entities (checked against `checklists/database.md`). Field lists are a starting point; the client has not given data requirements, so fields beyond phone and email are marked "to confirm".

| Entity | Fields | Rules |
|---|---|---|
| Account | account id; phone; email; status; created at; display name (to confirm) | Phone and email unique among customer accounts (starting proposal, M1-EC-03). No account data for finance or others is assumed. |
| Role | fixed list: customer, cook, rider, operations user, operations lead (finance to confirm) | Changing the list is a requirements change. |
| Role assignment | account id; role; assigned by; from; to (optional) | An account has at least one active assignment to have access; several allowed (M1-EC-02 stays open). |
| Permission rule | role; action; information type; condition (for example "assigned to this cook") | Explicit allow only; anything missing is denied. Filled from the spec role table (working assumption, DEC-019; exact fields wait for the client, OQ-042). |
| Parameter | name; description; kind of value (time of day, hours, whole number, list of days, amount, text; and "time of day on a day N days before", needed for the M2 cutoff, DEC-021); owner module; scope (see below) | The kind of value is checked when a value is saved. |
| Parameter value | parameter; value; effective from; proposed by; approved by (money-related values); set at; state (pending, in effect, superseded) | Never overwritten: a change adds a row (M1-DEC-003). Value in force = latest row with effective-from not after the time asked. |
| Change record | what changed; old value; new value; who; when | Append-only (M1-NFR-05). |

Design points:
- **Scope of a parameter.** Whether a parameter can differ per cook or per area (OQ-004 asks it for the cutoff) is not decided. The design keeps a single global value per parameter and a scope field that stays empty until the client answers. Adding scope later is a change, not a rebuild.
- **Time.** Store moments in a universal time standard and read time-of-day parameters in one stated business time zone (OQ-047). The "business day" for cutoffs follows that zone.
- **Money.** M1 stores no money amounts of its own, but amount parameters (late credit, exception payment) are held with an explicit currency. The currency is not stated by the client (OQ-047).
- **Personal data.** Phone, email, addresses and allergy data are personal. Retention and deletion are not decided (OQ-032, OQ-046); the design does not hard-delete anything until they are.
- **Deletion.** Accounts are never deleted by default; an inactive status is used until OQ-046 is answered (Proposed).

## API contracts
Logical operations other modules and the four apps call. Technology-neutral; shared contracts are also listed in `DEPENDENCIES.md`. All Proposed.

| Operation | Input | Result | Callers | Errors and notes |
|---|---|---|---|---|
| CheckAccess | user; action; information type; subject (optional) | allow or deny, with a reason code for logs only | all modules, all four apps | Read-only, safe to repeat. A denial carries no detail about the subject (M1-EC-08). |
| GetParameter | parameter name; moment (default: now) | value in force, or `not set` | M2 to M8 | Unknown name → error. Never returns a default (M1-BR-03). Read-only. |
| ListAccountsWithRole | role | accounts holding it | M6 (lead), M8 (alert recipients) | Caller must itself be authorised. |
| GetContactDetails | account | phone, email, language of that account, nothing else | M8 only | Read-only; any other caller is refused and recorded. Change after Gate A (DEC-033). |
| FindCustomerByIdentifier | phone or email | yes or no (a match exists), never a profile | M2 (trial check), account creation | Only for authorised internal callers. |
| AssignRole / RemoveRole | account; role | done or refused | operations/admin app | Administrators only (M1-FR-013); never to oneself. Refuses removal of the last lead (M1-EC-05). Recorded in the change record. |
| ProposeParameterValue | parameter; value; effective from | pending approval, or in effect at once for a value outside the money-related group | operations/admin app | Administrators only. Checks the kind of value. Refused attempts are recorded (M1-FR-014). |
| ApproveParameterValue | pending change | done or refused | operations/admin app | A different authorised person than the proposer (M1-FR-013). Adds a dated value; recorded. |
| RecordPersonalDataView | user; record; time | recorded | M2 to M6 and the apps when an operations user opens customer or cook personal data | Holds no personal data content (M1-FR-014). |
| CreateAccount / DeactivateAccount | role; identifiers | done or refused | sign-up, operations/admin app | Cook, rider and operations accounts only by an authorised person; deactivation stops access at the next request (M1-FR-015). |

Idempotency: ProposeParameterValue, ApproveParameterValue and AssignRole must give the same result if sent twice with the same input (a repeated request must not add a duplicate value or role). Versioning and rate limits are left to the architecture stage.

## Key flows
- **Access:** app → CheckAccess → allow → module returns data; deny → app shows a plain refusal.
- **Cutoff check (example of a consumer):** M2 receives a skip request → GetParameter(cutoff, time of the meal day) → compares → accepts or applies BR-012 (the meal counts as received).
- **Parameter change:** administrator → ProposeParameterValue → kind check → (money-related value: a different authorised person → ApproveParameterValue) → new dated value saved → change record written. Earlier events keep being explained by the earlier value.
- **Failure:** if M1 cannot answer CheckAccess the request is denied (fail closed). If GetParameter cannot answer, the calling module must not guess a value; its own spec decides what the user sees. Availability target: OQ-032.

## Security and privacy notes
Findings are in `review.md` (`M1-F-*`). Summary:
- Default deny and one central check are the main controls.
- The ability to change parameters and roles is high impact: it changes money outcomes (cutoff, credits, payouts). Working assumption (DEC-019): named administrators, a second approver for money-related values, no self-approval, refused attempts and operations views of personal data recorded (`M1-F-003`).
- Sign-in model per DEC-019 (phone code, invite-only cook and rider accounts, second step for operations, rate limits); session lifetimes and limit values are set at design (`M1-F-002`).
- No secrets or personal data in logs; the change record holds user ids, not contact details.
- Applicable data-protection law not yet identified with the client (`M1-F-007`).

## Decisions and alternatives
See `decisions.md` (`M1-DEC-001` to `M1-DEC-004`). Project-level decisions stay in `DECISIONS.md`.

## DEC-035 design additions (2026-12-21)

Logical design only; no technology, repository or name is decided. All items are Proposed working assumptions (DEC-035, DEC-036, DEC-037), not approved rules. Values stay `[parameter]` and are read from M1. Requirements, acceptance criteria and tests are in the sections of the same name in the other module files.

| Requirement | Logical design (entities, operations, events, rules) | Security and privacy | Open point |
|---|---|---|---|
| M1-FR-017 | RoleAssignment allows several rows per account (account, role, assigned by, date). The finance role is added to the role list. A separation check works on the account, not the role: the approver of a change is not its requester, and the reviewer of a case is not its decider (M6-BR-04), even when one account holds several roles. A new internal operation CheckSeparation (name not set) is offered to M6, M7 and the parameter flow. | The check is recorded when it refuses (M1-FR-014). | Which roles may be combined is not limited. |
| M1-FR-018 | Each parameter value has an effective-from date. GetParameter gets an "as of" date; a caller passes the date of the booking, case or alert it works on. Old values and their dates stay readable. | Changes follow the second-approver rule (DEC-019). | None. |
| M1-FR-019 | AccountClosure moves an account from active to closed. A RetentionRule keeps financial and case records for `[parameter]`, then anonymises personal fields (name, phone, email, addresses, photos) and keeps amounts and links under an anonymous key. Deactivation by an administrator stays (DEC-019). | Anonymisation cannot be undone. Closing needs a sign-in code. Each operations view of personal data is recorded. | The period and the applicable law (OQ-046, M1-F-019). |
| M1-FR-020 | Each new parameter is registered with its owner module and state "Not set". Reading an unset value returns no default and raises a ParameterNotSet event to M6. | Only administrators set values; money values need a second approver. | Time zone and currency stay `[parameter]` (X-9). |
| M1-FR-021 | Every inter-module event carries an event key. A receiver keeps a table of handled keys and ignores repeats; it decides from the state of the record. One shared rule, written once here. | Keys hold no personal data. | None. |

New contract (fix of M1-F-021, 2026-12-21): **CheckSeparation** (name not set), offered by M1 to M6, M7 and the parameter flow. Input: requester account, deciding account, kind of check. Result: allowed or refused with the reason. It is a change after M1 Gate A, recorded in DEPENDENCIES.md.

Events in the DEC-035 additions follow the platform rule M1-FR-021 (at least once, unique event key, de-duplicated by the receiver). No module restates it.

## DEC-044 design additions (2026-12-22)

| Requirement | Logical design | Security and privacy | Open point |
|---|---|---|---|
| M1-FR-022 | ConsentRecord (account, text version, given_at, withdrawn_at); a processing purpose references its consent. | Append-only. | Legal basis and wording (OQ-106). |
| M1-FR-023 | IncidentRecord (what, found_at, affected accounts, actions); raises an administrator alert and a notice request to M8. | Access limited to administrators. | Reporting duties (OQ-106). |

Events follow M1-FR-021.

Contract consumed (added at the Gate B review of 2026-12-22): M1 asks M8 to send sign-in and change-of-contact codes through SendVerificationCode (the M8 design lists it for M1); locally the code goes to the message sink (`architecture/local-development.md`). No change to M1's rules.
