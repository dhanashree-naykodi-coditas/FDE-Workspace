# M6 Operations: Specification

Status: Draft · Last updated: 2026-12-21 · Owner of facts: behaviour (what happens, for whom, in what order)

Everything here is `Proposed`. Requirements are in `requirements.md`; the project-level rules are linked by ID, not copied. No value is set.

## Actors
- **Operations user:** sees alerts and cases, decides causes, approves exceptions, accepts late or photo-less reports (REQ-026, DEC-019).
- **Operations lead:** an operations user who is also the designated reviewer of contested cases (BR-016); taken from M1 (AC-M1-09).
- **Customer:** reports an issue and sees its outcome.
- **Cook, rider:** reply to a case about their meal and may contest its decision.
- **Other modules:** M1 (access, lead, values), M2 (exception, report entry), M4 (allocation, unfulfilled meals), M5 (delivery record, late flags), M7 (money), M8 (messages).

## Workflows

### W1 Alert handling
1. Trigger: an event from M4 or M5 (delay, missing meal, cook unavailable, delivery issue) or an alert raised by another module.
2. Steps: M6 creates one alert per cause and groups alerts about the same meal. An operations user acknowledges it, acts, and resolves it with a note. Repeats of the same event are counted, not listed again (M6-EC-12).
3. Outcome: the inbox shows what is open, who has it and how long it has waited. An alert open too long raises another alert (M6-FR-15).
4. Failure: if M8 cannot deliver the notice, the alert stays in the inbox and is marked "not delivered".
5. Open: what counts as a delay (OQ-036), which channel (OQ-018), how fast (OQ-081).

### W2 Customer issue report and automatic remedy
1. Trigger: a customer reports a meal day as not delivered, wrong (with a photo) or late, inside the reporting window counted from the recorded delivery (BR-015).
2. Steps: M6 creates a case and attaches the delivery record (M5) and the allocation (M4). If the report is inside the window it applies the remedy at once (M6-BR-01): not delivered, accepted, not charged and credited; late, a fixed credit; wrong with a photo, a replacement if there is time before the delivery deadline, otherwise not charged. A report that is both wrong and late gets the larger remedy only. M6 tells M7 once. For a wrong meal M6 compares the report time with the M4 replacement time limit; if there is time it asks M4 for a replacement allocation (M4's existing rule: opted-in cooks, delivery area, free capacity, never beyond capacity; the original cook is not preferred) and M5 creates an urgent replacement task (DEC-029). If none is arranged by the limit, the meal is not charged and the customer is told. For an allergy or Jain meal only a cook whose declaration matches is used. A safety incident also raises an urgent alert (W7).
3. Outcome: the customer is told the remedy; the case waits for a cause (W4).
4. Failure: a second report for the same meal day is linked to the first case and gives no second remedy (M6-EC-01).
5. Open: amounts and window (OQ-040), "late" (OQ-036), the replacement time value, a refund instead of a replacement, and the customer wording (OQ-079).

### W3 Report outside the rules
1. Trigger: a wrong-meal report has no photo, or any report is made after the window (AC-022).
2. Steps: M6 creates a case with no automatic remedy. An operations user may accept it, with a reason, and then the remedy of W2 is applied; or refuse it with a reason.
3. Outcome: the customer is told the result.
4. Open: abuse limits and a flag for customers who report often (OQ-085).

### W4 Decide the cause
1. Trigger: a case has a remedy or is waiting for a decision.
2. Steps: M6 asks the cook and the rider concerned for a reply (M6-FR-07). Any operations user opens the case, reads the ready, pickup and delivery times, the allocation history and both replies, and decides the cause: cook, rider, platform or customer. A missing "ready" mark does not block the decision (AC-027). The app shows evidence-order guidance (recorded times; the photo against the published menu and diet declaration; the address; the allocation history; the replies). The user picks one of the four causes and writes one line saying which evidence decided it. M6 stores the cause, the reason, a frozen copy of the evidence, the deciding user and the time. M6 then tells M7 who bears the cost (W5).
3. Outcome: the case is "decided"; the cook and the rider are told, and the contest period starts.
4. Failure: if the evidence is not enough to decide, the case is recorded as "undecided" and the platform bears the cost; the customer is unaffected; undecided cases are listed for the lead weekly (M6-EC-04, DEC-029).
5. Open: whether the client accepts the platform bearing an undecided case, the delay figure (OQ-036, OQ-080); the form of replies and the time allowed (OQ-083).

### W5 Settlement instruction
1. Trigger: a decision is stored or changed.
2. Steps: M6 tells M7 the bearer: cook (deduct from her weekly payout), platform (platform-caused and, for now, rider-caused), nobody (customer-caused). The rider's fault is recorded either way (BR-008). M6 keeps the case, decision and remedy together (AC-033). A cook's deduction is marked "held" while a contest is open (W6).
3. Outcome: M7 holds the amounts; M6 holds the link.
4. Open: M7 is not specified; who computes the amounts (M6-F-009).

### W6 Contest and lead review
1. Trigger: a cook or rider contests a decision inside the contest period (AC-024).
2. Steps: the cook's deduction is held (AC-032). M1 supplies the lead. The lead, who is not the user who decided (M6-BR-04, approved; if the only lead decided, another lead or an administrator reviews), reviews the evidence and replies and upholds or changes the decision. A change is a new entry; the first decision stays (M6-BR-02). M7 is told the new bearer and whether to release the held deduction.
3. Outcome: the case is final once the lead decides, or after the period when nobody contested.
4. Failure: a contest after the period is refused (M6-EC-07). If the only lead decided the case, another lead or an administrator reviews it (M6-EC-08).
5. Open: the period and the lead's target time (OQ-040), who the leads and backups are (the client should name at least two, OQ-037).

### W7 Safety incident
1. Trigger: a wrong meal that involves an allergy or a Jain diet (DEC-021).
2. Steps: M6 raises an urgent alert and marks the case a safety incident, besides the money case. The cook's incident count is shown to operations so repeat incidents can be reviewed.
3. Outcome: operations knows at once; what follows for the cook is not decided.
4. Open: consequences and customer wording for the client and its legal adviser (OQ-039, OQ-085).

### W8 Late-cancellation exception
1. Trigger: a customer's late skip request was not accepted by M2 (cutoff passed), and the customer or an operations user asks for an exception (BR-012, EC-001).
2. Steps: an operations user approves or refuses with a reason (BR-013). If approved, M6 tells M2 (`ApplyApprovedException`: the day is skipped by exception) and M7 (the customer is not charged; the platform pays the cook); M4 and M5 are told so the cook and rider are not sent.
3. Outcome: the customer is told. If refused, nothing changes and the meal is delivered and counts as received.
4. Failure: the day is already delivered: the exception is refused (M2 behaviour is not defined, M2 design).
5. Open: who approves, valid reasons, a limit per customer, and the cook payment (OQ-037, OQ-082).

## Case state table
| From | Event | To | Rule |
|---|---|---|---|
| (none) | Report inside the window | Remedied, awaiting cause | M6-BR-01 |
| (none) | Report without photo or after window | Awaiting acceptance | AC-022 |
| Awaiting acceptance | Operations accepts | Remedied, awaiting cause | W3 |
| Awaiting acceptance | Operations refuses | Closed (refused) | W3 |
| Remedied, awaiting cause | Cause decided | Decided (contest period) | W4 |
| Decided | Contest inside the period | Under review | W6 |
| Decided | Period ends | Final | AC-024 |
| Under review | Lead decides | Final (new entry if changed) | M6-BR-02 |

## Roles and what they see
| Role | Alerts | Cases | Decisions | Source |
|---|---|---|---|---|
| Operations user | all | all | decides; accepts reports; approves exceptions | REQ-026, DEC-019 |
| Operations lead | all | all | reviews contested cases | BR-016 |
| Customer | none | her own report and outcome | none | DEC-019 |
| Cook | none | her own meals: reply, decision, contest | contests | DEC-019 |
| Rider | none | her own deliveries: reply, decision, contest | contests | DEC-019 |
| Finance (M7) | none | case, decision, remedy link | none | AC-033 |

## Acceptance criteria (module level)
| ID | Criterion | Traces to |
|---|---|---|
| AC-M6-01 | Given events from M4 and M5, When M6 receives them, Then it creates one alert each, groups alerts about the same meal, and shows each with its state; a repeated event is counted, not listed again. | M6-FR-01, M6-EC-12 |
| AC-M6-02 | Given a delay, a missing meal, a cook unavailable or a delivery issue, When it is reported, Then operations has an alert before the customer calls; given an alert is open too long, Then another alert is raised. | M6-FR-02, M6-FR-15, AC-014 |
| AC-M6-03 | Given a delivered meal day, When the customer reports it within the window, Then a case is created holding the report, its time, the delivery record and the allocation. | M6-FR-03 |
| AC-M6-04 | Given a report inside the window, When M6 applies the remedy, Then it is not charged and credited (not delivered), a fixed credit (late), a replacement or not charged (wrong with photo), the larger only when wrong and late, and M7 is told once even if the report is repeated. | M6-FR-04, AC-019, AC-020, AC-021, M6-NFR-03 |
| AC-M6-05 | Given a wrong-meal report with no photo, or a report after the window, When it is submitted, Then no remedy is paid and an operations user may accept it with a reason or refuse it. | M6-FR-05, AC-022 |
| AC-M6-06 | Given a case, When an operations user decides the cause, Then the cause, a one-line reason, a frozen copy of the evidence and the deciding user are stored, and a decision without a reason is refused; given the cook did not mark "ready", Then the decision can still be made; given the cause cannot be decided, Then the case is recorded as "undecided", the platform bears the cost and the customer is unaffected. | M6-FR-06, AC-023, AC-027, M6-EC-04 |
| AC-M6-07 | Given a case needs a cause, When M6 asks the cook and the rider, Then each reply is stored with its time, and a missing reply does not block the decision. | M6-FR-07 |
| AC-M6-08 | Given a decided cause, When it is stored, Then M7 is told the bearer (cook deduction, platform, or nobody) and the case, decision and remedy are linked; the rider's fault is recorded. | M6-FR-08, AC-026, AC-033 |
| AC-M6-09 | Given a decision, When the cook or rider contests inside the period, Then the lead (not the deciding user; if the only lead decided, another lead or an administrator) reviews it, the cook's deduction is held, and the lead's change is a new entry; given a contest after the period, Then it is refused. | M6-FR-09, AC-024, AC-032 |
| AC-M6-10 | Given an exception request, When an operations user approves it, Then M2, M7, M4 and M5 are told once and the customer is told; when refused, Then nothing changes and the reason is stored. | M6-FR-10, AC-018 |
| AC-M6-11 | Given an allergy or Jain wrong meal, When it is reported, Then an urgent alert is raised and the cook's incident count rises. | M6-FR-11 |
| AC-M6-12 | Given any change to an alert or case, When it is made, Then who, what, when and the old and new value are recorded, and a decision is never edited. | M6-FR-12, M6-BR-02 |
| AC-M6-13 | Given each role, When it opens a case, Then it sees only the fields the table above allows; given an operations user opens personal data, Then M1 records the view. | M6-FR-13 |
| AC-M6-14 | Given a parameter is "not set", When M6 needs it, Then it uses no default and alerts operations. | M6-FR-14 |
| AC-M6-15 | Given a case or contest waits longer than the set time, When the time passes, Then an alert is raised. | M6-FR-15 |
| AC-M6-16 | Given a wrong-meal report with a photo inside the window, When there is time before the replacement time limit, Then M6 asks M4 for a replacement allocation, M5 creates an urgent replacement task, the customer is charged once for that meal day and the cost follows the cause; given no replacement is arranged by the limit, Then the meal is not charged and the customer is told; given an allergy or Jain meal, Then only a cook whose declaration matches is used. | M6-FR-16, AC-020, DEC-029 |

## Out of scope for this spec
Credit limits, rider deductions and reports are held (M6-FR-17 to 19).

## DEC-035 working assumptions: acceptance criteria (added 2026-12-21)

| ID | Criterion | Covers |
|---|---|---|
| AC-M6-17 | Given an exception request, When an operations user approves it without a reason, Then it is refused; When the customer is at the limit `[parameter]`, Then the approval is refused or goes to the lead; When the request was entered by the same user, Then another user must approve it. | M6-FR-20 |
| AC-M6-18 | Given a customer whose month's credits pass `[parameter]`, Then she is flagged for review and her credits are still given; no remedy is refused for this reason. | M6-FR-21 |
| AC-M6-19 | Given an alert not acknowledged within `[parameter]`, Then it moves to the lead; the state is held in M6 only; the daily view shows open alerts, open cases and response times. | M6-FR-22 |
| AC-M6-20 | Given a cook's reply after the reply time, Then it is marked late; given a contest, Then the reviewer is not the deciding user. | M6-FR-23 |
| AC-M6-21 | Given a wrong-meal report without a photo, Then it is not paid automatically (BR-015); a late report without a photo is accepted. | M6-FR-24 |
