# Session 005: Local implementation of M1 to M8

- Date: 2026-12-22
- Native Claude session ID: 54557c20-bd5e-4ce5-834a-4d00597b2478  (for `claude --resume`, if still available)
- Launched in: `C:\Users\dhanashree.naykodi_c\Desktop\FDE-Workspace\clients\dabba`
- Participants: user + Claude

## Summary of work completed
- User approved creating the backend repository (`repos/dabba-backend`, local git, no remote, nothing pushed). Registered in `REPOSITORY_MAP.md`, with its own `CLAUDE.md`.
- Built and committed locally, in the agreed order, against the existing requirements, specs and tests: M1 foundation, M8 core, M3, M2, M4, M5, M6, M7, then the M8 leftovers and the M1 leftovers. The user asked for each step in chat ("Start M3" and so on).
- Each module's tasks were marked "Done (local scope, 2026-12-22)" in its `tasks.md`; held tasks stay held. `PROGRESS.md` was updated.
- Stack: TypeScript on Node, one application with the modules inside, project-owned PostgreSQL 17 (port 54329, `dabba_dev` and `dabba_test`), injectable clock, fake payment gateway, message sink and file storage behind interfaces.

## Important discussions and explanations
- No business rule was decided. Where the specs left a value or behaviour open, the code refuses with `parameter_not_set` and alerts instead of using a default; the seed and tests set labelled **test values**.
- Closing messages for each module listed the working assumptions made (all `Proposed`), for example: plan price split over the period's meal days (M7); cost amounts come from a new `m7.payout_deductions` value shape (M7); "best area match" read as the cook's own kitchen area (M4); a cook who left cannot be reinstated (M3, OQ-057); the meal time for escalation is the start of the cook's pickup window (M8).
- One change to approved behaviour: M8 delivery processing is limited to three at a time because the 60-customer volume check exhausted the database connection pool (found under TC-M2-19). Flagged to the user; no answer recorded.

## Decisions
| ID | Decision | Alternatives considered | Reason | Status (Proposed / Approved / Rejected) |
|---|---|---|---|---|
| none (no DEC- id) | Create `repos/dabba-backend` at that location and start M1 | Another location | User answered "Yes, create it" | Approved by the user in chat (action approval) |
| none | Commit locally in the backend repo and the project repo after each module; never push | Pushing | Workspace rule 8; user said "commit locally" | Approved by the user in chat |
| none | Build order M1, M8 core, M3, M2, M4, M5, M6, M7, then leftovers | Other orders | DEC-047, DEC-048 and user's step-by-step instructions | Approved (user instructions) |
| none | All working assumptions made in code (see the module closing messages and `PROGRESS.md`) | Ask for each | Existing specs leave them open | Proposed |
| none | Limit M8 delivery to three at a time | Larger pool, other approach | Pool exhaustion at launch volume | Proposed (needs the user's view) |

## Open questions and unresolved issues
- Existing questions still drive unset values: OQ-018, OQ-032, OQ-047, OQ-081, OQ-093 to OQ-097 (M8 channels and times), OQ-057 (left cook), OQ-067 (capacity cut below allocated), OQ-071 (rider contact), OQ-104 (money structure).
- New questions this session surfaced, not yet logged in `OPEN_QUESTIONS.md`: who the named approver of safety and money wording is (M8-FR-18); the exact meal time used to escalate an unconfirmed urgent notice; whether a failed delivery before pickup should pay the cook; the payout deduction and platform-cost amounts; the M6 behaviour over the exception limit (M6-F-015).

## Documents and repositories modified
| Path | Change |
|---|---|
| `repos/dabba-backend/` | New repository: migrations 001 to 009, `src/m1` to `src/m8`, `src/platform`, `test/`, `scripts/` (db, seed), `CLAUDE.md`. Committed locally only. |
| `REPOSITORY_MAP.md` | Backend repository registered |
| `modules/m1..m8/tasks.md` | Statuses for the tasks built (held tasks unchanged) |
| `PROGRESS.md` | Local implementation section, blockers, next step 26 |
| `conversations/` | This archive, log entry, index row |

## Implementation progress and test results
- Full suite: 12 test files, 223 tests passed (last run 2026-12-22, about 10 minutes); `tsc` clean. Counts by step: M1 44, plus M8 core 60, M3 82, M2 108, M4 135, M5 156, M6 182, M7 211, M8 leftovers 221, M1 leftovers 223.
- Per-test results are **not** logged in each module's `tests.md`.
- M1 launch-volume check (TC-M1-19): correctness at 2,000 customers, 15 cooks, 20 riders, 5 operations users; response and availability figures not set (OQ-032), timing not recorded.
- Not built: screens and apps; contract mocks (T-M1-009, T-M7-013 and equivalents); held tasks (platform charges, trial and referral charging, rider pay and deductions, credit caps, ratings, replies, quiet hours); M7 "cutoff passed counts as received" and redirect pricing; the M3 "next plan period" price rule; M5 rider-phone behaviour; the M8 burst test (held).

## Blockers
- Real money, providers and production hosting remain out of scope (DEC-046); OQ-104 and the adviser checks (OQ-105, OQ-106) before real money.
- Many values are unset until the client decides them (listed in `PROGRESS.md`).

## Next steps
1. User reviews the working assumptions from this session and decides the held items.
2. Log the new questions above in `OPEN_QUESTIONS.md` if the user wants them tracked.
3. Record test results in each module's `tests.md`.
4. Build screens and contract mocks, and the leftover items, when the user decides.

## Corrections added later (dated, never edit above)

### 2026-12-22: the five new questions were logged as OQ-107 (named approver of safety and money wording), OQ-108 (meal time and escalation time for urgent notices), OQ-109 (cook earning on a failed delivery), OQ-110 (deduction and platform-cost amounts), OQ-111 (approval over the exception limit). All Open, each with its working assumption marked Proposed.
