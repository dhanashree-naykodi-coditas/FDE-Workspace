# Session 001: Instructions check and open-questions review

- Date: 2026-12-19
- Native Claude session ID: 8c6ad494-154d-43c3-9880-a561b6e11910  (for `claude --resume`, if still available)
- Launched in: C:\Users\dhanashree.naykodi_c\Desktop\FDE-Workspace\clients\dabba
- Participants: user + Claude

## Summary of work completed
- Listed the CLAUDE.md files loaded in the session (global Level 1, Dabba Level 2; no Level 3 because no repos exist) and restated the 8 Fixed rules.
- Listed the available `fde-*` commands after a bare `/fde-` was typed. `/fde-session-close`, `/fde-onboard-client` and `/fde-onboard-repo` were not in that command list at that moment. `/fde-session-close` did run afterwards.
- Read `OPEN_QUESTIONS.md` and summarised all 29 questions by priority.

## Important discussions and explanations
- Priority counts as logged: High 13, Medium 13, Low 3. All 29 are `Open`; none answered.
- Suggested order of asking (Proposed): OQ-026, OQ-002, OQ-003 first, because they shape everything else; then the linked money cluster (OQ-005, OQ-006, OQ-014, OQ-023); then OQ-004 and OQ-010 for the lunch guarantee.
- Observation (Proposed, not applied): OQ-025 (access to real customers and cooks) and OQ-028 (customer pricing) may deserve a higher priority than Medium.
- The "who can answer" column is a guess from the transcript (OQ-026).

## Decisions
| ID | Decision | Alternatives considered | Reason | Status (Proposed / Approved / Rejected) |
|---|---|---|---|---|
| none | No decisions were made or confirmed this session. | | | |

## Open questions and unresolved issues
- No new OQ rows. All of OQ-001..OQ-029 remain Open.
- Proposed re-rating of OQ-025 and OQ-028 awaits the user's decision.

## Documents and repositories modified
| Path | Change |
|---|---|
| conversations/archive/session-001-instructions-check-and-open-questions-review.md | New (this record) |
| conversations/SESSION_LOG.md | Appended Session 001 entry |
| conversations/CONVERSATION_INDEX.md | Added row for Session 001 |
| PROGRESS.md | Last-updated date and "In progress" line only |

No repositories exist. No application code was written.

## Implementation progress and test results
None. Documentation-only session.

## Blockers
- Same as in `PROGRESS.md`: customers and cooks not heard directly; pricing and deadline not covered by the call.

## Next steps (all Proposed)
1. Decide whether to re-rate OQ-025 and OQ-028.
2. Confirm stakeholder roles and the client approver (OQ-026); settle OQ-002 and OQ-003.
3. Review the Candidate items (REQ, BR, EC) and confirm, correct or reject them.
4. Prepare the next client call from the High questions, then run `/fde-requirements-analysis`.

## Corrections added later (dated, never edit above)

### 2026-12-20: Continuation of this session (answers, requirements analysis, review)
Same native session (8c6ad494-154d-43c3-9880-a561b6e11910). The record above covers the first part only.

**Work completed**
- 2026-12-19: the user answered all 29 open questions. Recorded in `OPEN_QUESTIONS.md` (20 Answered, 9 Partly answered) with the new priorities. DEC-004 (15 cooks, 2,000 subscribers) and DEC-005 (configurable parameters) approved. The user clarified that the OQ-003 answer covers the daily lunch deadline only; the project deadline is still unknown.
- `/fde-requirements-analysis`: wording sharpened from the answers (REQ 17 to 27, BR-001..BR-011, EC-001..EC-008); acceptance criteria AC-001..AC-008 drafted; eight candidate modules grouped (`requirements/candidate-modules.md`, Proposed); OQ-030..OQ-034 logged.
- Review of the Proposed items in four batches, then the late-cancellation choice. Draft rule proposals for OQ-005 and OQ-009 in `requirements/rule-proposals.md`.

**Decisions** (all confirmed by the user in chat)
| ID | Decision | Status |
|---|---|---|
| DEC-004 | Launch assumption 15 cooks, 2,000 subscribers; 50 cooks a possible expansion | Approved |
| DEC-005 | Listed parameters are configurable, with no fixed values | Approved |
| DEC-006 | Batch 1: REQ-003, 004, 021, 022, 024, 026, BR-003, BR-005, AC-001, 004, 006, 007 (reworded), 008. REQ-011 held | Approved |
| DEC-007 | Batch 2: REQ-002, 007, 023, 025, BR-002, AC-005 | Approved |
| DEC-008 | Batch 3: REQ-001, 009, 015, 018, 019, 020, AC-009..AC-014 | Approved |
| DEC-009 | Batch 4: REQ-006, BR-006, EC-003, EC-005, EC-006, AC-015, AC-016 | Approved |
| DEC-010 | Late cancellation: option D (meal delivered and counted as received after the cutoff; ops may approve an exception; platform pays the cook). BR-012, BR-013 | Approved |
| DEC-011 | BR-001, AC-002, AC-017, AC-018, EC-001, EC-002 | Approved |

Still **Proposed** (not decided): the candidate module list; the compensation proposal for OQ-009; REQ-005, 008, 010, 011, 012, 013, 014, 016; BR-007..BR-011; AC-003; EC-004, EC-007, EC-008. BR-004 (lunch guarantee) stays Candidate: the user has not answered whether it is confirmed.

**Open questions**
37 in total: 21 Answered, 8 Partly answered, 8 Open. New: OQ-030 (is 2,000 subscribers on 15 cooks right), OQ-031 (finance users), OQ-032 (non-functional needs), OQ-033 (out of scope), OQ-034 (customer price vs cook price), OQ-035 (maximum pause), OQ-036 (what counts as a delay), OQ-037 (exception amounts and approver).

**Documents modified** (all in `clients/dabba/`)
`OPEN_QUESTIONS.md`, `DECISIONS.md`, `PROJECT_CONTEXT.md`, `PROGRESS.md`, `requirements/business-requirements.md`, `business-rules.md`, `edge-cases.md`, `acceptance-criteria.md`; new: `requirements/candidate-modules.md`, `requirements/rule-proposals.md`. No repositories exist; no application code.

**Totals now Approved:** 19 of 27 requirements, 7 of 13 rules, 5 of 8 edge cases, 17 of 18 acceptance criteria.

**Next steps (Proposed)**
1. Decide the compensation proposal (OQ-009) and answer whether BR-004 is confirmed.
2. Settle OQ-037, OQ-004 (default cutoff), OQ-030 and OQ-034 with the client; ask for the project deadline (OQ-003).
3. Approve or change the candidate module list, then `/fde-sdd-module`.
