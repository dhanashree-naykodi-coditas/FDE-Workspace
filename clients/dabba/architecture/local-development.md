# Dabba: Local Development Scope

Status: **Proposed** (scope itself is Approved, DEC-046) · Date: 2026-12-22 · Owner of facts: how Dabba is built and tested on the user's machine, the local sign-in for testing all roles, and which production decisions wait. Logical design stays in `overview.md`, `database.md`, `technology-decisions.md`.
Documentation only. No repository, code or account has been created. Nothing here changes the logical architecture or any approved rule.

## 1. Scope (DEC-046)
Dabba is built and tested locally on the user's machine for now. Production hosting and external provider setup are out of scope at this stage. Only fake data is used; no real customer, cook or rider data and no real money.

## 2. Local development setup (proposal)
| Part | Local setup | Why |
|---|---|---|
| Backend | One TypeScript on Node application (TD-03) with the eight modules inside it (TD-01), run on the machine. | Same shape as the approved design, nothing extra. |
| Database | One PostgreSQL (TD-04) owned by the project: its own server folder, port and role, created from the PostgreSQL 17 programs already installed (the S-5 spike showed this works here). A second, empty database for automated tests, rebuilt each run. The existing PostgreSQL servers on this machine are not used. Schema changes are migration files (database.md). | Isolation from other work; repeatable. |
| Background worker | A second process of the same application that sends the outbox events and runs timed jobs (TD-09). | Event rule M1-FR-021 must hold locally too. |
| Operations and finance web app | A TypeScript web app run locally (TD-02). | Needed to test every operations role. |
| Customer, cook and rider apps | **Not required to pass M1.** The mobile tool fit is unverified (S-2 skipped, DEC-042) and no Android tools are installed. Proposed: test these roles through the backend's tests and a plain web screen per role first; build the phone apps when you approve the tool check. | Keeps local scope small and honest. |
| Time | An injectable clock, so cutoff, lunch and weekly payout times can be tested without waiting. | BR-004, M2-FR cutoff rules. |
| Money | A **fake payment gateway** behind the same interface the real one will use; it records instead of moving money. | M7 can be built and tested with no provider (TD-06 deferred). |
| Messages | A **message sink**: text, push and email are written to a local table and shown on a screen; delivery status can be set by hand. | M8 and sign-in codes tested with no provider (TD-07 deferred). |
| Files (photos) | A local private folder behind a storage interface. | M2-FR-25, M5 evidence. |
| Seed data | One script creating fake data: accounts for every role (section 3), cooks with menus, customers with subscriptions. Marked as test. | Repeatable demos and tests. |
| Secrets | A local settings file that is not committed. None are real. | |
| Repositories | None created. The backend repository is created only when you approve the start of implementation (workspace rule: no repository without approval). The three-repository plan (TD-10) stays the target. | |

## 3. Local sign-in for all roles (proposal)
Implements the M1-FR-015 contract with the thin sign-in of TD-08, behind a `SignInMethod` interface so a managed identity service can replace it later without changing M1's rules.
- **Phone code and email:** a code is generated, stored hashed with an expiry, and written to the message sink. Code requests and failed attempts are limited by the same code path as production, so AC-M1-18 is testable. A fixed test code is allowed **only** when the environment is `local`.
- **Accounts per role, created through the real operations** (CreateAccount, AssignRole) so the rules apply: customer A and B (shared subscription), cook 1 and 2 (invited by operations), rider, operations user, lead, administrator, finance, and one person holding two roles (to test CheckSeparation and no-self-approval).
- **Operations second step:** a second code from the sink; accounts end when idle after `[parameter]`.
- **Session:** a signed, short-lived token that holds only the account id. Roles and deactivation are read from M1 on every request, so a deactivated account stops at the next request (AC-M1-18).
- **Not shortened:** default deny, role checks, task-based visibility, refused-attempt records and the audit trail all run as in production.
- **Test-only shortcut:** a "sign in as" helper exists only in test code, is not part of the application build, refuses to start unless the environment is `local`, and has a test proving it is absent otherwise. The application fails closed if the environment is not set.
- **Parameter values locally:** where a test needs a value (code expiry, limit, idle time, retention) it is set in the registry as a **test value, labelled test**, never as a business decision; M1-FR-012 still holds (no hidden defaults).

## 4. Production decisions that can safely wait
| Decision | Why it can wait | Must be settled before |
|---|---|---|
| TD-05 hosting provider and region (D-1), OQ-099 budget, OQ-103 targets | Nothing in the code depends on it; managed database and the worker run the same anywhere. | Any shared or production environment |
| TD-06 payment gateway (S-3) and payout channel | Money runs against the fake gateway through the M7 interface. | Any real money |
| TD-07 text, push and email providers (S-6), sender registration (DLT) | Messages run through the sink. | Any real message to a real person |
| TD-08 identity service (S-4) | Local sign-in implements the same contract. | Production sign-in |
| TD-11 environments beyond local, CI, monitoring products, backup targets | Local needs none. | The first shared environment |
| OQ-101 legal entity, OQ-104, OQ-105, OQ-106 adviser checks | Affect real money, real cooks and real customers, not building. | Any real customer or real money; AR-F-011 before M7 goes live |
| S-2 mobile tool check, app store publishing | Backend and web come first. | Building the phone apps |
| Currency and time zone values | Test values locally; the M1 parameters stay Not set as business decisions. | Real prices |

## 5. What is not deferred, even locally
TD-01 (one application, modules inside), TD-04 (one relational database), TD-09 (outbox and the M1-FR-021 event rule), money as whole minor units and time in UTC (database.md), append-only audit records, default deny, provider-facing code behind interfaces, and fake data only. These keep the later move to production cheap.

## 6. Production-readiness list (kept, not dropped)
Before production the following must be done and approved: hosting and backups chosen, gateway chosen and the money structure confirmed in writing (OQ-104), message providers and sender registration, identity service or hardened sign-in, legal entity and adviser checks (OQ-105, OQ-106), the FSSAI and data-protection items (DEC-044), the S-1 device tests, security review per module, and Gate C for each module.
