# M5 Delivery: Technical Design

Status: Draft · Last updated: 2026-12-21 · Owner of facts: how it is built

**Logical design only.** No technology, platform, repository or database product is decided. All content is `Proposed`. Operations of M6, M7 and M8 named below are not final until those modules are specified.

## Architecture summary
M5 joins three inputs (M4's allocation, M2's address, M3's kitchen) into one delivery task per meal, records what the cook and rider do to it, and watches the clock.

```
 M4 allocation + events --+
 M2 meal list + events ---+--> [Task builder] --> Delivery tasks --> [Rider app: tasks, actions]
 M3 cook kitchen ---------+                           ^  |                 (phone-first, send later)
 M1 access, values -------+                           |  +--> [Clock watcher] --> alerts (M8), late flags (M6)
 cook app: MarkMealReady -----------------------------+  +--> events: MealDelivered / NotDelivered --> M7, M6
                                                         +--> [Box events] --> outstanding boxes
```

## Components and responsibilities
| Component | Repo | Responsibility |
|---|---|---|
| Task builder | not decided | Creates, updates and cancels tasks from M4, M2 and M3 (M5-FR-01, M5-FR-11). |
| Rider actions | not decided | Pickup, delivery, handover, could-not-deliver, box events; idempotent on an action key (M5-FR-04, 05, 09, 10, 12). |
| Ready mark | not decided | Records the cook's mark and time (M5-FR-02). |
| Rider profile and status | not decided | Rider linked to an M1 account; status and its history (M5-FR-14). |
| Clock watcher | not decided | Compares times with the lunch deadline and early-warning times (M5-FR-07, 08). |
| Delivery record | not decided | Read-only record per meal for M6, M7, operations (M5-FR-13); append-only change record (M5-FR-15). |
| Rider app (client part) | not decided | Saves actions on the phone and sends them later; shows a clear status (M5-FR-09). |

## Data / database changes
Logical entities (checked against `checklists/database.md`). Fields beyond those the client stated are "to confirm".

| Entity | Fields | Rules |
|---|---|---|
| Delivery task | meal day id (M2); cook (M4); kitchen and pickup details (M3); delivery address and instruction (M2); rider; state; ready time; pickup time; delivery time; outcome; reason (failed) | One task per allocated meal. Times held in a universal standard. Never deleted. |
| Rider | account id (M1); display name; status; status history; onboarding record (to confirm, OQ-044) | Only active riders can be assigned. |
| Rider action | action key; task; type; phone time; clock difference when last connected; adjusted time; received time; rider; device (to confirm) | The key makes a repeated send harmless; all times kept; the adjusted time (phone time corrected by the difference) is the one used for "late" (M5-BR-02, DEC-027). |
| Box event | task; type (sent, collected, returned); who; phone time; received time; box id (only if OQ-073 says boxes are identified) | Append-only. |
| Change record | what; task; old; new; who; phone time; received time | Append-only. Retention not decided (OQ-046). |

Design points:
- **Source of truth:** where a meal goes belongs to M2; who cooks it to M4; the kitchen to M3. M5 stores copies in the task only as at creation or last update, and updates them on events.
- **Time:** moments in a universal standard, read in the business time zone of M1 (OQ-047). The phone's time, the clock difference and the received time are kept; the adjusted time counts for "late" (`M5-DEC-002`, DEC-027).
- **Phone storage:** the rider's tasks for the day are saved on her phone and removed at the end of the day.
- **Idempotency:** every rider action carries a key created on the phone; the platform applies it once.
- **Order:** actions may arrive out of order (delivered before picked up); M5 applies them and flags the gap for operations.
- **Deletion:** no hard deletion of tasks or records until retention is decided (OQ-046).
- **Privacy:** a rider's access to a task ends when the day ends; no live location is stored.
- **Volume:** about 2,000 tasks a day at launch; no special storage is proposed.

## API contracts
Logical operations. Technology-neutral; to be listed in `DEPENDENCIES.md`. All Proposed.

| Operation | Input | Result | Callers | Errors and notes |
|---|---|---|---|---|
| GetMyTasks | rider; day | her tasks with fields per M1 role table | rider app | Own tasks only; no allergies or payment data. |
| MarkPickedUp | task; action key; phone time | recorded | rider app | Idempotent on the key; assigned rider only. |
| MarkDelivered | task; action key; phone time; kind (delivered or at reception) | recorded; M7 told | rider app | Idempotent; assigned rider only. |
| MarkNotDelivered | task; action key; phone time; reason | recorded; operations and M6 told | rider app | Reason from a list (OQ-075). |
| RecordBoxEvent | task; type; action key; phone time | recorded | rider app | Idempotent. |
| MarkMealReady | meal day; time | recorded | cook app | Own meals only. |
| SuggestRunGroups | day | groups of unassigned tasks by kitchen and delivery area | operations app | Read-only suggestion (DEC-027). |
| AssignRider | task or group; rider | assigned | operations app | Active riders only; an operations user confirms each group. |
| GetDeliveryRecord | meal day or task | cook, rider, times, outcome, boxes | M6, M7, operations | Read-only; fields per M1 role table. |
| Consumes GetAllocation, MealReassigned, MealUnfulfilled | meal day | task created, changed or cancelled | from M4 | De-duplicated; M5 re-reads current state before writing. |
| Consumes GetMealList, MealDayChanged | meal day; address | task updated or cancelled | from M2 | Same. |
| Event MealDelivered, MealNotDelivered | task; outcome | delivered once | to M7, M6 | At-least-once with receiver-side de-duplication (proposed). |
| Event ReplacementAllocated (from M4) | meal day; new cook | consumed once | from M4 | Creates the urgent replacement task (DEC-029); Proposed. |
| Event DeliveryAtRisk, DeliveryLate | task; reason | delivered once | to M8 (operations alert), M6 (late) | Same. |

## Key flows
- **Offline action:** app saves the action with its key and phone time → shows "saved on phone" → sends when connected → platform checks the key → applies once → app shows "received".
- **Late:** clock watcher at the lunch deadline → undelivered tasks flagged → DeliveryLate to M8 and M6 → once per task.
- **Reassign:** M4 event → M5 reads current state → task kitchen changes → rider told through M8.
- **Failure:** if M1 cannot answer, the rider keeps working on the phone and actions are held until it can; if M7 or M6 cannot receive an event it is retried and the record stands; a rider whose phone is lost is handled by operations marking tasks unassigned.

## Security and privacy notes
Findings: `review.md` (`M5-F-*`). Summary:
- Riders see only their assigned tasks (DEC-019); customer phone numbers should be masked where possible (M5-F-008).
- The phone's time is evidence but can be wrong; the received time is kept beside it (M5-F-002).
- Records of who handled a meal are personal data of riders and customers; retention is open (OQ-046).

## Decisions and alternatives
`decisions.md` (`M5-DEC-001` to `M5-DEC-004`). Project-wide decisions stay in `DECISIONS.md`.

## DEC-035 design additions (2026-12-21)

Logical design only; no technology, repository or name is decided. All items are Proposed working assumptions (DEC-035, DEC-036, DEC-037), not approved rules. Values stay `[parameter]` and are read from M1. Requirements, acceptance criteria and tests are in the sections of the same name in the other module files.

| Requirement | Logical design (entities, operations, events, rules) | Security and privacy | Open point |
|---|---|---|---|
| M5-FR-20 | FailedDelivery holds reason (configurable list), time, rider and a state held then returned. It emits DeliveryFailed to M6 and M7 and calculates no charge. | Reason text is for operations. | Charging (OQ-075); latest retry time (M5-F-017). |
| M5-FR-21 | ProofOfDelivery holds outcome (delivered or handed over) and, for a handover at reception, a photo reference. Photos are readable by operations only. | Photo retention and access need a rule (M5-F-018). | Retention parameter. |
| M5-FR-22 | BoxLedger counts out, collected and returned events per cook and customer. A customer over the limit `[parameter]` raises an alert. No per-box code. | Counts only. | Deposit and loss (OQ-015). |
| M5-FR-23 | Scheduled checks at the lunch deadline plus `[parameter]` minutes and at pickup minus `[parameter]` emit DeliveryLate and EarlyWarning to M6. M5 holds no alert state. | None. | Values (OQ-036, OQ-076). |
| M5-FR-24 | DeliveryRecord is append-only: task, times, outcome. M7 and finance read it. No pay operation exists. | Read by role (M1). | Engagement and pay (OQ-038). |
| M5-FR-25 | Held: no design. | | |

Events in the DEC-035 additions follow the platform rule M1-FR-021 (at least once, unique event key, de-duplicated by the receiver). No module restates it.
