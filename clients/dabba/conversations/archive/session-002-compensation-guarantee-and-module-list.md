# Session 002: Compensation rules, lunch guarantee, held-item review and module list

- Date: 2026-12-20
- Native Claude session ID: 8ec215fd-720c-4a4d-8c11-6993b59af811  (for `claude --resume`, if still available; newest session file at close time, not independently verified)
- Launched in: `C:\Users\dhanashree.naykodi_c\Desktop\FDE-Workspace\clients\dabba`
- Participants: user + Claude

## Summary of work completed
- Read the project state (PROGRESS, DECISIONS, OPEN_QUESTIONS, `requirements/rule-proposals.md` and the linked requirement files).
- Walked through Proposal 2 (compensation, OQ-009) one decision at a time with the user. All six decisions made in chat, then recorded as DEC-012 and the wording as BR-008 and BR-014 to BR-017.
- Reviewed the first draft of acceptance criteria AC-019 to AC-025; found four gaps; four further decisions made (DEC-013); criteria reworded and approved (AC-019 to AC-027, DEC-014).
- Confirmed the lunch guarantee BR-004 with a fallback to BR-014 (DEC-015).
- Reviewed the 14 held Proposed items; approved batch 5: REQ-005, REQ-008, REQ-016, BR-011 (DEC-016). Drafted and approved AC-028 to AC-033 (DEC-017).
- Approved the candidate module list (DEC-018) and added the newer rules to the module mapping.
- No code, repository, technology or client contact. Nothing pushed.

## Important discussions and explanations
- Compensation structure: customer remedy first (same whoever caused the issue), cost then follows the cause (cook: payout deduction; rider: platform for now; platform: platform; customer: none).
- A late meal was received, so a late credit is an extra cost beyond BR-001; BR-001 is not contradicted because the credit reduces what the customer pays.
- D-026 "bare the cost" is a suspected transcription error for "bear". DEC-012 follows the "party at fault bears the cost" reading. The transcript header was not edited.
- Rider pay was never discussed, so no rider deduction is built (3a); to be revisited when OQ-038 is answered.
- A rider-side hybrid (3c) and a cook-and-rider ready mark (6c) were offered and not chosen.
- BR-004: the case with no replacement cook is still undefined (OQ-010); the fallback makes the promise testable.
- Held items not approved, each waiting on a client answer: REQ-010/EC-004 (OQ-016), REQ-011/BR-007/AC-003/EC-007 (OQ-007), REQ-012 (OQ-008, OQ-033), REQ-014/BR-009 (OQ-013), BR-010 (OQ-006, OQ-034).

## Decisions
| ID | Decision | Alternatives considered | Reason | Status (Proposed / Approved / Rejected) |
|---|---|---|---|---|
| DEC-012 | Compensation: remedy first; late meal fixed credit [parameter]; wrong meal replacement else not charged; credit to advance balance only; rider-caused cost borne by platform; reporting window [parameter] hours and a photo for wrong-meal reports; any ops user decides the cause, a lead reviews contested cases; cook marks meals ready. (BR-008, BR-014 to BR-017, REQ-013, EC-008) | Fault first; no/percentage/tiered late credit; cash refund; rider deduction; one named decider; no ready mark | Customer not held up by a cook/rider dispute; BR-001 stays true; party at fault pays | Approved |
| DEC-013 | Reports without photo or after the window go to ops discretion; contested cook deduction is held, with a contest time limit; a wrong and late meal gets one remedy (the larger); a replacement means one charge for that day | Reject outright; no hold; both remedies; charge both meals | Not too strict (D-007); protects cooks; limits abuse | Approved |
| DEC-014 | Acceptance criteria AC-019 to AC-027 | Change some | Follow DEC-012, DEC-013 | Approved |
| DEC-015 | BR-004 lunch guarantee confirmed with a fallback: no meal means not charged and credited under BR-014, a platform-caused not-delivered meal | Confirm as is; hold until OQ-010 | Honest, testable promise | Approved |
| DEC-016 | Batch 5: REQ-005, REQ-008, REQ-016 and BR-011 (last two reworded for compensation items) | Approve only REQ-005 and REQ-008 | Values are configurable parameters; items follow the user's answers | Approved |
| DEC-017 | Acceptance criteria AC-028 to AC-033 | Change some | Follow REQ-008, REQ-016, BR-011 | Approved |
| DEC-018 | Candidate module list M1 to M8, no merging, M1 to M3 specified first | Merge M8 into M6 and M3 with M4; other order; hold | Held items need client input; M1 to M3 do not depend on them | Approved |

Every row above was confirmed by the user in chat on 2026-12-20.

## Open questions and unresolved issues
- OQ-009 now Answered (DEC-012).
- New: OQ-038 (how riders are engaged and paid), OQ-039 (allergy or Jain wrong meal, High), OQ-040 (late credit, reporting window, late threshold, per-customer limit, contest period, lead's target time), OQ-041 (unused balance credit when a customer leaves).
- Extended: OQ-037 (who is the designated lead), OQ-025 (cooks not yet asked about the ready mark).
- Totals: 41 questions; 22 Answered, 7 Partly answered, 12 Open; High 16, Medium 22, Low 3.
- Still unresolved: OQ-003, OQ-004 default cutoff hours, OQ-006, OQ-007, OQ-010 details, OQ-013, OQ-016, OQ-019, OQ-026, OQ-030, OQ-031, OQ-034.

## Documents and repositories modified
| Path | Change |
|---|---|
| `DECISIONS.md` | DEC-012 to DEC-018 added |
| `OPEN_QUESTIONS.md` | OQ-009 answered; OQ-037, OQ-025 extended; OQ-038 to OQ-041 added |
| `requirements/business-rules.md` | BR-004, BR-008, BR-011 Approved and reworded; BR-014 to BR-017 added |
| `requirements/business-requirements.md` | REQ-005, REQ-008, REQ-013, REQ-016 Approved (REQ-016 reworded) |
| `requirements/edge-cases.md` | EC-008 Approved |
| `requirements/acceptance-criteria.md` | AC-019 to AC-033 added and Approved |
| `requirements/rule-proposals.md` | Proposal 2 marked chosen |
| `requirements/candidate-modules.md` | Marked Approved; newer rules added to module mapping |
| `PROGRESS.md`, `PROJECT_CONTEXT.md` | Current state updated |
| `conversations/` | This archive, session log entry, index row |

No application repositories exist or were touched.

## Implementation progress and test results
None. Requirements stage only. No code, no tests.

## Blockers
- Customers and cooks have not been heard (OQ-025). The cook ready mark (BR-017) is approved but unchecked with cooks.
- Project delivery deadline unknown (OQ-003).
- Revenue model undecided (OQ-006, OQ-034).
- Several parameter values missing (OQ-040, OQ-036, OQ-004), so AC-030 cannot be tested yet.

## Next steps
1. Prepare the next client call from the open High items and the missing values (OQ-003, OQ-006, OQ-007, OQ-013, OQ-016, OQ-025, OQ-026, OQ-037 to OQ-041, OQ-004).
2. Start module documents with `/fde-sdd-module` for M1, M2 and M3, when the user decides (documentation only).
3. Revisit the held items (REQ-010, 011, 012, 014, BR-007, 009, 010, AC-003, EC-004, EC-007) when answers arrive.

## Corrections added later (dated, never edit above)
