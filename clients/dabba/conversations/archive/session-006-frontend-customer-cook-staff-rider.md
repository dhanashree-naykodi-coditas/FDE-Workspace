# Session 006: Frontend for customer, cook, staff and rider

- Date: 2026-12-22
- Native Claude session ID: 54557c20-bd5e-4ce5-834a-4d00597b2478  (for `claude --resume`, if still available; the same native conversation as session 005, continued)
- Launched in: `C:\Users\dhanashree.naykodi_c\Desktop\FDE-Workspace\clients\dabba`
- Participants: user + Claude

## Summary of work completed
- Inspected the repositories first: no frontend repository, no HTTP layer in the backend (modules were callable only as code), and no ready cook in the seed.
- User approved a new repository `repos/dabba-web` (React, Vite, TypeScript; local git, no remote) in chat. Registered in `REPOSITORY_MAP.md`, with its own `CLAUDE.md`.
- Backend: small HTTP layer on Node's built-in server (`src/http/server.ts`, `npm run serve`, port 8787, a 3-second job loop for module events); local-only `/dev` routes for the test handset and the pretend payment provider; the seed now creates a ready cook (via M3) and a ready rider (via M5).
- Customer screens: sign-in (phone and code), subscribe (address, cook list, plan, pretend payment), my meals (skip, pause, report), notices, my diet, send a meal to another address, photos on a report.
- Cook screens: today's meals and ready mark, weekly menu, capacity per weekday, price, days off, kitchen profile, diets, replacement opt-in.
- Staff screens (one shell, tabs by role): Today (numbers, capacity shortfall, alert inbox), Cases, Cooks, Deliveries (group, assign riders, invite and activate riders), Finance (month, differences, close, payout run, ledger), Settings (all 55 settings; only an administrator can change).
- Rider screens: today's stops, pickup, delivered, left at reception, could not deliver with a reason, returned, steel-box counts.
- New backend reads and routes: `/cook/*`, `/ops/*`, `/finance/*`, `/parameters*`, `/rider/*`, `/uploads`, `/files/:ref`, `/dietary-terms`; list reads for cooks, riders, cases and parameters; migration 010 (local file stand-in table).
- Records updated: `PROGRESS.md` (notes 27 to 31), `REPOSITORY_MAP.md`, `PROJECT_CONTEXT.md`.

## Important discussions and explanations
- Screens decide nothing about business rules: cutoffs, prices, permissions and refusals come from the backend and are shown in plain words. A rule I had added in the cook screen ("mark ready only on the day itself") was removed for this reason.
- Every UI action sends a new idempotency key, so pressing twice never repeats an action. Staff sign-in includes the second step; staff routes refuse until it is done.
- A rider sees only today's tasks (M5), so the seeded rider's task for tomorrow shows nothing today; actions were verified through the HTTP test, not the browser.
- Report photos are kept in the database as a local stand-in (DEC-046 scope).

## Decisions
| ID | Decision | Alternatives considered | Reason | Status (Proposed / Approved / Rejected) |
|---|---|---|---|---|
| (none) | New repository `repos/dabba-web` | Screens inside the backend repo; another location | Three-repository direction (TD-10), separate release rhythm | Approved by the user in chat (no DEC id recorded) |
| (none) | React + Vite + TypeScript for the web screens | Plain TypeScript and HTML | Matches TD-02; parts carry over to React Native later | Approved by the user in chat |
| (none) | One staff shell with tabs by role | Separate apps for operations and finance | Fewer parts; the backend still checks every call | Proposed |
| (none) | Report photos stored in the database (`platform.file`, JPEG, PNG, WebP, up to 2 MB, owner or staff read only) | Real object storage; no photos | No storage provider in local scope | Proposed (local stand-in only) |
| (none) | Rider contact through a platform reference, "left at reception" with a pretend photo reference | Real phone numbers; real camera | OQ-071 undecided; no camera in local scope | Proposed |

## Open questions and unresolved issues
- OQ-107 to OQ-111 remain open (from session 005).
- New, not yet logged in `OPEN_QUESTIONS.md`: real storage, size limit and retention period for report photos (personal data).
- Settings shown on the staff screen come from local seed values; they are test values, not the client's.

## Documents and repositories modified
| Path | Change |
|---|---|
| `repos/dabba-web/` | New repository: customer, cook, staff and rider screens, sign-in, API wrapper |
| `repos/dabba-backend/` | HTTP layer, `scripts/serve.ts`, new routes and list reads, migration 010, `src/platform/files.ts`, seed cook and rider, `test/http.test.ts` (6 tests) |
| `REPOSITORY_MAP.md` | `dabba-web` row |
| `PROGRESS.md` | Notes 27 to 31 |
| `PROJECT_CONTEXT.md` | Frontend status line |
| `conversations/` | This archive, log entry, index row |

## Implementation progress and test results
- Full backend suite after the last backend change: 13 files, 229 tests passing; `tsc` clean in both repos.
- Clicked through in the browser pane: customer sign-up, address, cook list, pretend payment, skip, diet, redirect; cook sign-in, menu save, tomorrow's meal in her list, capacity, price and kitchen tabs load; staff (lead) Today, Deliveries (assigned a rider), Cooks, Finance, Settings; rider sign-in and the empty state.
- Not clicked through: customer pause, report and notices; the photo picker and sending a report; cook capacity, price, days off and profile saves; staff Cases with a real case, cook and rider status changes, payout run, month close, changing a setting; rider tap actions. The HTTP tests cover the routes behind these, not the screens.

## Blockers
- None. The user's closing request to "also push all sessions and conversations" conflicts with the workspace rule that client repositories have no remote approval and client data never goes to the global repo; it needs the user's answer on where to push (see Next steps).

## Next steps
- Decide the push request: the project repo and the two app repos have no remote. Pushing needs the user to name a remote for each and confirm; client data must never go to the global workspace repo.
- Remaining unbuilt staff screens: refunds, manual allocation, exception approval, contest review, incident records, role assignment.
- Not built for riders: saved-on-phone day, wiping it at day end, "not sent, retrying" status, real camera, live location.
- Record test results in each module's `tests.md`; contract mocks; answer OQ-107 to OQ-111; log the photo-retention question.

## Corrections added later (dated, never edit above)
