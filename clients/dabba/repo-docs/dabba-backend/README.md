# dabba-backend

Backend for Dabba, a marketplace that connects home cooks with office workers and students for daily home-cooked meals on a monthly subscription. One TypeScript on Node application with eight modules inside it.

**Local development only.** Everything here uses fake data. There is no real money, no real message sending and no production provider. The application refuses to start unless `DABBA_ENV=local`.

The web screens live in the sibling repository `dabba-web`. Requirements, specifications, decisions and open questions live in the project documents (`clients/dabba/` in the FDE workspace), not here.

## Modules

| Module | What it does | Code |
|---|---|---|
| M1 Platform | Accounts, roles, access rules, sign-in, settings (parameters), audit records, consent, events | `src/m1/` |
| M2 Subscriptions | Customers, addresses, diet, plans, skip, pause, redirect, shared and trial plans, reports | `src/m2/` |
| M3 Cooks and menus | Cook onboarding and status, menus, capacity, price, days off, ready mark | `src/m3/` |
| M4 Allocation | Gives each meal day to a cook, replacements, holds, capacity shortfall | `src/m4/` |
| M5 Delivery | Delivery tasks, rider assignment, pickup, delivered, failed, steel boxes | `src/m5/` |
| M6 Operations | Alerts, customer reports and cases, exceptions, remedies | `src/m6/` |
| M7 Payments | Ledger, advance payments, charges, refunds, cook payouts, month close | `src/m7/` |
| M8 Notifications | Notices, channels, retries, escalation, preferences, delivery log | `src/m8/` |
| HTTP layer | Small JSON API over the modules (built-in Node server, no framework) | `src/http/server.ts` |

## First-time setup

Needs Node 24 and PostgreSQL 17 (`C:\Program Files\PostgreSQL\17`). The database is project-owned: its own cluster on port 54329, data in `.pgdata` (git-ignored).

```powershell
npm install
& "C:\Program Files\PostgreSQL\17\bin\initdb.exe" -D .pgdata -U dabba --auth=trust -E UTF8
powershell scripts/db.ps1 start
& "C:\Program Files\PostgreSQL\17\bin\createdb.exe" -h localhost -p 54329 -U dabba dabba_dev
& "C:\Program Files\PostgreSQL\17\bin\createdb.exe" -h localhost -p 54329 -U dabba dabba_test
```

## Run

```powershell
powershell scripts/db.ps1 start        # database (stop with: powershell scripts/db.ps1 stop)
$env:DABBA_ENV = 'local'
npm run migrate                        # forward-only SQL in migrations/
npm run seed                           # fake accounts, one ready cook, one ready rider; safe to run again
npm run serve                          # API on http://localhost:8787 (set PORT to change)
```

`npm run serve` also runs a 3-second job loop that delivers module events and sends due notices.

Optional settings: `DATABASE_URL` (default `postgres://dabba@localhost:54329/dabba_dev`), `SESSION_SECRET`, `FIXED_TEST_CODE`.

## Test

```powershell
npm run typecheck
npm test                               # 13 files, 229 tests, about 13 minutes
npx vitest run test/http.test.ts       # the HTTP layer only, about 10 seconds
```

Tests run against `dabba_test` and rebuild the schema for each test with a fake clock. The tests build whole worlds, so they are slow by design.

## Local test accounts

Seeded by `npm run seed`. Sign-in codes are never sent anywhere: they are written to a local message sink and shown by `GET /dev/handset?identifier=<phone>` (the web app shows it as the "test handset"). Staff roles must complete a second code step.

| Phone | Role |
|---|---|
| +910000000001, +910000000002 | administrator |
| +910000000003 | operations |
| +910000000004 | lead (also operations) |
| +910000000005 | finance |
| +910000000006 | operations and administrator |
| +910000000011, +910000000012 | customer |
| +910000000022 | cook (Cook 1, active, areas north and south) |
| +910000000032 | rider (Rider 1, active) |
| +910000000031 | rider account without a delivery profile (old seed, not usable for deliveries) |

Customers can also sign up on their own through `POST /auth/sign-up`.

## API

JSON over HTTP with a bearer token from `POST /auth/verify`. Refusals return `{ "error": "<code>" }` (401 not signed in, 403 not allowed, 404 not found, otherwise 400). Every module checks the role itself; the HTTP layer adds no rules.

| Area | Routes |
|---|---|
| Sign-in | `POST /auth/request-code`, `/auth/verify`, `/auth/sign-up`, `/auth/second-step/request`, `/auth/second-step/complete`, `/auth/sign-out`; `GET /me` |
| Customer | `GET /plans`, `/addresses`, `/diet`, `/dietary-terms`, `/cooks/suggest`, `/subscriptions`, `/subscriptions/:id`, `/balance`, `/receipts/:ref`, `/notices`, `/files/:ref`; `POST /addresses`, `/subscriptions`, `/subscriptions/:id/pay`, `/skip`, `/pause`, `/redirect`, `/report`, `/uploads`, `/notices/:id/confirm`; `PUT /diet`, `/preferences/:type` |
| Cook | `GET /cook/overview`, `/cook/day`; `PUT /cook/profile`, `/cook/diets`, `/cook/replacements`, `/cook/capacity`, `/cook/price`, `/cook/menu`; `POST /cook/unavailable`, `/cook/ready` |
| Operations | `GET /ops/daily`, `/ops/alerts`, `/ops/cases`, `/ops/cases/:id`, `/ops/cooks`, `/ops/riders`, `/ops/deliveries`; `POST` alert acknowledge and resolve, case accept, refuse and decide, cook and rider invite, check, registration and status, `/ops/deliveries/assign`; `PUT /ops/cooks/:id/areas` |
| Rider | `GET /rider/tasks`; `POST /rider/tasks/:id/pickup`, `/deliver`, `/not-delivered`, `/return`, `/box` |
| Finance | `GET /finance/month/:month`, `/finance/ledger`; `POST /finance/month/:month/close`, `/finance/payouts/run`, `/finance/payouts/retry` |
| Settings | `GET /parameters`; `POST /parameters/:name`, `/parameters/values/:id/approve` |
| Local only | `GET /dev/handset`; `POST /dev/payments/:ref/confirm`, `/dev/payments/:ref/fail` (the pretend payment provider) |

Actions that change something accept a `key`. Sending the same key twice changes nothing the second time.

## What is a local stand-in

- Messages: written to `m8.sink`, never sent.
- Payments: a pretend gateway; the `/dev/payments` routes confirm or fail a payment.
- Files: report photos are stored in the database (`platform.file`; JPEG, PNG or WebP, up to 2 MB; the owner and staff can read them). Real storage, size limits and retention are not decided.
- Settings: values from the seed are test values. A setting with no value is "not set": features that need it refuse and operations is alerted. Nothing is filled in by default.

## Not built yet

Contract mocks for M2 to M8, launch-volume checks, items held on open questions (see the project's `OPEN_QUESTIONS.md`), and HTTP routes for refund requests, manual allocation, exception approval, contest review, incident records and role assignment (the module functions exist).
