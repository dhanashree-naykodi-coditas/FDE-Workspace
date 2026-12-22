# M6 Operations: Requirements

Status: Draft · Last updated: 2026-12-21 · Owner of facts: what the module must do and obey

Project items are linked by ID, not copied. Approved items M6 serves: REQ-013, REQ-015, REQ-026, BR-001, BR-008, BR-012, BR-013, BR-014, BR-015, BR-016, BR-017, AC-014, AC-018 to AC-024, AC-026, AC-027, AC-033, EC-001, EC-002, EC-008, DEC-012, DEC-013, DEC-019, DEC-021.
Every `M6-` item is **Proposed** except M6-BR-04, which the user approved on 2026-12-21 (DEC-029); the rest is my wording of an approved item or a consequence of one, and the DEC-029 items are working assumptions the client has not confirmed. Nothing here sets a value.

## Functional requirements
| ID | Requirement | Source | Status | Acceptance |
|---|---|---|---|---|
| M6-FR-01 | M6 keeps an alert for each thing operations must act on, and an inbox that lists them. Each alert has a state: open, acknowledged by an operations user, resolved with a note. Alerts about the same meal are shown together. | REQ-015, AC-014, D-030 | Proposed (channel, who must act, how fast: OQ-081, OQ-018) | AC-014, AC-M6-01 |
| M6-FR-02 | M6 raises an alert for a delay, a missing meal, a cook becoming unavailable and a delivery issue, from the events of M4 and M5. It also lists the alerts the other modules raise (menu not published, an unset parameter, a redirect outside a cook's areas, unassigned or unsent deliveries). | AC-014, M4-FR-08, M5-FR-07, M5-FR-08 | Proposed (what counts as a delay: OQ-036) | AC-014, AC-M6-02 |
| M6-FR-03 | A customer can report a delivered meal day as not delivered, wrong (with a photo) or late, within the reporting window. M6 creates a case holding the report, its time, the delivery record (M5) and the allocation (M4). | REQ-013, BR-014, BR-015 | Proposed (report details: OQ-084; window value: OQ-040) | AC-M6-03 |
| M6-FR-04 | For a report within the window the remedy is automatic. Not delivered: accepted, not charged, credited. Wrong with a photo: a replacement if there is time before the delivery deadline, otherwise not charged. Late: a fixed credit. Both wrong and late: the larger remedy only. Credits go to the advance balance only. M6 decides which remedy applies and tells M7. | AC-019, AC-020, AC-021, BR-014 | Proposed (working assumption for the replacement, DEC-029; amounts and "late": OQ-040, OQ-036) | AC-019, AC-020, AC-021, AC-M6-04 |
| M6-FR-05 | A wrong-meal report without a photo, or any report after the window, is not paid automatically. It goes to an operations user, who may accept it and give the remedy. | BR-015, AC-022 | Proposed | AC-022, AC-M6-05 |
| M6-FR-06 | Any operations user can decide the cause of a case: cook, rider, platform or customer. M6 stores the cause, a frozen copy of the evidence (the cook's ready time, the rider's pickup and delivery times, the allocation history, the replies), and the deciding user. If the cook did not mark "ready", the decision uses the remaining records. The app shows evidence-order guidance (recorded times, photo against the published menu and diet declaration, address, allocation history, replies). The user picks one of the four causes and writes one line saying which evidence decided it. If the cause cannot be decided, the case is recorded as "undecided" and the platform bears the cost; undecided cases are listed for the lead weekly. | BR-016, BR-017, AC-023, AC-027, EC-008, DEC-029 | Proposed (working assumption, DEC-029; the delay figure OQ-036 and whether the client accepts the platform bearing an undecided case: OQ-080) | AC-023, AC-027, AC-M6-06 |
| M6-FR-07 | When a case needs a cause, M6 asks the cook and the rider concerned for their reply and stores each reply with its time. A missing reply does not block the decision. | BR-016, EC-008 | Proposed (form, evidence uploads, time to reply: OQ-083) | AC-M6-07 |
| M6-FR-08 | After a cause is decided M6 tells M7 who bears the cost: the cook (a deduction from her weekly payout), the platform (platform-caused and, for now, rider-caused), or nobody (customer-caused: no compensation). The rider's fault is still recorded. M6 keeps the link between the case, the decision and the remedy. | BR-008, AC-026, AC-033 | Proposed (rider deduction: OQ-038) | AC-026, AC-033, AC-M6-08 |
| M6-FR-09 | A cook or rider can contest a decision within the contest period. A designated lead, taken from M1, reviews it and upholds or changes it. The cook's deduction is held until the lead decides. After the period the decision is final. The lead is not the person who made the decision. | BR-016, AC-024, AC-032 | Proposed (period, the lead's target time, who is the lead: OQ-040, OQ-037; independence: OQ-083) | AC-024, AC-032, AC-M6-09 |
| M6-FR-10 | When a customer's late skip request needs an exception, an operations user approves or refuses it with a reason. If approved, M6 tells M2 (the day becomes skipped by exception) and M7 (not charged; the platform pays the cook). | BR-012, BR-013, EC-001, EC-002, AC-018 | Proposed (who approves, valid reasons, a limit per customer, the cook payment: OQ-037, OQ-082) | AC-018, AC-M6-10 |
| M6-FR-11 | An allergy or Jain wrong meal is marked a safety incident: an urgent alert, not only a money case. The number of incidents per cook is shown so repeat incidents can be reviewed by operations. | DEC-021, OQ-039 | Proposed (consequences and wording: OQ-039, OQ-085) | AC-M6-11 |
| M6-FR-12 | Every change to an alert or a case is recorded: who, what, when, old and new value. The record cannot be altered. A decision is never edited; a changed decision is a new entry. | BR-011, BR-016, M1-FR-010 | Proposed | AC-M6-12 |
| M6-FR-13 | Operations users and the lead see alerts and cases. A cook or rider sees only cases about her own meals and her own reply and contest. A customer sees her own report and its outcome. Finance (M7) reads the case, decision and remedy link. Fields follow the M1 role table. Each operations view of personal data is recorded by M1. | REQ-026, DEC-019, AC-033 | Proposed | AC-M6-13 |
| M6-FR-14 | M6 reads every configurable value from M1 and hard-codes none. A value that is "not set" gets no default; operations is alerted. | REQ-027 | Proposed (not yet confirmed parameters: OQ-047) | AC-M6-14 |
| M6-FR-15 | A case that waits longer than a set time for a decision, or a contest that waits longer than the lead's target time, raises an alert. | OQ-040 (lead's target time) | Proposed (times open: OQ-040, OQ-081) | AC-M6-15 |
| M6-FR-16 | The replacement meal after a wrong-meal report. M6 asks M4 for a replacement allocation and M4 uses its existing replacement rule (opted-in cooks, delivery area, free capacity, never beyond capacity); the original cook is not preferred. M5 creates an urgent replacement task. M6 compares the report time with the M4 replacement time limit to decide whether there is time. If none is arranged in time, the meal is not charged automatically and the customer is told. For an allergy or Jain meal only a cook whose declaration matches is used. The customer is charged once and the cost follows the cause. | BR-014, AC-020, D-013, DEC-021, DEC-025, DEC-029 | Proposed (working assumption, DEC-029; the time value, refund instead of replacement, wording: OQ-079) | AC-020, AC-M6-16 |
| M6-FR-17 | A limit on credits per customer, and a flag for customers who report often. | OQ-040, OQ-085 | Held. The review flag is now M6-FR-21 (DEC-035); a hard cap stays held (owner decision) | none yet |
| M6-FR-18 | Deducting a rider-caused cost from rider pay, and a repeat-fault rule for riders. | BR-008, OQ-038 | Held | none yet |
| M6-FR-19 | Reports and dashboards for operations (alerts, cases, response times, cook and rider quality). | D-029, OQ-086 | Held. The daily view and weekly list are now M6-FR-22 (DEC-035); other reports stay held | none yet |

## Parameters M6 may read from M1 (no value is set)
| Parameter | Used for | Source | Value |
|---|---|---|---|
| Reporting window in hours after the recorded delivery | M6-FR-03 to M6-FR-05 | BR-015, OQ-040 | Not set |
| What counts as late (minutes after the lunch deadline) | M6-FR-02, M6-FR-04 | OQ-036, OQ-040 | Not set |
| Credit for a late meal | M6-FR-04 (applied by M7) | BR-014, OQ-040 | Not set |
| Time limit for a replacement: the M4 "latest time to attempt a replacement" (a separate figure only if the client wants one) | M6-FR-04, M6-FR-16 | BR-014, OQ-079, DEC-025, DEC-029 | Not set; not yet a confirmed parameter (OQ-047) |
| Contest period and the lead's target time | M6-FR-09, M6-FR-15 | BR-016, OQ-040 | Not set |
| Payment to the cook for an approved exception | M6-FR-10 (applied by M7) | BR-013, OQ-037 | Not set |
| Time to reply (cook, rider) and time a case may wait for a decision | M6-FR-07, M6-FR-15 | OQ-083, OQ-081 | Not set; not yet a confirmed parameter (OQ-047) |
| Limit on credits per customer | M6-FR-17 | OQ-040 | Not set (held) |

## Non-functional requirements
| ID | Requirement (measurable where the client gave a number) | Source | Status |
|---|---|---|---|
| M6-NFR-01 | Handles 2,000 subscribers and about three operations users at launch, and the growth to 50 cooks; no design limit below that. | REQ-017, DEC-004, D-030 | Proposed |
| M6-NFR-02 | An alert reaches operations in time to act before lunch. The figure is not known. | D-030, OQ-032 | Proposed (value open) |
| M6-NFR-03 | A remedy is never lost or paid twice: a report, a decision and an exception are each applied once, even if a message is repeated. | BR-014, BR-011 | Proposed |
| M6-NFR-04 | Any case can be explained later from its record, evidence and replies. Retention is not decided. | BR-016, OQ-046 | Proposed (value open) |
| M6-NFR-05 | Photos and replies are personal data: seen only by those who need them. Retention is not decided. | REQ-026, DEC-019 | Proposed |
| M6-NFR-06 | The operations app is quick to use: a small team handles alerts at lunchtime. Platform and language are open. | D-030, OQ-022 | Proposed (open) |

## Business rules (module level)
| ID | Rule | Source | Status | Approved by |
|---|---|---|---|---|
| M6-BR-01 | The remedy for a report within the window does not wait for the cause. | BR-014, DEC-012 | Proposed | |
| M6-BR-02 | A decision on cause is never edited or deleted. A review that changes it adds a new entry and keeps the earlier one. | BR-016, BR-011 | Proposed | |
| M6-BR-03 | A cook's deduction under contest is held and is not taken from her payout until the lead decides or the contest period ends without a contest. | BR-016, AC-032 | Proposed | |
| M6-BR-04 | The reviewer of a contest is not the user who decided the case. If the only lead decided, another lead reviews it, or an administrator if there is none. | BR-016, DEC-029 | **Approved** | User (chat, 2026-12-21, DEC-029) |
| M6-BR-05 | A customer-caused issue gives no compensation; a rider-caused cost is borne by the platform for now. | BR-008, OQ-038 | Proposed | |
| M6-BR-06 | M6 decides which remedy and which cost bearer apply; M7 holds the money and the amounts and M6 sends no amount. | BR-011, REQ-016, M7-DEC-002, DEC-031 | Proposed (working assumption, DEC-031) | |

## Edge cases (module level)
| ID | Situation | Proposed handling | Source | Status |
|---|---|---|---|---|
| M6-EC-01 | The same issue is reported twice, or an unfulfilled meal (M4) and a report arrive for the same meal day. | One remedy only; the second report is linked to the first case. | BR-014, M6-NFR-03 | Proposed |
| M6-EC-02 | The rider and the kitchen blame each other. | M6 shows the ready, pickup and delivery times together with both replies; any operations user decides (EC-008). | EC-008, BR-016 | Proposed |
| M6-EC-03 | The cook did not mark "ready". | The decision uses the remaining records and the replies (AC-027). | BR-017, AC-027 | Proposed |
| M6-EC-04 | The cause cannot be decided from the evidence. | Recorded as "undecided"; the platform bears the cost; the customer is unaffected; listed for the lead weekly. | BR-008, OQ-080, DEC-029 | Proposed (working assumption) |
| M6-EC-05 | The wrong meal is an allergy or Jain meal. | A safety incident: urgent alert, plus the money case (DEC-021). | DEC-021, OQ-039 | Proposed |
| M6-EC-06 | The reporting window has just closed, or a wrong-meal report has no photo. | Not paid automatically; an operations user may accept (AC-022). | BR-015, AC-022 | Proposed |
| M6-EC-07 | A cook contests after the contest period. | Refused: the decision is final. | AC-024 | Proposed |
| M6-EC-08 | The lead who is the only lead is also the user who decided. | Another lead reviews it, or an administrator if there is none (M6-BR-04). The client should name at least two reviewers. | M6-BR-04, OQ-037, DEC-029 | Proposed |
| M6-EC-09 | An exception is approved after the meal day has been allocated or picked up. | M2 skips the day; M4 and M5 are told so the cook and rider are not sent; the cook's cost is paid by the platform (BR-013). | M2 spec W5, BR-013 | Proposed (open) |
| M6-EC-10 | A parameter changes while cases are open. | Not defined whether the old or new value applies (OQ-045). | OQ-045 | Open |
| M6-EC-11 | The customer reports a meal that M5 shows as delivered on time with proof. | The case is created; the remedy follows the rules; the records help decide the cause (BR-014, BR-016). | BR-014, BR-016 | Proposed |
| M6-EC-12 | The same alert arrives many times (an event retried). | One alert; repeats are counted, not listed again. | M6-NFR-03 | Proposed |

## Handed over to other modules (not specified here)
- **M1:** the lead assignment, parameters, the role table for case fields.
- **M2:** the exception request, ApplyApprovedException, the customer's report screen.
- **M4 and M5:** events and records M6 reads; M5 reads nothing back from M6 except late flags.
- **M7:** credit, charge, deduction, held deduction and cook-payment instructions, with the case link; amounts and reconciliation.
- **M8:** delivery of alerts and notices to operations, customers, cooks and riders.

## DEC-035 working assumptions (added 2026-12-21)

Working assumptions from DEC-035 and DEC-037, not approved business rules. Values stay `[parameter]`. M6-FR-20 to M6-FR-22 narrow the Held M6-FR-17 and M6-FR-19.

| ID | Requirement | Source | Status | Acceptance |
|---|---|---|---|---|
| M6-FR-20 | Any authorised operations user approves or refuses a late-cancellation exception, with a recorded reason from a configurable list `[parameter]` or free text. Illness and emergency are examples, not an approved list. A limit of exceptions per customer of `[parameter]` applies. If an operations user entered the request for the customer, a different user approves it. The cook payment is `[parameter]` (BR-013). | BR-013, M6-FR-10, OQ-037, OQ-082 | Working assumption (DEC-035). The per-customer limit and the second-user rule are proposed new business rules. | AC-M6-17 |
| M6-FR-21 | The credits a customer receives in a month are totalled. Above `[parameter]` the customer is flagged for review. No cap is applied. A customer who reports often is flagged. A repeat of allergy incidents for a cook is shown for review and uses the existing suspension route. | BR-014, OQ-040, OQ-085, DEC-021 | Proposed new business rule (the flag), working assumption (DEC-035). A hard cap would change BR-014 and is a project-owner decision. | AC-M6-18 |
| M6-FR-22 | An alert goes to the on-duty operations user. It must be acknowledged within `[parameter]`, or it moves to the lead. M6 owns the alert and its state; M8 only delivers the message. Operations has one daily view of open alerts, open cases and response times, and a weekly list of undecided cases. | REQ-015, OQ-081, OQ-086, M8-BR-03 | Working assumption (DEC-035) | AC-M6-19 |
| M6-FR-23 | A cook or rider replies to a case in text, with an optional photo, within `[parameter]`. A contest is reviewed by a user other than the deciding user (M6-BR-04). | BR-016, OQ-083 | Working assumption (DEC-035) | AC-M6-20 |
| M6-FR-24 | A customer report must come within the reporting window. A wrong-meal report needs a photo and at most `[parameter]` photos are accepted. A late report needs no photo because the delivery time is recorded. | BR-015, OQ-084 | Working assumption (DEC-035) | AC-M6-21 |
