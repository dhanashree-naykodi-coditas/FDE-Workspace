# M3 Cooks and Menus: Review

Status: Gate A approved; Gate B approved for the local-development scope (DEC-048) · Last updated: 2026-12-21 · Owner of facts: findings and approvals

Reviews done by Claude on 2026-12-21 against `standards/checklists/` (requirements, architecture, database, api, security-privacy, ui-ux, testing). Nothing is approved. Resolutions are `Proposed`; only the user decides. Recommended defaults for M3-F-001, M3-F-002 and the approval of M3-FR-06 (M3-F-003) are in `research.md`, marked as recommendations.

## Findings
| ID | Area | Finding | Severity | Resolution (proposed) | Status | Approved by |
|---|---|---|---|---|---|---|
| M3-F-001 | requirements | Cook onboarding and vetting are undefined and have no owner: how cooks are found, what is collected, who approves, any kitchen or food-safety check, and when a cook may be suspended, reinstated or removed. M1-F-016 expected M3 to own the cook side. Cooks cook for strangers, so this matters for safety. | High | Ask the client (OQ-057). M3 holds the profile and status model; the workflow stays Held (M3-FR-14). | Resolved as a working assumption (DEC-023, 2026-12-21): M3 owns onboarding and status; operations checks and activates; reinstate and remove by lead or administrator; vetting criteria, registration and final payout open (OQ-057) | User (chat, 2026-12-21) |
| M3-F-002 | requirements | A menu's content is undefined (dishes, allergens, diet tags, how many dishes a day), as are the publication deadline and whether a published menu can change. DEC-021 relies on diet information and on customers expecting a published menu, so an unannounced change could cause a wrong meal for a customer with an allergy. | High | Ask (OQ-058). Until answered M3 specifies saving and showing a menu only. | Resolved as a working assumption (DEC-023, 2026-12-21): one entry per day with allergens and diet tags, two deadlines in M1, changes after the deadline only by operations, urgent notice and exception route for allergen changes; allergen list and deadline values open (OQ-058) | User (chat, 2026-12-21) |
| M3-F-003 | requirements | Diet declaration (M3-FR-06, M3-BR-05) comes from DEC-021 and is a new requirement that needs your approval. Its format, checking and renewal are open (OQ-062). | Medium | Approve or change M3-FR-06; ask OQ-062. | Resolved: M3-FR-06 and M3-BR-05 approved (DEC-023, 2026-12-21); the format is a working assumption; the list and renewal interval open (OQ-062) | User (chat, 2026-12-21) |
| M3-F-004 | requirements | Capacity details are open: weekday differences, change deadline, lowering below meals already allocated (OQ-059, OQ-012). The launch ratio of about 130 meals per cook per day (OQ-030, High, project level) may make the declared figures unrealistic. | Medium | Ask; no limit is set in M3. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M3-F-005 | requirements | Availability: how early a cook must say she cannot cook, how she does it without the app, and consequences for repeats are open (OQ-060, OQ-064). Cooks "cannot cook" often (D-016). | Medium | Ask. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M3-F-006 | requirements | Price timing and relation to the customer price are open (OQ-061, OQ-034). Dabba does not control prices (D-017), so M3 sets no limits. | Medium | Ask. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M3-F-007 | requirements | Ratings (REQ-014, BR-009) are Proposed and held; who rates what is open (OQ-013). | Medium | Keep Held (M3-FR-13). | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M3-F-008 | security | A cook's phone, address and bank details are personal. Which fields customers see (OQ-063), retention and the applicable law are open (OQ-032, M1-F-007). | Medium | Ask; bank details stay in M7. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M3-F-009 | requirements | The deadlines M3 would read (menu, capacity, notice) are not yet confirmed parameters (OQ-047); all are unset. | Medium | Confirm with OQ-047; M3 supplies no defaults. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M3-F-010 | UX | Cooks are described as "aunties, retired people" (D-003). That suggests a simple cook app, but smartphone ownership, language and help are not known. This is my inference, not a stated fact. Languages and platforms: OQ-022. | Low | Ask OQ-064; keep screens minimal. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M3-F-011 | architecture | Technology and repositories are undecided; contracts with M4, M5, M7 and M8 are not final because those modules are not specified. | Low | Finalise as those modules are specified (T-M3-000). | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M3-F-012 | requirements | The cook's "ready" mark (BR-017) is recorded in the cook app but owned by M5; cooks have not been asked about it (OQ-025). The cook app must offer it. | Low | Carry into the M5 spec and the cook app screens. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M3-F-013 | tests | TC-M3-10, 16 and 17 are held; TC-M3-18 and 19 need client input. All Approved criteria (AC-001, 005, 015, 016) have a test. | Low | Release as questions are answered. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |

No Critical finding. The two High findings (M3-F-001, M3-F-002) were resolved as working assumptions by the user on 2026-12-21 (DEC-023), and M3-FR-06 was approved; the client still has to confirm the open details. The Medium and Low findings remain Open. After DEC-023 the module gained M3-FR-15 to 17, M3-BR-06, AC-M3-12 to 16 and TC-M3-20 to 24; these additions have not been through a separate review pass and are Proposed.

**Change after Gate A (2026-12-21):** DEC-025 added M3-FR-18 (a cook's opt-in to replacement meals) and M3-FR-19 (delivery areas on her profile), AC-M3-17 and 18, TC-M3-25 and 26, and T-M3-017, all needed by M4. They are Approved requirements; the module documents follow change control. Gate A (DEC-024) stands. These additions have not had a separate review pass.

## Checklist results (summary)
- **Requirements:** sources and statuses present; values left unset; held items marked; scope, out of scope, dependencies stated; acceptance exists for every non-held requirement. Gaps: findings 001 to 009.
- **Architecture and database:** one owner per fact (capacity here, allocation in M4); dated values with history; append-only records; time and money rules stated; contracts with other modules pending.
- **API:** consumers named; read-only view; idempotency for changes and events; errors stated; schemas and versioning wait for the architecture stage.
- **Security and privacy:** own-data rule, public view without phone or exact address, safety incident link; gaps are findings 001 and 008.
- **UX:** finding 010.
- **Testing:** every Approved criterion traced (`TRACEABILITY.md`); permission, boundary, failure and held tests present.

## Approval gates
| Gate | Condition | Status | Approved by | Date |
|---|---|---|---|---|
| A: ready for design | requirements complete; open questions answered or parked | Approved (DEC-024). Drafted in one pass. The open questions that affect M3 are parked as OQ-057 to OQ-064 and OQ-012, OQ-013, OQ-030, OQ-034, OQ-039. The two High findings are resolved as working assumptions (DEC-023). | User (chat) | 2026-12-21 |
| B: ready to implement | spec, design, tests, tasks reviewed; no Critical/High open | **Approved for the local-development scope only (2026-12-22, DEC-048).** Covers building and testing M3 on the user's machine with fake data (DEC-046, DEC-047, `architecture/local-development.md`). Not covered: the backend repository (own approval when implementation starts), production, any hosting or provider, real data or money. Earlier hold: DEC-038. | User (chat) | 2026-12-22 |
| C: done | acceptance criteria pass; docs updated | Pending (no implementation) | | |

Rule: no gate passes while a Critical finding is Open. Approval is recorded only after the user confirms in chat.

## Change note, DEC-035 (2026-12-21)

DEC-035, DEC-036 and DEC-037 add working assumptions to this module (sections headed "DEC-035 working assumptions" in requirements, spec, tests and tasks). They were added after this module's Gate A. **No gate was re-run and no gate status changed here.** Gate A and Gate B stay as recorded in the gate table above; a focused re-review of the added items is still due before Gate B. The cross-module check is in `requirements/dec-035-consistency-check.md`. All new tasks are Blocked.

## Review of the DEC-035 additions (2026-12-21)

Checked against the requirements, architecture, security and privacy, UX and test checklists, and against the approved rules (BR-001 to BR-017, REQ approvals, DEC-019 to DEC-034). **Result: not passed.** The findings below are Open. No gate status changed. Gate B stays held. A High finding blocks Gate B, not Gate A.

| ID | Area | Finding | Severity | Resolution (proposed) | Status | Approved by |
|---|---|---|---|---|---|---|
| M3-F-014 | design | The added requirements, acceptance criteria, tests and tasks have no matching entries in design.md (no logical operations, data or events for the DEC-035 items). | High | Extend design.md for every new requirement of this module, then re-run this review. | Closed by the re-review of 2026-12-21 (design covers the requirement) | none |
| M3-F-015 | requirements | M3-FR-22 makes a price start no earlier than the next plan period. BR-006 (approved) says cooks set their own prices, so this limits the cook's timing and is a new rule. Customers also start their periods on different dates, so "next plan period" is ambiguous (X-1). | Medium | Owner confirms the new rule and the meaning of "next period"; keep DEC-031 (price in force that day). | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M3-F-016 | UX | M3-FR-25 gives no "mark all". A cook with many meals must mark each one. Cooks have not been asked (OQ-025). | Medium | Ask a few cooks; if the load is too high, allow a group mark that keeps each meal's own time and records the method (already described in M3-FR-25). | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |

## Re-review of the DEC-035 designs (2026-12-21)

Checked every row of "DEC-035 design additions" against its requirement, acceptance criteria, tests and tasks, the approved rules, and the architecture, security and privacy, API and test checklists. Coverage: every new requirement has a design row. **The eight High design findings are closed because the design now covers their requirements. The re-review is not a gate: no gate changed and Gate B stays held.**

| ID | Area | Finding | Severity | Resolution (proposed) | Status | Approved by |
|---|---|---|---|---|---|---|
| M3-F-017 | none | No new finding. The open points of M3-FR-22, M3-FR-23 and M3-FR-25 are already M3-F-015, OQ-013 and M3-F-016. | Low | None. | Closed | none |

## Gate B readiness after DEC-038 (2026-12-21)

Met: the working assumptions are accepted and every Medium and Low finding is accepted for Gate B (open points kept in each finding). Not met: (1) technology, repositories and providers are not decided (T-x-000 task of this module); (2) contracts with the neighbouring modules exist only at the logical level and are not final; (3) the Gate B review of this module has not been run. **Gate A and Gate B statuses are unchanged; Gate B stays held.**

## Gate B review for the local-development scope, consolidated pass M2 to M8 (2026-12-22)
Basis: DEC-047 and `architecture/local-development.md`. Checked: every active requirement has an acceptance criterion and a task (ranges in task rows counted); no open finding beyond those accepted in DEC-038; contracts with M1, M2, M4, M7 and M8 match the other modules' designs. **Found and fixed:** X-16 (Low): M3's design said MenuPublished goes to M2, but M2 reads the current menu on demand through GetCookPublicView; the design and `DEPENDENCIES.md` now say MenuPublished goes to M8 only. **Local scope:** cook actions are tested through backend tests and a plain web screen; the cook phone app comes later. **Result:** no Critical or High finding open; **M3 Gate B can pass for the local scope**; not recorded as passed.
