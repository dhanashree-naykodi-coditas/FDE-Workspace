# Dabba: Technology Decisions (options and recommendations)

Status: **Direction approved (DEC-039, 2026-12-21); products and tools chosen later where marked.** Nothing is chosen for the client without a recorded choice. Each decision lists 2 or 3 options, the trade-offs, effort and fit, and a recommendation with its reason. Approval is recorded in `DECISIONS.md` only after you confirm in chat.
Last updated: 2026-12-21 · Owner of facts: technology choices. Shape and reasons for the shape: `overview.md`.

**Inputs not known** (they change some recommendations): the builders' skills and size, hosting account and budget, phone types, the country and legal entity, the delivery date. They are logged as OQ-098 to OQ-103. Where a recommendation depends on one, it says so and gives a working assumption.

Effort and cost are relative (Low, Medium, High). No price is invented.

---

## Scope note: local development first (DEC-046, 2026-12-22)
For now Dabba is built and tested locally. TD-05 (hosting), TD-06 (payment gateway), TD-07 (message providers) and TD-08 (identity service) are **deferred**; they are built behind interfaces with local stand-ins. The deferral table, the local setup and the local sign-in proposal are in `local-development.md` (one place). TD-01 to TD-04, TD-09, TD-10 and TD-11 (local part) apply unchanged.

## TD-01 System shape

| Option | What it is | Trade-offs | Effort | Fit |
|---|---|---|---|---|
| A. Modular monolith (one backend, eight internal modules) | One deployable; modules separate in code and database | Simple to build, test, run and roll back; one transaction covers a business change and its event; a module can be split out later | Low | Good for 2,000 subscribers and a small team |
| B. Services per module | Eight services, a broker, separate databases | Independent scaling and deploys; far more moving parts, network failure and distributed transactions | High | Not justified at this size |
| C. Serverless functions per operation | Many small functions plus a managed database | Little server work; hard to keep one transaction for a change and its event, cold starts at lunch, more difficult local testing | Medium | Possible, but fits the event rule (M1-FR-021) less well |

**Recommendation: A.** Smallest thing that meets the stated scale (REQ-017). **Working assumption** (practical, labelled): module boundaries are kept strict (no cross-module table reads) so a split is possible. Risk: a badly kept boundary; mitigation: a review rule in `CLAUDE.md` of the backend repo.

## TD-02 Client apps and platforms (OQ-022)

| Option | What it is | Trade-offs | Effort | Fit |
|---|---|---|---|---|
| A. One cross-platform mobile codebase for customer, cook and rider, plus a web app for operations | One mobile project, three role-based apps from shared code; operations in the browser | Least code; good offline storage; app-store release for three apps; role-specific screens kept apart | Medium | Good if the builders know one cross-platform tool |
| B. Native apps per platform | Separate Android and iOS apps | Best device access; about double the work and two skill sets | High | Only if a phone feature needs it |
| C. Web apps (installable web apps) for everyone | No app-store release; one web codebase | Fastest to ship; offline background sending and push on some phone systems is weaker and varies, which is the rider's core need | Low to Medium | Good for operations and finance; risky for the rider and cook |

**Recommendation: A for customer, cook and rider; a web app for operations and finance.** Reason: the rider's offline need (DEC-027) and push messages (DEC-033) are strongest in a real mobile app, and one codebase keeps effort down. **Working assumption:** most riders and cooks use Android phones; the first release targets Android and iOS from one codebase, and a short phone survey (OQ-100) confirms it. Languages of the apps stay `[parameter]` (OQ-022, OQ-095).
Which cross-platform tool: decided with the builders' skills (OQ-098). Examples to choose from: Flutter, React Native.

## TD-03 Backend language and framework

| Option | Trade-offs | Effort | Fit |
|---|---|---|---|
| A. TypeScript on Node with a structured framework | One language with a React-style web app and React Native; large library choice; discipline needed for module boundaries | Low to Medium | Good if the mobile choice is React Native |
| B. Python with Django | Batteries included (admin, auth, migrations); strong for back-office screens; separate language from the mobile app | Low to Medium | Good for a fast ops back office |
| C. Java or Kotlin with Spring Boot | Mature, strict structure, strong for money and long-lived systems; more code and a heavier start | Medium to High | Good if the builders are Java teams |

**Recommendation: choose the language the builders already use (OQ-098).** If they have no preference: **A (TypeScript)**, to share one language across backend, web and a React Native mobile app. All three can meet every requirement; none is better for the stated scale. Working assumption: the same team builds and maintains it.

## TD-04 Data store

| Option | Trade-offs | Effort | Fit |
|---|---|---|---|
| A. One relational database (PostgreSQL) | Transactions, constraints and joins for money, capacity and audit; outbox in the same database; mature tooling | Low | Strong fit |
| B. A document database | Flexible shapes; weak constraints and transactions across records; harder reconciliation | Medium | Poor fit for money and capacity |
| C. Relational plus a separate search or cache store | More power for reads; extra part to run | Medium | Not needed at 2,000 subscribers |

**Recommendation: A.** The rules that need guarantees are in the database: never more meals than capacity per cook and day (BR-003), one trial per identity (BR-007), append-only money entries (BR-011). No cache or search store now.

## TD-05 Hosting

| Option | Trade-offs | Effort | Fit |
|---|---|---|---|
| A. Managed platform in one region (managed container or app service, managed database, managed storage) | Less operations work; backups and updates handled; monthly cost; some vendor lock-in | Low | Best for a small team |
| B. Virtual machines run by the builders | Cheapest at rest; the team patches, backs up and monitors | Medium to High | Only with a strong operations person |
| C. Own servers | Not justified | High | No |

**Recommendation: A, in a region in or near the country of operation.** Reason: data location and latency (OQ-046, OQ-101). Which provider: depends on the account and the builders' experience (OQ-099). Working assumption: a major cloud provider's managed services; the choice is recorded after OQ-099. Production needs a standby instance and backups (section 9 of `overview.md`).

## TD-06 Payment provider and payouts (OQ-087, OQ-088, OQ-089, DEC-031)

| Option | Trade-offs | Effort | Fit |
|---|---|---|---|
| A. A payment gateway for collection, and its payout product for cook payouts if offered | One vendor, one reconciliation file, one integration | Low to Medium | Good if the gateway's payouts meet the weekly payout rule |
| B. A gateway for collection and a separate bank payment channel for payouts | Works where payouts are not offered; two integrations and two files to reconcile | Medium | Fallback |
| C. Manual bank transfers by finance from a payout file | No integration; error-prone and slow; finance workload grows with cooks | Low | Possible for the first weeks only |

**Recommendation: A, with B as the fallback and C only as a stopgap.** Which gateway depends on the country, fees and recurring-payment support (OQ-102). The platform never stores card data (DEC-031). **Spike S-3** before approval: a test-mode payment, reversal and payout with the shortlisted gateway. Working assumption: the advance is a single payment per period (DEC-031), so recurring-mandate features are not needed.

## TD-07 Notifications (DEC-033)

| Option | Trade-offs | Effort |
|---|---|---|
| A. Push through the phone systems' push services, text through a text-message provider or aggregator, email through an email provider (DEC-033's two channel kinds plus email for finance) | Matches DEC-033; each has a cost and sender rules that depend on the country | Medium |
| B. Same, with a chat-app business channel added (the team uses WhatsApp groups today, D-030) | Reaches people where they already are; extra cost and approval processes; not in DEC-033 | Medium to High |
| C. Text only | Simplest; no app-based push; every notice costs money | Low |

**Recommendation: A.** B is a later option, not assumed. Sender registration and consent rules depend on the country (OQ-101), so the text provider choice is made after that answer. Working assumption: text messages are limited to codes, urgent notices and fallbacks (DEC-033).

## TD-08 Sign-in and identity (DEC-019)

| Option | Trade-offs | Effort |
|---|---|---|
| A. Build thin sign-in in M1 on top of the text provider (one-time code, sessions, invitations, second step for operations) | Full control; security work is ours | Medium |
| B. A managed identity service for sign-in, codes, sessions and second step, with roles kept in M1 | Less security code; vendor cost and lock-in; invite-only accounts must fit the service | Low to Medium |

**Recommendation: B if it supports phone-code sign-in, invitation-only accounts and a second step; otherwise A.** Decided in spike S-4. Roles and access always stay in M1 (M1-FR-017, M1-FR-002), never in the vendor.

## TD-09 Events and background work (M1-FR-021)

| Option | Trade-offs | Effort |
|---|---|---|
| A. Transactional outbox in the database plus a worker | No extra component; event and change commit together; satisfies the platform rule | Low |
| B. A message broker | Real queueing and fan-out; another system to run and monitor | Medium |
| C. Direct calls only | Simplest; loses events when a receiver is down, breaking the rule | Low |

**Recommendation: A.** A broker is added only if the event volume or the number of receivers grows beyond what one worker handles (not expected at 2,000 subscribers).

## TD-10 Repositories (none created; approval needed)

| Option | Trade-offs |
|---|---|
| A. Three repositories: backend with worker; mobile apps; operations web app | Clear ownership and pipelines; small number to run; contracts agreed between them |
| B. One repository for everything | Easiest to change together; one pipeline for different release rhythms (app stores versus servers) |
| C. One repository per app and per module | Too many for a small team |

**Recommendation: A.** The mobile apps release through app stores on their own rhythm; the backend and the operations web app release often. Each repository gets its own `CLAUDE.md` when created (fixed rule 5).

## TD-11 Environments, delivery and observability

Proposed: three environments (development, staging, production); a pipeline that builds, tests and deploys; versioned database migrations; secrets in the provider's secret store; structured logs without personal data; metrics and technical alerts (outbox age, payment and payout failures, notice failures, request errors). Options and the plan are written by the devops step after TD-01 to TD-10 are approved. This follows the project's simple-first rule: no extra tooling beyond what the pipeline needs.

---

## Approval needed
You can approve or change each of TD-01 to TD-11 in chat. A decision is recorded in `DECISIONS.md` (Approved, you, date) and then resolves the prerequisite tasks T-M1-000 to T-M8-000. Items that depend on an unknown input (TD-02 tool, TD-03, TD-05, TD-06, TD-07) can be approved as "choose after OQ-098 to OQ-102".

## Approval record (DEC-039, 2026-12-21)
| Decision | State |
|---|---|
| TD-01, TD-04, TD-09, TD-10 (as a plan), TD-11 | Approved |
| TD-02 direction, TD-03, TD-05, TD-06, TD-07 | Approved as a direction; the product or tool is chosen after the named questions and spikes |
| TD-08 | Approved as: managed identity service if spike S-4 passes, else thin sign-in in M1 |
| Creating repositories, accounts or paid services | **Not approved**; each needs its own approval |
| Choices still to record | Cross-platform tool and backend language (OQ-098, OQ-100), hosting provider (OQ-099, OQ-101), payment gateway (OQ-102, S-3), text, push and email providers (OQ-101, S-6) |

## Choices recorded (DEC-040, 2026-12-21)
| Choice | Recorded | Note |
|---|---|---|
| TD-03 backend language | TypeScript on Node | Working choice; replaceable before build starts if the builders state another skill set |
| TD-02 mobile tool | React Native for customer, cook and rider; a TypeScript web app for operations and finance | Spike S-2 checks it against the three apps |
| TD-05 hosting provider | **Not chosen** | The assumption names none |
| TD-06 payment gateway | **Not chosen** | After spike S-3 |
| TD-07 text, push and email providers | **Not chosen** | After spike S-6 |
| TD-08 identity service | **Not chosen** | After spike S-4 |
