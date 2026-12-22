# Session 003: Module documentation M1 to M8 (documentation only)

- Date: 2026-12-21 (the session closed on 2026-12-22)
- Native Claude session ID: 25c99d3b-ad08-4109-8b83-d8b726b0402c  (for `claude --resume`, if still available)
- Launched in: `C:\Users\dhanashree.naykodi_c\Desktop\FDE-Workspace\clients\dabba`
- Participants: user + Claude

Scope note: this record covers DEC-019 to DEC-034 only, the work done in this session. DEC-035 to DEC-039, the `architecture/` folder and `requirements/dec-035-consistency-check.md` were created by other work in the same folder (a second session, `d371c880-6c90-4745-8074-68bec5202590`, was active at the same time). They are not described here and belong in that session's record.

## Summary of work completed
- **Client-call agenda:** a prioritised agenda from the open questions (text only; no files changed).
- **M1 to M8 documentation sets:** for each of the eight approved modules, a documentation set was drafted in `modules/m#-…/` (plan, requirements, spec, design, decisions, tests, tasks, review, plus `research.md` for recommended defaults). Everything is `Proposed`, logical and technology-neutral. No code, no technology, no repository, no payment or message provider.
- **Per-module routine:** draft all files, find about 13 findings (two or three High), write recommended defaults in `research.md`, record the confirmed working assumptions as one DEC row, update the module and neighbouring modules, then a Gate A / Gate B decision.
- **Gates:** Gate A approved and Gate B held for all eight modules (DEC-020, 022, 024, 026, 028, 030, 032, 034).
- **Project files kept current:** `DECISIONS.md`, `OPEN_QUESTIONS.md` (now OQ-001 to OQ-097), `DEPENDENCIES.md`, `TRACEABILITY.md` (with gap checks M1 to M8), `PROGRESS.md`. REQ-010 changed to Approved (DEC-027); AC-007 reworded (DEC-019).

## Important discussions and explanations
- **Working assumptions are not client decisions.** The user confirmed recommended defaults in chat so design could continue, and each is recorded as a working assumption the client has not confirmed. The unresolved details stayed in `OPEN_QUESTIONS.md`.
- **Gaps found in approved items:** BR-008 and BR-001 do not say whether a customer pays for a meal the rider could not deliver (OQ-075); BR-014 and AC-019 used "not charged" and "credited" with one meaning in a draw-down balance (resolved as a working assumption, DEC-031).
- **Module boundaries settled as working assumptions:** M6 decides the remedy and cost bearer, M7 computes and applies the amount (M7-DEC-002); M6 owns the alert and its state, M8 only delivers the message (M8-DEC-004); M4 and M5 gained operations for replacement meals (DEC-029).
- **Changes after Gate A** were recorded in the reviews of the modules they touched: M3-FR-18 and 19, M4-FR-20, M5-FR-19, a possible M2 payment-problem addition, and the new M1 operation GetContactDetails (M1-FR-016).

## Decisions
| ID | Decision | Alternatives considered | Reason | Status (Proposed / Approved / Rejected) |
|---|---|---|---|---|
| DEC-019, DEC-020 | M1 working assumptions (access and security defaults, least privilege); M1 Gate A approved, Gate B held | Stricter or looser access defaults; approve both gates | Allows design while technology is undecided | Approved by the user in chat |
| DEC-021, DEC-022 | M2 working assumptions (four High findings); M2 Gate A approved, Gate B held | Decide one by one | Keeps allergy handling a safety issue and matches REQ-002 and REQ-018 | Approved |
| DEC-023, DEC-024 | M3 working assumptions (cook onboarding, diet declaration, urgent allergen notice); M3 Gate A approved, Gate B held | Park for the client | Keeps cook supply safe and small for 15 cooks | Approved |
| DEC-025, DEC-026 | M4 working assumptions (replacement order, "can deliver" by delivery area, placeholder ranking); M4 Gate A approved, Gate B held | Map-based distance matching | Simple for 15 cooks, no map service | Approved |
| DEC-027, DEC-028 | M5 working assumptions (operations assigns riders, offline actions with phone time adjusted by clock difference); REQ-010 approved; M5 Gate A approved, Gate B held | Rider self-assignment; received time only | Explainable times; fixes the "rider does not know it was marked" problem | Approved |
| DEC-029, DEC-030 | M6 working assumptions (replacement meal flow, cause decision rules, M6-BR-04 independent reviewer); M6 Gate A approved, Gate B held | Refund instead of replacement; split cost when undecided | A decision can be contested by someone who did not make it | Approved |
| DEC-031, DEC-032 | M7 working assumptions (two amounts per meal, advance via external provider with no card data kept, negative balance flagged, refunds need a second approver, M7-DEC-002); M7 Gate A approved, Gate B held | Stop deliveries at a zero balance | A customer should not lose her lunch over a payment delay | Approved |
| DEC-033, DEC-034 | M8 working assumptions (two kinds of channel, urgent notice rules, M8-DEC-004, M1 contact read); M8 Gate A approved, Gate B held | A messaging app or phone call as an extra channel; merging M8 into M6 | Low cost and moving parts; one shared delivery service | Approved |

Anything not listed above, including every `M#-` module item and each working-assumption value, stays `Proposed`. The client has not confirmed DEC-019, 021, 023, 025, 027, 029, 031 or 033.

## Open questions and unresolved issues
- 97 open questions in total at the end of this session's work (22 Answered, 27 Partly answered, 48 Open; High 33, Medium 57, Low 7). OQ-065 to OQ-097 were added here; DEC-035 to DEC-039 later changed their status in the other session.
- Still needing the client: plan prices and the platform share (OQ-034 area), service areas and rider numbers, payment provider and channels (OQ-093), escalation times, payout and finance details, tax and invoices (OQ-091), refund policy (OQ-041), data retention (OQ-046), rider pay (OQ-038).
- Medium findings across M1 to M8 are still Open.

## Documents and repositories modified
| Path | Change |
|---|---|
| `modules/m1-platform-foundation/` to `modules/m8-notifications/` | New: all documentation sets, 8 modules |
| `DECISIONS.md` | DEC-019 to DEC-034 added |
| `OPEN_QUESTIONS.md` | OQ-065 to OQ-097 added; status and answer text updated for the working assumptions |
| `requirements/business-requirements.md` | REQ-010 changed to Approved (DEC-027) |
| `requirements/acceptance-criteria.md` | AC-007 reworded (DEC-019) |
| `DEPENDENCIES.md`, `TRACEABILITY.md`, `PROGRESS.md` | Contracts, traceability rows, gap checks (M1 to M8), module status |
| Repositories | None. No repository exists and nothing was created. |

## Implementation progress and test results
None. Documentation only. All 8 modules have test cases and tasks written; every task is Blocked; no test was run.

## Blockers
- Technology, repositories and providers are not decided (T-Mx-000). Gate B for every module also waits on the client confirming the working assumptions and on the Medium findings.
- The new M1 operation GetContactDetails and the other changes after Gate A are Proposed working assumptions.

## Next steps
- Decide whether to take the open questions to the client (the earlier agenda is a starting point).
- The architecture stage (technology, repositories, providers) is the route to Gate B; it is being handled in the other session's work.
- Review the Medium findings and the items added after each working-assumption record, which had no separate review pass.
- Commit the client repo (done by this close; local only, no push).

## Corrections added later (dated, never edit above)
