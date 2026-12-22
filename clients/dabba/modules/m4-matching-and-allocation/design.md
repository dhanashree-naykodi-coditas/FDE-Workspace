# M4 Matching and Allocation: Technical Design

Status: Draft · Last updated: 2026-12-21 · Owner of facts: how it is built

**Logical design only.** No technology, platform, repository or database product is decided. All content is `Proposed`. Operations of M5, M6, M7 and M8 named below are not final until those modules are specified.

## Architecture summary
M4 reads who needs a meal (M2) and who can cook (M3), applies one shared rule chain, and writes one allocation per meal day.

```
 M2 meal list + events ----+
 M3 cook day view + events-+--> [Eligibility rule chain] --> [Allocation with capacity guard] --> Allocation records
 M1 access and values -----+          ^                              |
                                      |                              +--> events: MealReassigned, MealUnfulfilled
 customer app: SuggestCooks ----------+                              +--> views: cook's day, allocation per day
 M2: ReserveCookRoom / Release -------> [Room holds]
```

## Components and responsibilities
| Component | Repo | Responsibility |
|---|---|---|
| Eligibility rule chain | not decided | One ordered set of filters: active, available, capacity, diet, menu allergen, delivery area, and (for replacement only) accepts replacement meals (M4-DEC-002, DEC-025). Used by suggestions, room checks and replacements. |
| Allocation with capacity guard | not decided | Writes the allocation and updates the cook-day count in one step (M4-DEC-003). |
| Room holds | not decided | Holds room for a new subscription until it starts or the hold ends. |
| Replacement handling | not decided | Reacts to M3 events and M2 events; re-runs the chain. |
| Views | not decided | Cook's day; allocation per day. |
| Decision record | not decided | Append-only record of every decision. |
| Events out | not decided | MealReassigned, MealUnfulfilled, to M8, M5, M6, M7. |

## Data / database changes
Logical entities (checked against `checklists/database.md`). Fields beyond those the client stated are "to confirm".

| Entity | Fields | Rules |
|---|---|---|
| Allocation | meal day id (from M2); cook; kind (subscribed or replacement); state (Planned, Confirmed, Unfulfilled, Removed); reason; decided by (system or user); decided at | One current allocation per meal day. The number of replacement meals a cook took this month is counted from the kind (DEC-025). |
| Cook-day load | cook; day; number allocated | Changed only together with an allocation, in one step; never above M3's capacity for that day. |
| Room hold | cook; plan days; subscription or request id; held until | Counts against room until it ends; released on start or timeout. |
| Decision record | meal day; cook; previous cook; rule used; values used (capacity, availability, diets, distance or area); decided by; at | Append-only. Retention not decided (OQ-046). |

Design points:
- **Source of truth:** capacity, availability, status, diets and menus belong to M3; meal days and their state to M2. M4 stores only its own decisions and the counts it needs.
- **Atomicity:** the cook-day load and the allocation change together; if the capacity read from M3 changed meanwhile, the step is retried with the new value.
- **Time:** moments in a universal standard, read in the business time zone of M1 (OQ-047). A "day" is a business day.
- **Idempotency:** each incoming event carries a change id or request id; M4 stores which it has applied (proposed).
- **Deletion:** no hard deletion of allocations or records until retention is decided.
- **Volume:** at most about 2,000 meals a day at launch (about 130 per cook if spread evenly, OQ-030); no special storage is proposed.

## API contracts
Logical operations. Technology-neutral; to be listed in `DEPENDENCIES.md`. All Proposed.

| Operation | Input | Result | Callers | Errors and notes |
|---|---|---|---|---|
| SuggestCooks | customer location; customer diets; start date | cooks that pass the rule chain, most free capacity first (placeholder until OQ-013) | customer app (through M2) | Read-only. The default address, its area and the diets come from M2; the cook's areas from M3. |
| ReserveCookRoom | cook; plan days; request key | held, or refused for a named day | M2 | Idempotent on the request key; refused when a day has no room. |
| ReleaseCookRoom | request key | released | M2 | Idempotent. |
| GetCookDayAllocation | cook; day | number of meals; dietary information per meal | cook app | Own data only; no customer phone or address (DEC-019). |
| GetAllocation | day (and optionally cook) | meal, cook, state, reason, history | M5, M7, M6, operations | Read-only; fields per M1 role table. |
| Consumes MealDayChanged, exception applied | meal day; new state | allocation updated | from M2 | De-duplicated by request id and day. |
| Consumes CookAvailabilityChanged, CookStatusChanged | cook; period or status; change id | meals re-allocated | from M3 | De-duplicated by change id; M4 re-reads the day view before writing. |
| Event MealReassigned | meal day; old cook; new cook | delivered once | to M8 (notice), M5 (pickup), M7 (cook that cooked) | At-least-once with receiver-side de-duplication (proposed). |
| Operation RequestReplacementAllocation (name not set) | meal day; reason (wrong meal); diet needs | new allocation or "none found" | M6 | Uses the replacement rule (DEC-025); a change after Gate A from DEC-029; Proposed. |
| Event MealUnfulfilled | meal day; reason | delivered once | to M7 (not charged), M6 (credit), M8 (notice and operations alert) | Same. |

## Key flows
- **Replace:** M3 event → read M3 day view and M2 meal list (current state) → for each meal: rule chain → capacity guard (atomic) → write allocation and record → events.
- **Subscribe:** M2 → ReserveCookRoom → rule chain for that cook (active, diets, feasibility, capacity for every day) → hold → on payment M2 starts the subscription and the hold becomes the allocation for each meal day.
- **Failure:** if M1 or M3 cannot answer, M4 does not allocate or replace ("cannot process now") and alerts operations; it never allocates on stale capacity. A failed event is retried; M4 re-reads current state before every write. If M8 cannot deliver a notice, the allocation stands and the notice is retried.

## Security and privacy notes
Findings: `review.md` (`M4-F-*`). Summary:
- M4 reads the customer's location (or area) and dietary information to match; it passes cooks only the dietary information of their own meals (DEC-019).
- Calls between modules need an access rule too; M1 covers people only so far (M4-F-008).
- Diet and allergen matching is a safety function: it uses cook declarations and menu allergen data that nobody verifies yet (M4-F-009, OQ-062, OQ-039).

## Decisions and alternatives
`decisions.md` (`M4-DEC-001` to `M4-DEC-004`). Project-wide decisions stay in `DECISIONS.md`.

## DEC-035 design additions (2026-12-21)

Logical design only; no technology, repository or name is decided. All items are Proposed working assumptions (DEC-035, DEC-036, DEC-037), not approved rules. Values stay `[parameter]` and are read from M1. Requirements, acceptance criteria and tests are in the sections of the same name in the other module files.

| Requirement | Logical design (entities, operations, events, rules) | Security and privacy | Open point |
|---|---|---|---|
| M4-FR-21 | CapacityCheck: for a cook and working day, allocated meals plus one must not exceed her capacity that day. A shortfall view sums capacity per day against expected meals (active subscriptions less skips) and raises CapacityShortfall to M6. | Operations only. | Working-day definition. |
| M4-FR-22 | RoomHold holds subscription, cook, days and expires_at. It is created at subscribe, confirmed on PaymentConfirmed, released on PaymentFailed or expiry, and counts against capacity while held. | None beyond M1 roles. | The payment events are not yet in M7 (M4-F-016, X-5). |
| M4-FR-23 | A replacement allocation emits the existing MealReassigned to M8 with the new cook's name. No decline operation exists. M7 charges once. | The customer sees the cook's public view only. | Price difference (OQ-068). |
| M4-FR-24 | The DayList is sealed at the cutoff. After sealing, adds are accepted only through the replacement or exception operations (reason codes). After pickup, adds are refused. | Sealing and adds are recorded (M4-FR-12). | Cutoff form (OQ-048). |
| M4-FR-25 | ManualReplacementAllocation takes meal day, cook, reason and operator. It calls the same filter as the automatic rule (active, available, opted in, capacity, diet and allergen declaration, latest replacement time). It returns the refusal reason or records the allocation as manual. There is no override. | Only operations may call it; each call is recorded. | Who may call it (OQ-070). |

Events in the DEC-035 additions follow the platform rule M1-FR-021 (at least once, unique event key, de-duplicated by the receiver). No module restates it.
