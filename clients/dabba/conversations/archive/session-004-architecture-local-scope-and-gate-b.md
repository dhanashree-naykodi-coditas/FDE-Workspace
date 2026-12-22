# Session 004: Open-question finalisation, architecture, India research, local-development scope and Gate B

- Date: 2026-12-21 to 2026-12-22
- Native Claude session ID: d371c880-6c90-4745-8074-68bec5202590  (for `claude --resume`, if still available)
- Launched in: C:\Users\dhanashree.naykodi_c\Desktop\FDE-Workspace\clients\dabba
- Participants: user + Claude
- Note: session 003's record says DEC-035 to DEC-039 and `architecture/` come from another session; this is that session (a fork of session 003's conversation). It shared the working folder with session 003.

## Summary of work completed
- **Open questions:** the 48 Open questions OQ-030 to OQ-097 got recommendations, were corrected against the review findings, confirmed as working assumptions (DEC-035), OQ-034 and OQ-038 added (DEC-036), finalised (DEC-037) and the remaining Medium and Low findings accepted for Gate B preparation (DEC-038). Requirements, specs, tests, tasks and designs of M1 to M8 were updated; consistency check in `requirements/dec-035-consistency-check.md`; one event rule for the whole platform (M1-FR-021, at-least-once with de-duplication).
- **Architecture** (`architecture/`): overview, technology decisions TD-01 to TD-11, logical database model, review (AR-F-001 to AR-F-014), spikes plan. Direction approved (DEC-039); OQ-098 to OQ-103 accepted and TypeScript on Node and React Native recorded as working choices (DEC-040).
- **Spikes:** S-5 capacity guard passed (guarded update held exactly at capacity with 40 simultaneous clients on a throwaway PostgreSQL, since removed); S-1 offline queue logic passed (2,000 random trials, 0 failures); S-2 skipped (DEC-042); S-4, S-6, D-1 deferred; S-3 prepared only (plan, 10 gateway questions, 8 tests) (DEC-045).
- **India research** (`architecture/provider-research.md`): India provisional for research (DEC-043); payments, text, push, sign-in, hosting, FSSAI, GST, data-protection findings; proposals P-1 to P-4 approved as working assumptions (DEC-044) and added to M1, M3, M7, M8 (M3-FR-26, M7-FR-29, M7-FR-30, M1-FR-022, M1-FR-023, M8-FR-21).
- **Local-development scope** (`architecture/local-development.md`): development and testing on the user's machine, production hosting and providers out of scope (DEC-046); local setup and local sign-in approved (DEC-047).
- **Gate B:** M1 approved for the local scope (DEC-047); consolidated review of M2 to M8 found and fixed seven cross-module gaps (X-11 to X-17; new M2-FR-27, M2-FR-28, M2-FR-29, M7-FR-31, M7-FR-32); Gate B approved for M2 to M8 for the local scope (DEC-048).

## Important discussions and explanations
- A fork of this conversation ran in parallel with session 003 on the same folder; session 003's commit (c75b423) already contains this session's tracked-file changes up to its time; `architecture/` and `requirements/dec-035-consistency-check.md` were left untracked then and are committed with this close.
- Money flow under India's payment aggregator rules is the biggest production risk (OQ-104, AR-F-011): the DEC-031 model (monthly advance, credits as balance, weekly payouts after deductions) is not directly addressed by the RBI text read; a written answer from a gateway and an adviser is needed before real money.
- Local scope narrows what a pass means: phone apps and the device-level rider checks are not part of the local Gate B; they move to the phone-app stage (AR-F-010, S-2 skipped).
- Provider-facing parts are built behind interfaces with local stand-ins (fake payment gateway, message sink, local file folder, injectable clock, local sign-in).

## Decisions
| ID | Decision | Alternatives considered | Reason | Status |
|---|---|---|---|---|
| DEC-035 | 46 recommendations for the Open questions confirmed as working assumptions | Wait for client confirmation | User: no client confirmation needed | Approved |
| DEC-036 | OQ-034 and OQ-038 working assumptions (revenue model kept unresolved; rider engagement) | Leave Open | Cover the two last Open items | Proposed (recorded as such) |
| DEC-037 | Finalisation of the Open questions and module updates | Hold | | Approved |
| DEC-038 | Remaining Medium and Low findings accepted for Gate B preparation; 14 owner items accepted as working assumptions | Close in substance | | Approved |
| DEC-039 | Architecture direction (TD-01, 04, 09, 11 in full; TD-10 as a plan; TD-02, 03, 05 to 08 as directions) | Decide each product now | Choose products later | Approved |
| DEC-040 | OQ-098 to OQ-103 accepted; TypeScript on Node and React Native recorded | Name providers | | Approved |
| DEC-041 | Run spikes S-2, S-1, S-5, S-4 as throwaway work | Wait for the country | | Approved |
| DEC-042 | S-2 skipped; React Native fit unverified (AR-F-010, accepted risk) | Install mobile tools now | Avoid large install | Approved |
| DEC-043 | India provisional launch country for research and comparisons | Several countries | | Approved |
| DEC-044 | P-1 to P-4 (FSSAI number, weekly payout with held contested amounts, consent and incident records, no GST line yet) as working assumptions; not legal advice | Hold for advisers | | Approved |
| DEC-045 | S-3 prepared only; no account, contact or run | Run S-3 | | Approved |
| DEC-046 | Development and testing local; production hosting and provider setup out of scope | Production first | User scope statement | Approved (scope) |
| DEC-047 | Local setup and local sign-in approved; M1 Gate B approved for the local scope | Setup only | | Approved |
| DEC-048 | Gate B approved for M2 to M8 for the local scope | Some modules only | | Approved |

## Open questions and unresolved issues
- 106 questions in total: 76 Answered, 29 Partly answered, 1 Open (OQ-104).
- **OQ-104** (money structure under India's payment aggregator rules, High, Open); **OQ-105** (FSSAI and GST), **OQ-106** (legal entity, DLT, DPDP) Partly answered.
- Held items unchanged: free trial and referral details (BR-007 Proposed, T-M2-015), BR-009, BR-010 (revenue model, no commission assumed).
- Production-readiness list: `architecture/local-development.md` section 6.

## Documents and repositories modified
| Path | Change |
|---|---|
| `DECISIONS.md` | DEC-019 to DEC-048 rows (DEC-035 onward from this session) |
| `OPEN_QUESTIONS.md` | OQ-098 to OQ-106 added; statuses and working assumptions for the 48 questions |
| `TRACEABILITY.md`, `DEPENDENCIES.md`, `PROGRESS.md` | Rows and sections added for each stage; current state refreshed at close |
| `requirements/dec-035-consistency-check.md` | New: consistency checks, X-1 to X-17 |
| `architecture/` | New: overview, technology-decisions, database, review, spikes, spikes/, provider-research, local-development |
| `modules/m1..m8/` | requirements, spec, design, tests, tasks, review updated; Gate B rows approved for the local scope |
| Repositories | None created |

## Implementation progress and test results
- No product code and no repository. Throwaway spikes only: S-5 and S-1 results in `architecture/spikes/`; scratch files and the temporary PostgreSQL server were removed.

## Blockers
- Backend repository not yet approved (first implementation step).
- OQ-104 before M7 touches real money; adviser checks (OQ-105, OQ-106) and the legal entity before real customers; hosting, gateway, message providers and identity service before production.

## Next steps
1. Approve creating the backend repository (git-ignored folder under `repos/`, set up per `architecture/local-development.md`).
2. Implement in dependency order: M1, M8 core (sign-in codes and message sink), M3, M2, M4, M5, M6, M7; each task against its acceptance criteria and tests; `/fde-code-review` and Gate C per module.
3. Keep OQ-104 to OQ-106 and the production-readiness list visible.

## Corrections added later (dated, never edit above)
