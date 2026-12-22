# Dabba: Architecture Overview

Status: **Approved as a direction (DEC-039, 2026-12-21)**; scope for now is local development (DEC-046, `local-development.md`); product and tool choices are made later (see `technology-decisions.md`) · Last updated: 2026-12-21 · Owner of facts: system shape, components, data ownership, integration, offline, reliability, security, environments.
Options and reasons for each technology choice: `technology-decisions.md`. Data model: `database.md`. Review and risks: `review.md`.
Documentation only. No repository, code or account has been created.

## 1. What drives the design (facts, with sources)

| Driver | Source |
|---|---|
| Four applications: customer, cook, rider, operations team | REQ-001, D-035, OQ-022 |
| Launch about 15 cooks and 2,000 subscribers; growth to 50 cooks possible | REQ-017, DEC-004 |
| Operations is a team of three; finance reads and reconciles | D-030, D-031 |
| Lunch must arrive before the lunch deadline; one meal per working day | BR-004, DEC-021 |
| Rider app must work with poor or no network and show whether an action was recorded | D-022, OQ-016, DEC-027 |
| Money is exact: month-end books tally to the rupee; the advance is paid before the period | D-031, BR-011, DEC-031 |
| Configurable values, none hard-coded; dated history | REQ-027, DEC-005, M1-FR-018 |
| Role-based, deny by default; need-to-know visibility; recorded views of personal data | REQ-026, DEC-019 |
| Allergy and diet are safety data | DEC-021, DEC-023 |
| One platform rule for events: at least once, unique key, de-duplicated | M1-FR-021 |
| Eight business modules M1 to M8 with logical contracts | DEC-018, module `design.md` files |

**Not known** (see `OPEN_QUESTIONS.md`, OQ-098 to OQ-103): who builds and maintains it and their skills, hosting account and budget, phone types and operating systems, the country and legal entity, the payment gateway and payout rail, the delivery date (OQ-003).

## 2. Proposed shape (one sentence)

**One backend application with eight internal modules, one relational database, one background worker, one web app for operations and finance, and mobile apps for customers, cooks and riders**, in one region, with managed services for payment, text and push messages, file storage and sign-in codes.

```
 Customer app   Cook app   Rider app (offline)        Operations and finance web app
      \             |            |                              /
       +------------+------------+-----------------------------+
                                 |  HTTPS, one versioned API (contract first)
                    +------------------------------+
                    |   Backend application        |
                    |   M1 M2 M3 M4 M5 M6 M7 M8    |  (modules in one deployable)
                    +--------------+---------------+
                       |           |            |
              Relational DB    Background     File storage
              (one schema      worker         (photos: private)
               per module,     (outbox, timers,
               outbox table)    payouts, notices)
                                 |
        Payment provider   Text + push providers   Email provider
```

### Why not more (simplest thing that fits the scale)
- 2,000 subscribers means about 2,000 meals a day. The peak is the short window around lunch, in the order of tens of requests a second at most. One backend instance with a standby handles this. Splitting into separate services would add network failures, separate deployments and distributed transactions without a need at this size.
- Module boundaries are kept inside the code and the database (no module reads another module's tables), so a module can be split out later if growth demands it (50 cooks is still small).

## 3. Components and what each owns

| Component | Owns | Modules |
|---|---|---|
| Backend application | All business rules and the one public API. Each module owns its data and exposes only its logical contracts (module `design.md`). | M1 to M8 |
| Relational database | One schema per module; foreign keys only inside a schema; cross-module links by identifier. An outbox table carries events (section 5). | all |
| Background worker | Scheduled checks (late and early warning, cutoffs, room-hold expiry), outbox delivery, weekly payouts, notice sending and retries. Same code base, separate process. | M4, M5, M6, M7, M8 |
| Operations and finance web app | Alert inbox, cases, allocation views, parameters, payouts, month close. Desktop browser. | M1, M3 (entry for cooks), M4, M5, M6, M7 |
| Customer app | Subscribe, skip, pause, redirect, diet, report a meal, notices. | M2, M6 (report), M8 |
| Cook app | Menu, capacity, unavailability, daily list, ready mark. | M3, M4, M8 |
| Rider app | Tasks, pickup, delivery or handover at reception, failed delivery, box events, offline queue. | M5, M8 |
| Payment provider (external) | Collecting the advance; payouts if offered (TD-06). The platform never stores card details. | M7 |
| Text and push providers (external) | Delivery of notices and sign-in codes (DEC-033). | M8, M1 |
| File storage (managed) | Photos for reports, replies and reception handovers. Private, read through short-lived links. | M5, M6, M2 |

## 4. Data ownership (one source of truth per fact)
Each module owns its entities (see `database.md` section 3). Other modules read through the contracts, never through the tables. Examples: the price in force on a day is M3's; the plan price is M1's; the amounts of a meal day are M7's, computed from both (DEC-031); the state of an alert is M6's and M8 only delivers the message (M8-BR-03).

## 5. Integration and events
- **Synchronous calls** inside the backend between modules for reads and validations (a module calls another's logical operation).
- **Events** for things that happen later or in several places (PaymentConfirmed, MealReassigned, DeliveryLate, and so on). The rule is the project's **M1-FR-021**: at least once, unique event key, the receiver ignores a repeat.
- **Proposed mechanism: transactional outbox.** A module writes its change and its event in the same database transaction. The worker delivers the event to the receiving modules and records the key it handled. No separate message broker is needed at this scale; a broker can be added later without changing the rule.
- **External calls** (payment, messages) are made by the worker with a stored request key, retries with growing waits, and a stored result. A failed call never loses the business change.

## 6. Offline strategy for the rider app (and cook app)
Facts: DEC-027 (every rider action works offline; the day's tasks are saved on the phone and wiped at day end; statuses "saved on phone", "received", "not sent, retrying"; the phone's time adjusted by the clock difference noted when last connected counts for lateness; large gaps flagged).
Proposed design:
1. At sign-in with network, the app downloads the rider's tasks for the day and the server time.
2. Each action (picked up, delivered, handed over, failed, box collected) is written to a local store first with a **client-generated event key** and the phone time plus the known clock offset.
3. A queue sends actions when the network returns, oldest first. The server applies each key once (M1-FR-021) and answers "received".
4. Photos are queued separately and sent after the action, so a large file never blocks it.
5. A conflict (a task reassigned while the rider was offline) is decided by the server state and shown to the rider and to operations.
6. At the end of the day the local store is wiped once everything is "received".
The cook app uses the same pattern for the ready mark (each meal keeps its own time, M3-FR-25).
Spike needed (see `review.md`, S-1): battery, background sending on both phone systems, and a basement test.

## 7. Time, money and rules that depend on them
- Store instants in UTC. Keep the **business time zone as a parameter** (not assumed). Cutoffs and "working day" are computed in one function from the parameter, used by M2, M4 and M7 (M2-FR-26, DEC-021).
- Store money as whole numbers of the smallest currency unit plus an explicit currency code from a parameter (the discovery call mentions rupees, D-031, but the currency parameter is unset, X-9). No floating point.
- All money-affecting writes are append-only entries with a reason and a reference to the event that caused them (M7 ledger).

## 8. Security and privacy (summary; details in `review.md`)
- Sign-in as DEC-019: customers by one-time code and verified email; cooks and riders by invitation; operations by administrator with a second step; idle sessions end; limits on code requests and attempts.
- Every request is authenticated and checked by the M1 access check (deny by default). Personal data is minimised and shown by role. Each operations view of personal data is recorded.
- Encryption in transit everywhere and at rest in the database, backups and file storage. Secrets live in the provider's secret store, never in code.
- Photos are private; links are short-lived. Retention is a parameter (M1-FR-019, M5-F-018); anonymisation after closure.
- Safety data (allergies and diet) changes are urgent notices (DEC-033) and are versioned.

## 9. Reliability and observability
- Idempotent writes for every payment-like or event-driven operation; timeouts and retries with growing waits for external calls; the lunch window is protected: a slow channel never blocks an urgent notice (M8-NFR-02).
- Daily database backups and a restore test; point-in-time recovery if the hosting offers it. Targets for recovery time and data loss are `[parameter]`.
- Technical logs (no personal data, no secrets), metrics (request errors, event backlog, outbox age, payout failures, notice delivery failures) and technical alerts to the builders. These are separate from the product's operations alerts (M6), which are a business feature.

## 10. Environments and delivery
Three environments: development, staging (a copy of production's shape with the providers' test modes) and production. Configuration and secrets per environment. A pipeline builds, tests and deploys; database changes are versioned migrations applied by the pipeline. The detailed plan comes from the devops step (skill `fde-devops-plan`) after the technology is approved.

## 11. Repositories (proposal, none created)
Three repositories: backend (with the worker), mobile apps, operations web app. Reasons and alternatives: TD-10. Creating them needs your approval (fixed rule 5).

## 12. Mapping to module tasks
The prerequisite tasks T-M1-000 to T-M8-000 are resolved by approving `technology-decisions.md` (TD-01 to TD-11). A task becomes unblocked only after that approval and the module's Gate B.
