# M6 Operations: Technical Design

Status: Draft · Last updated: 2026-12-21 · Owner of facts: how it is built

**Logical design only.** No technology, platform, repository or database product is decided (T-M6-000). Everything is `Proposed`. Operations of M7 and M8 named below are not specified yet; their contracts are placeholders.

## Overview
```
 M4 events  -----+                         +--> M7 (credit, charge, deduction, held, cook payment)
 M5 events  -----+--> [Alert inbox] <--> operations app
 other modules --+          |                 +--> M2 (ApplyApprovedException)
                            v                 +--> M8 (notices)
 customer app --> [Case + Decision + Evidence snapshot + Change record]
 cook / rider app --> reply, contest                 ^
 M1: access check, lead, values ---------------------+
 M5/M4: GetDeliveryRecord, allocation history (read-only)
```

## Logical entities
| Entity | Fields | Rules |
|---|---|---|
| Alert | id; kind; related meal day or cook; state (open, acknowledged, resolved); raised at; handled by; note; count of repeats | One per cause; repeats are counted (M6-EC-12). |
| Case | id; meal day; customer; report type (not delivered, wrong, late); report time; photo reference; window result; remedy; safety flag; state | One remedy per meal day (M6-EC-01); links to the earlier case if repeated. |
| Reply | case; from (cook or rider); text; attachments; time | Append-only. |
| Decision | case; cause (cook, rider, platform, customer, or "undecided"); one-line reason (required); evidence snapshot; decided by; decided at; reason; superseded by | Never edited; a changed decision is a new Decision (M6-BR-02, M6-DEC-003). |
| Contest | case; by; time; state; reviewed by (lead); outcome | One review per contest; reviewer is not the user who decided (M6-BR-04). |
| Exception | subscription; day; requested by; decided by; reason; state; approval reference | Idempotent toward M2 and M7. |
| Change record | entity; entity id; who; when; field; old; new | Append-only; cannot be altered. |

## Contracts M6 offers (all Proposed)
| Operation | Input | Output | Caller | Notes |
|---|---|---|---|---|
| ReportIssue | meal day; type; photo; customer | case id; remedy applied or "awaiting acceptance" | customer app (via M2 entry) | Window and photo checked here (M6-FR-03 to 05). |
| ListAlerts / AcknowledgeAlert / ResolveAlert | filters; alert; note | alerts / state | operations app | Role check by M1. |
| AcceptReport / RefuseReport | case; reason | case state | operations app | W3. |
| DecideCause | case; cause; reason | decision | operations app | Freezes evidence (M6-FR-06). |
| SubmitReply | case; text; attachments | stored | cook or rider app | Only for her own meal. |
| ContestDecision | case | review opened | cook or rider app | Inside the period only. |
| ReviewContest | case; outcome; reason | new decision or upheld | lead | Not the deciding user. |
| ApproveException / RefuseException | request; reason | outcome | operations app | W8. |
| GetCase | case | fields by role | all roles | Role table in `spec.md`. |
| ListUndecidedCases | week | cases recorded as "undecided" | lead | Weekly list (DEC-029). |

## Contracts M6 uses (all Proposed, owned by other modules)
| Operation | Owner | Purpose |
|---|---|---|
| CheckAccess, GetLeadUsers, GetParameter | M1 | Role check; who is the lead (AC-M1-09); reporting window, contest period and other values. |
| GetDeliveryRecord; events MealDelivered, MealNotDelivered, DeliveryLate, DeliveryAtRisk | M5 | Evidence and triggers. |
| Allocation history; MealUnfulfilled; cook unavailable | M4 | Evidence and triggers. |
| RequestReplacementAllocation (name not set); event ReplacementAllocated or NoReplacementFound | M4 | M6 asks for a replacement for a wrong meal; M4 applies its existing rule and answers (DEC-029). |
| Replacement delivery task | M5 | Created by M5 from M4's reallocation, marked replacement and urgent (DEC-029). |
| ApplyApprovedException | M2 | Skip the day by exception. |
| Credit, charge, held deduction, release, cook payment (names not set) | M7 | M6 sends the remedy, the bearer, the case link and an action key, never an amount; M7 computes and applies it (DEC-031). |
| Notice to customer, cook, rider, operations | M8 | Delivery of notices and alerts (not specified). |

## Key flows
- **Report:** ReportIssue → window and photo check → remedy by rule → M7 told once (action key) → notice to customer → case waits for cause.
- **Replacement (wrong meal):** time check against the M4 limit → request to M4 → M4 allocates by its rule or answers "none" → M5 task (urgent) or "not charged" and customer told.
- **Cause:** DecideCause → evidence snapshot stored → M7 told the bearer → contest period starts.
- **Contest:** ContestDecision → deduction held → lead reviews → new decision or upheld → M7 told the final bearer and the release.
- **Exception:** ApproveException → M2, M7, M4 and M5 told → customer told.
- **Failure:** if M7 or M8 cannot receive, the message is retried and the case or alert shows "not delivered"; M6 never applies a remedy twice (M6-NFR-03).

## Cross-cutting
- **Access:** every operation checks M1 first; the role table is in `spec.md`.
- **Time:** all moments are kept in a universal standard and read in the business time zone of M1 (OQ-047). The window is counted from the delivery time recorded by M5.
- **Idempotency:** each report, decision, exception and settlement message carries an action key so a repeat is applied once.
- **Evidence:** the snapshot copies the times, allocation history and replies at the moment of decision (M6-DEC-003).
- **Privacy:** photos and replies are personal data; retention is open (OQ-046).
- **No technology** is named; message mechanism, storage and photo handling are for the architecture stage.

## Open design points
- Who computes amounts: M7 reads the values from M1, computes the amount and applies it; M6 sends no amount (M7-DEC-002, working assumption, DEC-031; M6-F-009 closed).
- The exact names of the M4 request and answer (set when the architecture stage and M4 design are final).
- Whether the reply and the photo are held by M6 or a shared store.

## DEC-035 design additions (2026-12-21)

Logical design only; no technology, repository or name is decided. All items are Proposed working assumptions (DEC-035, DEC-036, DEC-037), not approved rules. Values stay `[parameter]` and are read from M1. Requirements, acceptance criteria and tests are in the sections of the same name in the other module files.

| Requirement | Logical design (entities, operations, events, rules) | Security and privacy | Open point |
|---|---|---|---|
| M6-FR-20 | ExceptionDecision holds request, approver, reason (list or text), decided_at and entered_by_ops. Rule: if entered_by_ops, the approver is another account (CheckSeparation, M1). A per-customer count is checked against the limit `[parameter]`. Outputs go to M2, M7, M4 and M5 as in M6-FR-10. | Reasons are visible to operations only. | Over-limit outcome is one value, to be chosen (M6-F-015). |
| M6-FR-21 | CreditReview totals a customer's credits per month from M7 and records a flag above `[parameter]`. It never blocks a remedy. A list shows repeat allergy incidents per cook. | Operations only. | Cap (OQ-040). |
| M6-FR-22 | Alert gets acknowledged_by, acknowledged_at and escalated_to. A timer of `[parameter]` moves an unacknowledged alert to the lead and asks M8 to deliver the message. Two read views: DailyView and WeeklyUndecidedList. | Role-based reads. | Response times (OQ-081). |
| M6-FR-23 | CaseReply holds text, optional photo reference and received_at, with a late flag against `[parameter]`. The reviewer is not the decider (M6-BR-04). | Cook and rider see only their own cases. | None. |
| M6-FR-24 | CreateReport validates the window, requires a photo for a wrong-meal report, none for a late one, and at most `[parameter]` photos. | Photos readable by operations and the customer. | Photo retention (M5-F-018). |

Contract used (fix of M6-F-017, 2026-12-21): M6-FR-21 reads a customer's monthly compensation credits through M7's **GetCreditTotals** (M7-FR-27).

Events in the DEC-035 additions follow the platform rule M1-FR-021 (at least once, unique event key, de-duplicated by the receiver). No module restates it.
