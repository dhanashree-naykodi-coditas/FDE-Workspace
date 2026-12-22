# M8 Notifications: Review

Status: Gate A approved; Gate B approved for the local-development scope (DEC-048) · Last updated: 2026-12-21 · Owner of facts: findings and approvals

Reviewed against the requirements, architecture, security and UX checklists at the logical level. Nothing here is approved.

## Findings
| ID | Area | Finding | Severity | Recommendation | Status | Decision |
|---|---|---|---|---|---|---|
| M8-F-001 | requirements | **Channels and fallback.** Nothing says how any audience is reached: customers, cooks, riders, operations or finance. OQ-018 gave the alerts but not the channel; OQ-022 left platforms and languages open; the pilot used messaging groups (D-030). REQ-023 and AC-014 can't be tested, sign-in codes can't be built, and a per-message cost and an external provider are unknown (OQ-093). | High | Settle the channel per audience with the client, with a second channel for urgent notices; until then M8 specifies the routing as configuration only. | Resolved as a working assumption (DEC-033, 2026-12-21); the channels per audience, provider, budget and languages stay open (OQ-093) | DEC-033 |
| M8-F-002 | requirements | **Urgent notices and "delivered".** An allergen change (M3-FR-16) and a safety incident (M6-FR-11) are urgent, but nothing says what counts as delivered (a delivery report, a read, an acknowledgement), within what time, and what operations does when a customer with a restriction can't be reached before her meal (OQ-094, M8-EC-06). | High | Define delivered, the time, and the operations action with the client. | Resolved as a working assumption (DEC-033, 2026-12-21); the escalation time, whether confirmation is wanted and the operations policy stay open (OQ-094) | DEC-033 |
| M8-F-003 | requirements | Notice list, wording and languages: the catalogue is mine, wording and languages are not decided, and safety and money notices may need the client's legal adviser (OQ-095, OQ-022). | Medium | Ask the client; keep wording out of the modules. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M8-F-004 | security | Contact details, consent and opt-out: which notices are essential, whether a person may opt out of the rest, a per-person daily limit, and quiet hours are not decided (OQ-096, M8-FR-14, M8-FR-16). | Medium | Confirm the essential list and the limit. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M8-F-005 | security | The delivery log holds who was told what; retention, who reads it and any link to account deletion are open (OQ-096, OQ-046). | Medium | Define with M1. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M8-F-006 | requirements | Parameters: channels, retry limits, wait before the fallback, the urgent escalation time, code life and limits have no values and are not yet confirmed parameters (OQ-047, OQ-093, OQ-094). | Medium | Ask the client; keep in M1. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M8-F-007 | architecture | **Boundary with M6:** M8-DEC-004 proposes that M6 owns the alert and its state and M8 delivers the message. The module list said M8 might merge with M6 (candidate-modules). Not yet confirmed. | Medium | Confirm M8-DEC-004 and keep M8 separate. | Resolved as a working assumption (DEC-033, 2026-12-21) | DEC-033 |
| M8-F-008 | architecture | **New M1 operation needed.** M8 needs to read an account's contact details and language, and only M8 may call it. M1 (Gate A approved) has no such operation; this is a change after M1 Gate A. | Medium | Add it to M1 when this finding is confirmed, and record it in M1's review. | Resolved as a working assumption (DEC-033, 2026-12-21); GetContactDetails added to M1 as a change after Gate A | DEC-033 |
| M8-F-009 | security | Sign-in codes go through M8 (M8-DEC-006): a slow or lost code blocks login, and a code in a log is a risk. The "never stored or logged in clear" rule is my proposal. | Medium | Confirm with the security review at the architecture stage. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M8-F-010 | ux | Alert storm: a burst of alerts at lunch to about three people; grouping is split between M6 (alerts about the same meal) and M8 (duplicates) with no rule for the rest (M8-EC-04, M8-EC-05, OQ-081). | Medium | Decide who groups and any limit with the client. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M8-F-011 | tests | TC-M8-14, 16, 17, 18 and 19 are held on open questions. All Approved criteria (AC-005, AC-014) have a test. | Low | Complete when the questions are answered. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M8-F-012 | requirements | A customer notice history or inbox, replies, and delivery status for customers are held (OQ-078, OQ-097); M8-FR-15 to 17 have no acceptance. | Low | Specify when decided. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M8-F-013 | ux | Message wording and screens are not designed; cooks may be low-tech users (my inference from D-003, not a stated fact); language is open (OQ-022). | Low | UX review once the platform and languages are decided. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |

No Critical finding. The two High findings (M8-F-001, M8-F-002) concerned missing rules, not mistakes in the documents; both are resolved as working assumptions (DEC-033, 2026-12-21) and the client has not confirmed them. Recommended defaults for both and for M8-DEC-004 with the new M1 contact read are in `research.md` (Proposed, nothing decided).

## Gates
| Gate | Condition | Status | Approved by | Date |
|---|---|---|---|---|
| A: ready for design | requirements reviewed, sources and open questions recorded, no Critical finding | Approved (DEC-034). The open questions that affect M8 stay parked: OQ-093 to OQ-097 and OQ-018, OQ-022, OQ-036, OQ-046, OQ-047, OQ-076, OQ-078, OQ-081. | User (chat) | 2026-12-21 |
| B: ready to implement | spec, design, tests, tasks reviewed; no Critical/High open | **Approved for the local-development scope only (2026-12-22, DEC-048).** Covers building and testing M8 on the user's machine with fake data (DEC-046, DEC-047, `architecture/local-development.md`). Not covered: the backend repository (own approval when implementation starts), production, any hosting or provider, real data or money. Earlier hold: DEC-038. | User (chat) | 2026-12-22 |

## Change note, DEC-035 (2026-12-21)

DEC-035, DEC-036 and DEC-037 add working assumptions to this module (sections headed "DEC-035 working assumptions" in requirements, spec, tests and tasks). They were added after this module's Gate A. **No gate was re-run and no gate status changed here.** Gate A and Gate B stay as recorded in the gate table above; a focused re-review of the added items is still due before Gate B. The cross-module check is in `requirements/dec-035-consistency-check.md`. All new tasks are Blocked.

## Review of the DEC-035 additions (2026-12-21)

Checked against the requirements, architecture, security and privacy, UX and test checklists, and against the approved rules (BR-001 to BR-017, REQ approvals, DEC-019 to DEC-034). **Result: not passed.** The findings below are Open. No gate status changed. Gate B stays held. A High finding blocks Gate B, not Gate A.

| ID | Area | Finding | Severity | Resolution (proposed) | Status | Approved by |
|---|---|---|---|---|---|---|
| M8-F-014 | design | The added requirements, acceptance criteria, tests and tasks have no matching entries in design.md (no logical operations, data or events for the DEC-035 items). | High | Extend design.md for every new requirement of this module, then re-run this review. | Closed by the re-review of 2026-12-21 (design covers the requirement) | none |
| M8-F-015 | requirements | M8-FR-18 needs a named approver of safety and money wording, and nobody is named. The essential-notice list (M8-FR-19) is a new rule. | Low | Owner names the approver and confirms the list. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |

## Re-review of the DEC-035 designs (2026-12-21)

Checked every row of "DEC-035 design additions" against its requirement, acceptance criteria, tests and tasks, the approved rules, and the architecture, security and privacy, API and test checklists. Coverage: every new requirement has a design row. **The eight High design findings are closed because the design now covers their requirements. The re-review is not a gate: no gate changed and Gate B stays held.**

| ID | Area | Finding | Severity | Resolution (proposed) | Status | Approved by |
|---|---|---|---|---|---|---|
| M8-F-016 | none | No new finding. The open points are already M8-F-015 and the held items. | Low | None. | Closed | none |

## Gate B readiness after DEC-038 (2026-12-21)

Met: the working assumptions are accepted and every Medium and Low finding is accepted for Gate B (open points kept in each finding). Not met: (1) technology, repositories and providers are not decided (T-x-000 task of this module); (2) contracts with the neighbouring modules exist only at the logical level and are not final; (3) the Gate B review of this module has not been run. **Gate A and Gate B statuses are unchanged; Gate B stays held.**

## Gate B review for the local-development scope, consolidated pass M2 to M8 (2026-12-22)
Basis: DEC-047 and `architecture/local-development.md`. Checked: coverage complete; no open finding beyond those accepted in DEC-038; the notice catalogue now has a sending requirement in every listed module (M2-FR-29, M7-FR-32; the others already had them); M1's SendVerificationCode use is named in the M1 design (X-15). **Local scope:** delivery goes to the message sink; text and push providers and sender registration are on the production-readiness list. **Build note:** M1's sign-in codes use M8's SendVerificationCode, so build M8's core (RequestNotice and the sink) right after M1. **Result:** no Critical or High finding open; **M8 Gate B can pass for the local scope**; not recorded as passed.
