# dabba-backend (Level 3)

Backend for Dabba: one TypeScript on Node application, modules M1 to M8 inside it (TD-01, TD-03), plus a small HTTP layer. Specs, requirements and tests live in the project docs (`../../modules/`, `../../architecture/`), not here. Local development only (DEC-046): fake data, no real money, no providers.

Setup, run commands, test accounts, the API route table and the list of local stand-ins are in `README.md` (the one place for them). Read it before running anything.

## Commands
- `powershell scripts/db.ps1 start` / `stop`: project-owned PostgreSQL 17 (port 54329, data in `.pgdata`, git-ignored).
- `DABBA_ENV=local` is required for everything. `npm run migrate`, `npm run seed`, `npm run serve`, `npm run typecheck`, `npm test`.
- The full suite takes about 13 minutes: run it in the background and read the output file. `npx vitest run test/<file>` for one file.

## Structure
- `src/platform/`: config (fails closed unless `DABBA_ENV=local`), db, injectable clock, outbox and handled-event rule (M1-FR-021), ports with local stand-ins (message sink, assignment resolver, fake payment gateway), `files.ts` (local file stand-in).
- `src/m1/` to `src/m8/`: one folder per module, one file per concern. Operations take the module's context (`Ctx`, `M3Ctx`, ...); refusals throw `Refused(code)`. Modules talk to each other only through exported functions and outbox events, never through each other's tables.
- `src/app.ts`: `createApp(config, opts)` wires the eight modules and returns their contexts. Tests and the server both use it.
- `src/http/server.ts`: route table, bearer-token sign-in, JSON errors. It adds no business rules: every module checks the role itself.
- `scripts/`: `migrate.ts`, `seed.ts` (idempotent), `serve.ts` (API plus the job loop), `db.ps1`.
- `migrations/NNN_*.sql`: forward-only, one schema per module. `test/`: vitest against `dabba_test`, schema rebuilt per test, fake clock; `test/http.test.ts` covers the HTTP layer end to end.

## Conventions
- Money in whole minor units, time in UTC, business days as `YYYY-MM-DD` in the business time zone, append-only records enforced by triggers, default deny (`checkAccess`), no hidden parameter defaults (an unset setting refuses and alerts).
- Provider-facing code stays behind an interface in `src/platform/ports.ts`.
- A change that needs a new access rule goes in `src/m1/access.ts`; a new setting in the M1 parameter definitions with no value; a new notice type in the M8 catalogue with its wording marked as a placeholder.
- Every action that changes data takes an idempotency key; the same key twice changes nothing.
- Test values for settings are labelled test values (`set*TestValues` in `test/helpers.ts`, the seed). They are never the client's values.
- Do not invent business rules. If the spec is silent, use a clearly labelled working assumption and record it as Proposed in the project docs or `OPEN_QUESTIONS.md`.
