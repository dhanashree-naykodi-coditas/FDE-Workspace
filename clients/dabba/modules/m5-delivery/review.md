# M5 Delivery: Review

Status: Gate A approved; Gate B approved for the local-development scope (DEC-048) · Last updated: 2026-12-21 · Owner of facts: findings and approvals

Reviews done by Claude on 2026-12-21 against `standards/checklists/` (requirements, architecture, database, api, security-privacy, ui-ux, testing). Nothing is approved. Resolutions are `Proposed`; only the user decides. Recommended defaults for M5-F-001 and M5-F-002 are in `research.md`, marked as recommendations.

## Findings
| ID | Area | Finding | Severity | Resolution (proposed) | Status | Approved by |
|---|---|---|---|---|---|---|
| M5-F-001 | requirements | How riders are assigned is undefined: who assigns (operations by hand, by area, or riders choose), how the day's runs are grouped when a rider covers several kitchens (D-020), how many riders there are, who covers an absent rider, and pickup windows (OQ-024 left them open). Approved AC-028 assumes a rider is assigned to each meal. | High | Ask the client (OQ-071). Until answered M5 specifies only the task and its actions. | Resolved as a working assumption (DEC-027, 2026-12-21): operations assigns with grouped suggestions; no fixed rider capacity; alert for tasks unassigned at a set time; absent rider's tasks return to unassigned; pickup windows kept in M3's pickup details; rider onboarding follows the cook model. Number of riders, standby cover, real windows and the time values open (OQ-071) | User (chat, 2026-12-21) |
| M5-F-002 | requirements | Offline behaviour and time evidence are undefined: which rider actions must work offline, whether all riders have smartphones, and how a wrong phone clock is handled. REQ-010 and EC-004 are Proposed and not testable. The decision on cause (BR-016) depends on the recorded times, and an offline phone's time can differ from the platform's. | High | Ask the client (OQ-072, OQ-016). Both times are kept (M5-DEC-002) so the choice can be made later. | Resolved as a working assumption (DEC-027, 2026-12-21): every rider action works offline; one clear status per action; the phone's time adjusted by the last known clock difference counts, with large gaps flagged. REQ-010 approved. Which phones riders have and the time values open (OQ-072) | User (chat, 2026-12-21) |
| M5-F-003 | requirements | Steel-box tracking details are open: whether single boxes are identified, when a box is collected, who collects it, and the deposit, penalty and loss rules (OQ-015). The pilot is losing many boxes (D-020). | Medium | Ask (OQ-073, OQ-015). Events are specified; money rules are not. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M5-F-004 | requirements | Proof of delivery is undefined (photo, one-time code, none). Without it a "delivered" mark is the rider's word against the customer's. The remedy does not depend on it (BR-014) but the cause decision does (BR-016). | Medium | Ask (OQ-074). Held (M5-FR-17). | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M5-F-005 | requirements | Failed delivery is undefined: the reasons, what happens to the meal, redelivery, and whether the customer is charged. Approved BR-008 says a customer-caused issue (for example a wrong address) gives no compensation, and BR-001 says the customer pays only for meals received, so charging for an undelivered meal is not covered. | Medium | Ask (OQ-075); the charge answer belongs to M7 and M6. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M5-F-006 | requirements | Early-warning times and the alert channel are open (OQ-076, OQ-018). "Late" is defined only as after the lunch deadline in AC-030; the grace period is open (OQ-036, OQ-040). | Medium | Ask. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M5-F-007 | requirements | The cook's "ready" mark: cooks have not been asked (OQ-025), marking each meal may be heavy for a cook with many (about 130 each if spread evenly, OQ-030), and whether a bulk mark is acceptable is open. | Medium | Ask a few cooks (OQ-077, OQ-025). | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M5-F-008 | security | A rider sees customer name, address and a way to reach her; phone numbers should be masked where possible. Whether live location is collected is undecided and not assumed. Rider access should end with the day. Retention of delivery records is open (OQ-046). | Medium | Mask contact where possible; no live location unless approved (OQ-078); retention with OQ-046. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M5-F-009 | requirements | Rider engagement, pay and vetting are open (OQ-038, OQ-044). M1-F-016 expects the rider side of onboarding to be owned in M5; M5-FR-14 proposes the profile and status but not the criteria. | Medium | Ask; confirm M5 owns rider onboarding. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M5-F-010 | requirements | The values M5 needs are not yet confirmed parameters (lunch deadline OQ-003, grace for late OQ-036, early-warning times, allowed phone-time difference, reasons list). | Medium | Confirm with OQ-047; M5 supplies no defaults. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M5-F-011 | requirements | Customer-visible delivery status, notification at delivery, and rider live location (M5-FR-18) are not requested and are held. | Low | Ask when the customer app is scoped (OQ-078). | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M5-F-012 | architecture | Technology and repositories are undecided. Contracts with M6, M7 and M8 are not final because those modules are not specified. | Low | Finalise as those modules are specified (T-M5-000). | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M5-F-013 | tests | TC-M5-11, 23, 24, 25 are held and TC-M5-26 needs client figures. Every Approved criterion in M5 scope (AC-006, 013, 014, 025, 027, 028, 029, 030) has a test. REQ-010 is Proposed, so offline tests wait for its approval. | Low | Release as questions are answered. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M5-F-014 | architecture | Rider actions can arrive late, twice or out of order (delivered before picked up), and M4 and M2 events can arrive during a run. The design applies an action once by its key and flags gaps; ordering between M2, M4 and M5 is not specified. | Low | Settle with the M2 and M4 contracts at Gate B (T-M5-008). | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M5-F-015 | UX | The rider app must work in a hurry and in a basement; languages, platforms and phone types are not known (OQ-022). My inference that riders are not specialist users is not a stated fact. | Low | Ask (OQ-022, OQ-072); keep actions few. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |

No Critical finding. The two High findings (M5-F-001, M5-F-002) were resolved as working assumptions by the user on 2026-12-21 (DEC-027), and REQ-010 was approved; the client still has to confirm the open details. The Medium and Low findings remain Open (M5-F-013 now reads: REQ-010 is approved, so the offline tests are no longer waiting for it). After DEC-027 the module gained AC-M5-17 and changes to M5-FR-03, M5-FR-09, M5-FR-14, M5-BR-02 and TC-M5-03, 09, 11 and 17; these have not had a separate review pass and are Proposed.

**Change after Gate A (DEC-029, 2026-12-21):** M6 specification added M5-FR-19 (urgent replacement delivery task when M4 allocates a replacement for a wrong meal), AC-M5-18, TC-M5-27, T-M5-018 and the event ReplacementAllocated. Gate A stands; the addition is Proposed (working assumption) and has not had a separate review pass.

## Checklist results (summary)
- **Requirements:** sources and statuses present; values left unset; held items marked; scope, out of scope and dependencies stated; acceptance exists for every non-held requirement. Gaps: findings 001 to 010.
- **Architecture and database:** one owner per fact (task here, who cooks in M4, where in M2); append-only records; both times kept; idempotent actions; contracts with M6 to M8 pending.
- **API:** consumers named; read-only record; idempotent actions and events; errors stated; schemas and versioning wait for the architecture stage.
- **Security and privacy:** rider need-to-know and contact masking (finding 008); no live location assumed.
- **UX:** clear status for the rider when offline (M5-FR-09); finding 015.
- **Testing:** every Approved criterion traced (`TRACEABILITY.md`); boundary, permission, offline, idempotency, failure and held tests present.

## Approval gates
| Gate | Condition | Status | Approved by | Date |
|---|---|---|---|---|
| A: ready for design | requirements complete; open questions answered or parked | Pending. Drafted in one pass. The open questions that affect M5 are parked as OQ-071 to OQ-078 and OQ-015, OQ-016, OQ-036, OQ-038. The two High findings are resolved as working assumptions (DEC-027). **Approved (DEC-028).** | User (chat) | 2026-12-21 |
| B: ready to implement | spec, design, tests, tasks reviewed; no Critical/High open | **Approved for the local-development scope only (2026-12-22, DEC-048).** Covers building and testing M5 on the user's machine with fake data (DEC-046, DEC-047, `architecture/local-development.md`). Not covered: the backend repository (own approval when implementation starts), production, any hosting or provider, real data or money. Earlier hold: DEC-038. | User (chat) | 2026-12-22 |
| C: done | acceptance criteria pass; docs updated | Pending (no implementation) | | |

Rule: no gate passes while a Critical finding is Open. Approval is recorded only after the user confirms in chat.

## Change note, DEC-035 (2026-12-21)

DEC-035, DEC-036 and DEC-037 add working assumptions to this module (sections headed "DEC-035 working assumptions" in requirements, spec, tests and tasks). They were added after this module's Gate A. **No gate was re-run and no gate status changed here.** Gate A and Gate B stay as recorded in the gate table above; a focused re-review of the added items is still due before Gate B. The cross-module check is in `requirements/dec-035-consistency-check.md`. All new tasks are Blocked.

## Review of the DEC-035 additions (2026-12-21)

Checked against the requirements, architecture, security and privacy, UX and test checklists, and against the approved rules (BR-001 to BR-017, REQ approvals, DEC-019 to DEC-034). **Result: not passed.** The findings below are Open. No gate status changed. Gate B stays held. A High finding blocks Gate B, not Gate A.

| ID | Area | Finding | Severity | Resolution (proposed) | Status | Approved by |
|---|---|---|---|---|---|---|
| M5-F-016 | design | The added requirements, acceptance criteria, tests and tasks have no matching entries in design.md (no logical operations, data or events for the DEC-035 items). | High | Extend design.md for every new requirement of this module, then re-run this review. | Closed by the re-review of 2026-12-21 (design covers the requirement) | none |
| M5-F-017 | requirements | A same-day redelivery attempt (M5-FR-20) may fall after the lunch deadline; the latest attempt time is not set (X-2). | Medium | Add a configurable latest time or drop the retry. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M5-F-018 | privacy | The photo at a reception handover (M5-FR-21) may show a person or an office, and no retention or access rule exists for it. | Medium | Keep the photo only for the contest period, readable by operations only (M1 role table); add the retention to M1 parameters. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M5-F-019 | requirements | A failed delivery caused by the customer has no charging rule, and charging would conflict with BR-001 (OQ-075, X-7). M5 only records. | Medium | Owner decision. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |

## Re-review of the DEC-035 designs (2026-12-21)

Checked every row of "DEC-035 design additions" against its requirement, acceptance criteria, tests and tasks, the approved rules, and the architecture, security and privacy, API and test checklists. Coverage: every new requirement has a design row. **The eight High design findings are closed because the design now covers their requirements. The re-review is not a gate: no gate changed and Gate B stays held.**

| ID | Area | Finding | Severity | Resolution (proposed) | Status | Approved by |
|---|---|---|---|---|---|---|
| M5-F-020 | none | No new finding. The open points are already M5-F-017, M5-F-018 and M5-F-019. | Low | None. | Closed | none |

## Gate B readiness after DEC-038 (2026-12-21)

Met: the working assumptions are accepted and every Medium and Low finding is accepted for Gate B (open points kept in each finding). Not met: (1) technology, repositories and providers are not decided (T-x-000 task of this module); (2) contracts with the neighbouring modules exist only at the logical level and are not final; (3) the Gate B review of this module has not been run. **Gate A and Gate B statuses are unchanged; Gate B stays held.**

## Gate B review for the local-development scope, consolidated pass M2 to M8 (2026-12-22)
Basis: DEC-047 and `architecture/local-development.md`. Checked: coverage complete; no open finding beyond those accepted in DEC-038; contracts with M4, M6, M7 and M8 match. **Local scope:** the rider's offline statuses ("saved on phone", "received") and the ordered, de-duplicated apply are tested at the backend and logic level (spike S-1 logic passed, 2,000 trials); the device-level checks (background sending, battery, a real basement test) move to the phone-app stage with spike S-2, as DEC-042 already notes (AR-F-010). This narrows what a pass means for M5; it is a scope note, not a new finding. **Result:** no Critical or High finding open; **M5 Gate B can pass for the local scope**; not recorded as passed.
