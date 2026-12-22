# dabba-web (Level 3)

Web screens for Dabba: React, Vite and TypeScript. One app with a screen set per role (customer, cook, rider, staff). Local test only (DEC-046): it talks to `repos/dabba-backend` and nothing else. No real money, no real messages.

How to run it, how to sign in, the screen list per role and what is not built are in `README.md` (the one place for them).

## Commands
- Backend first: in `dabba-backend`, `powershell scripts/db.ps1 start`, then `npm run migrate`, `npm run seed`, and `DABBA_ENV=local npm run serve` (API on http://localhost:8787).
- Here: `npm run dev` (http://localhost:5173), `npm run typecheck`, `npm run build`. Set `VITE_API` to use another API address.
- There are no frontend tests yet. The routes behind the screens are covered by `dabba-backend/test/http.test.ts`.

## Structure
- `src/api.ts`: the only place that calls the API; error codes to plain words; money shown from whole minor units; `uploadPicture`.
- `src/auth/`: sign-in (phone and code; second step for staff). The "test handset" panel reads the local message sink.
- `src/App.tsx`: loads `/me` and shows the shell for the role: `customer/`, `cook/`, `rider/`, or `ops/` (operations, lead, administrator and finance in one shell with tabs by role).
- `src/<role>/`: one screen folder per role. `src/ops/ui.tsx` holds the shared action helper (`useRun`) used by the staff screens.

## Conventions
- The screens decide nothing about business rules: cutoffs, prices, dates that may be changed and permissions come from the backend. Show what the API says, in plain words. Do not add rules in the browser.
- Every action sends a new key (`newKey()`), so pressing twice never repeats an action.
- Test-only controls (the test handset, the pretend payment provider, the pretend photo reference) are boxed and labelled "test"; they call `/dev/...` routes that exist only in the local backend.
- No router or UI library: keep dependencies to React and Vite unless the user approves more.
- Staff tabs show only for the roles the person holds; the backend still checks every call.
