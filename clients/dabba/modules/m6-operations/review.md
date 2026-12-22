# M6 Operations: Review

Status: Gate A approved; Gate B approved for the local-development scope (DEC-048) · Last updated: 2026-12-21 · Owner of facts: findings and approvals

Reviewed against the requirements, architecture, security and UX checklists at the logical level. Nothing here is approved.

## Findings
| ID | Area | Finding | Severity | Recommendation | Status | Decision |
|---|---|---|---|---|---|---|
| M6-F-001 | requirements | **Replacement meal.** BR-014 says a replacement is sent if there is time before the delivery deadline, but nothing says who cooks it, who delivers it, how the time left is judged, or whether it must be the same cook. M4 and M5 have no operation for it. AC-020 cannot be fully tested (OQ-079). | High | Define the replacement flow with the client; until then M6 only records the report and the remedy "replacement due". | Resolved as a working assumption (DEC-029, 2026-12-21): M6 asks M4, which uses its existing rule; M5 creates an urgent task; no replacement in time means not charged. The time value, refund instead of replacement and wording are open (OQ-079) | User (chat, 2026-12-21) |
| M6-F-002 | requirements | **Cause decision rules.** Any operations user decides (BR-016), so two users could decide the same case differently, and there is no rule for a case whose cause cannot be decided from the evidence: who bears the cost is not defined (OQ-080, M6-EC-04). | High | Agree a short guidance, an order of evidence, and a default bearer for an undecided case. | Resolved as a working assumption (DEC-029, 2026-12-21): evidence-order guidance, a required one-line reason, an undecided case borne by the platform and listed weekly for the lead. M6-BR-04 approved. Client acceptance, the delay figure (OQ-036) and the leads (OQ-037) are open (OQ-080) | User (chat, 2026-12-21) |
| M6-F-003 | requirements | Alerts: what counts as a delay (OQ-036), the channel (OQ-018), who must act and how fast (OQ-081) are not defined; AC-014 and M6-NFR-02 have no value. | Medium | Ask the client; keep the values in M1. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M6-F-004 | requirements | Exceptions: who approves, valid reasons, a limit per customer and the cook payment are open (OQ-037, OQ-082); an exception after allocation or pickup is not defined (M6-EC-09). | Medium | Ask the client; define the effect on M4 and M5. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M6-F-005 | requirements | Replies and contests: the form of a reply, the time to reply and who reviews when the lead also decided are not defined (OQ-083, M6-EC-08, M6-BR-04 is my proposal). | Medium | Confirm independence with the client. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M6-F-006 | requirements | Customer report details: how a report is made, how many photos, what proof a late report needs, and whether the customer can add detail are not defined (OQ-084). | Medium | Define with M2's report entry. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M6-F-007 | security | Abuse: the customer is paid first, so repeated reports are a risk; no limit or flag exists (OQ-085, held M6-FR-17). Allergy consequences for a cook are open (OQ-039). | Medium | Propose a limit and a flag; legal wording to the client's adviser. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M6-F-008 | requirements | Parameters: the window, "late", the late credit, the contest period, the lead's target time, the replacement time and the cook payment have no values and are not yet confirmed parameters (OQ-040, OQ-037, OQ-047). | Medium | Ask the client; keep in M1. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M6-F-009 | architecture | **M6 and M7 boundary.** M6 decides the remedy and bearer; M7 holds money. M7 is not specified, so who computes amounts, who holds a held deduction and how a release works is open (M6-DEC-005). | Medium | Settle when M7 is specified. | Resolved as a working assumption (DEC-031, 2026-12-21): M6 sends no amount; M7 reads values from M1, computes and applies once (M7-DEC-002) | User (chat, 2026-12-21) |
| M6-F-010 | security | Photos and replies are personal data with no retention or reader rule (OQ-046); evidence snapshots grow the record. | Medium | Define retention with M1. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M6-F-011 | tests | TC-M6-06, 15, 17, 23 and 24 are held on open questions. All Approved criteria (AC-014, AC-018 to AC-024, AC-026, AC-027, AC-033) have a test, except AC-020 which is partly held. | Low | Complete when the questions are answered. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M6-F-012 | requirements | Reports and dashboards (OQ-086) and rider deductions (OQ-038) are held; M6-FR-17 to 19 have no acceptance. | Low | Specify when decided. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M6-F-013 | ux | Operations app screens are not designed; a three-person team handles alerts at lunchtime (M6-NFR-06). The language and platform are open (OQ-022). | Low | UX review once the platform is decided. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |

No Critical finding. The two High findings (M6-F-001, M6-F-002) were resolved as working assumptions by the user on 2026-12-21 (DEC-029), and M6-BR-04 was approved; the client still has to confirm the open details. The Medium and Low findings remain Open. After DEC-029 the module gained M6-FR-16 (now defined), AC-M6-16, TC-M6-26, M6-DEC-008 and 009, and changes to M6-FR-04, M6-FR-06, M6-EC-04, M6-EC-08 and TC-M6-06, 10, 15 and 23; these have not had a separate review pass and are Proposed. M4 and M5 each gain a replacement operation, a change after their Gate A (noted in their reviews). Recommended defaults are in `research.md`.

## Gates
| Gate | Condition | Status | Approved by | Date |
|---|---|---|---|---|
| A: ready for design | requirements reviewed, sources and open questions recorded, no Critical finding | Pending. The open questions that affect M6 are OQ-079 to OQ-086 and OQ-018, OQ-036, OQ-037, OQ-038, OQ-039, OQ-040, OQ-045. The two High findings are resolved as working assumptions (DEC-029). **Approved (DEC-030).** | User (chat) | 2026-12-21 |
| B: ready to implement | spec, design, tests, tasks reviewed; no Critical/High open | **Approved for the local-development scope only (2026-12-22, DEC-048).** Covers building and testing M6 on the user's machine with fake data (DEC-046, DEC-047, `architecture/local-development.md`). Not covered: the backend repository (own approval when implementation starts), production, any hosting or provider, real data or money. Earlier hold: DEC-038. | User (chat) | 2026-12-22 |

## Change note, DEC-035 (2026-12-21)

DEC-035, DEC-036 and DEC-037 add working assumptions to this module (sections headed "DEC-035 working assumptions" in requirements, spec, tests and tasks). They were added after this module's Gate A. **No gate was re-run and no gate status changed here.** Gate A and Gate B stay as recorded in the gate table above; a focused re-review of the added items is still due before Gate B. The cross-module check is in `requirements/dec-035-consistency-check.md`. All new tasks are Blocked.

## Review of the DEC-035 additions (2026-12-21)

Checked against the requirements, architecture, security and privacy, UX and test checklists, and against the approved rules (BR-001 to BR-017, REQ approvals, DEC-019 to DEC-034). **Result: not passed.** The findings below are Open. No gate status changed. Gate B stays held. A High finding blocks Gate B, not Gate A.

| ID | Area | Finding | Severity | Resolution (proposed) | Status | Approved by |
|---|---|---|---|---|---|---|
| M6-F-014 | design | The added requirements, acceptance criteria, tests and tasks have no matching entries in design.md (no logical operations, data or events for the DEC-035 items). | High | Extend design.md for every new requirement of this module, then re-run this review. | Closed by the re-review of 2026-12-21 (design covers the requirement) | none |
| M6-F-015 | testability | AC-M6-17 says an approval over the limit is "refused or goes to the lead". Two outcomes cannot be tested as one. | Medium | Choose one outcome in design. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M6-F-016 | requirements | M6-FR-21 only flags credits above a monthly total. A cap would change BR-014 and is not assumed (X-8). | Low | Owner decision. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |

## Re-review of the DEC-035 designs (2026-12-21)

Checked every row of "DEC-035 design additions" against its requirement, acceptance criteria, tests and tasks, the approved rules, and the architecture, security and privacy, API and test checklists. Coverage: every new requirement has a design row. **The eight High design findings are closed because the design now covers their requirements. The re-review is not a gate: no gate changed and Gate B stays held.**

| ID | Area | Finding | Severity | Resolution (proposed) | Status | Approved by |
|---|---|---|---|---|---|---|
| M6-F-017 | dependencies | M6-FR-21 totals a customer's credits per month from M7, but M7 offers no read of credit totals. | Medium | Add a read operation to the M7 design and to DEPENDENCIES.md. | Closed by the fix of 2026-12-21 | none |

## Gate B readiness after DEC-038 (2026-12-21)

Met: the working assumptions are accepted and every Medium and Low finding is accepted for Gate B (open points kept in each finding). Not met: (1) technology, repositories and providers are not decided (T-x-000 task of this module); (2) contracts with the neighbouring modules exist only at the logical level and are not final; (3) the Gate B review of this module has not been run. **Gate A and Gate B statuses are unchanged; Gate B stays held.**

## Gate B review for the local-development scope, consolidated pass M2 to M8 (2026-12-22)
Basis: DEC-047 and `architecture/local-development.md`. Checked: coverage complete; no open finding beyond those accepted in DEC-038; M6 keeps alert state and M8 only delivers (DEC-033); contracts with M2 (ApplyApprovedException), M4, M5, M7 and M8 match; the separation checks use M1's CheckSeparation. **Local scope:** no external service is needed. **Result:** no Critical or High finding open; **M6 Gate B can pass for the local scope**; not recorded as passed.
