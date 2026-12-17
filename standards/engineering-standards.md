# Engineering Standards (defaults)

These are defaults. A repo's existing conventions override them (see global `CLAUDE.md` §4). Record any deliberate deviation in the repo's `CLAUDE.md`.

## Code
- Readable over clever. Small functions with one job. Names say what things are.
- Validate input at boundaries. Handle errors explicitly; never swallow them silently.
- No secrets in code or git. Use environment variables or the platform's secret store. Provide an example config (`.env.example`) without real values.
- Log useful events and errors; never log secrets or personal data.
- Prefer the standard library and already-used dependencies. Add a dependency only with a stated reason, and check its licence and maintenance.

## Git
- One repo = one purpose. Small, focused commits with clear messages (follow the repo's convention; if none, short imperative subject + why in body).
- Branch per module or change. Do not commit generated files or secrets.
- Never force-push shared branches. Never push without the user's approval.

## APIs
- Contract first: write it in the module `design.md` / `architecture/api/` before coding, and agree it with consumers.
- Consistent naming, explicit error format, pagination for lists, idempotency for payments/orders-like operations, versioning when breaking changes are unavoidable.

## Data
- Migrations are versioned and reversible where possible. Money is stored in the smallest currency unit (integers) or a decimal type, never floats. Keep an audit trail for financial changes.

## Testing
- Test behaviour, not implementation. Cover acceptance criteria, failure paths and edge cases.
- Unit tests for logic; integration tests for repo boundaries (DB, APIs); E2E for key user journeys. Record results in `tests.md`.

## Security and privacy
- Least privilege; authenticate and authorise every request; protect personal data (collect only what is needed). Details: `checklists/security-privacy.md`.

## Documentation
- Docs change with the code. Every repo has a `CLAUDE.md` (how to build, test, run) and a short architecture note.
