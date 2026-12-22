# M4 Matching and Allocation: Review

Status: Gate A approved; Gate B approved for the local-development scope (DEC-048) · Last updated: 2026-12-21 · Owner of facts: findings and approvals

Reviews done by Claude on 2026-12-21 against `standards/checklists/` (requirements, architecture, database, api, security-privacy, ui-ux, testing). Nothing is approved. Resolutions are `Proposed`; only the user decides. Recommended defaults for M4-F-001 and M4-F-002 are in `research.md`, marked as recommendations.

## Findings
| ID | Area | Finding | Severity | Resolution (proposed) | Status | Approved by |
|---|---|---|---|---|---|---|
| M4-F-001 | requirements | The replacement rule is undefined: how a replacement cook is chosen among several, whether she must accept an extra meal or her spare declared capacity is enough, how late before lunch a replacement can still be attempted, how many times a meal may move, and the process when none is found. D-013 says never push a cook beyond what she declared, and the pilot lost two cooks that way. Approved REQ-007, BR-004 and AC-005 say a replacement is found but not how. | High | Ask the client (OQ-065). Until answered M4 specifies only the filters and the capacity guard. | Resolved as a working assumption (DEC-025, 2026-12-21): order by area match, free capacity and fewest replacements; opt-in to replacement meals; keeps trying until a latest time kept in M1; nobody found runs the approved credit path with an alert. Time values and client acceptance open (OQ-065) | User (chat, 2026-12-21) |
| M4-F-002 | requirements | "Near" and "can deliver" are undefined: no area or distance rule, no delivery windows, no handling of home versus office addresses, and no order for the suggested cooks. Approved REQ-018 and AC-011 say a suggested cook can deliver to the customer's location, which cannot be tested without the rule. | High | Ask the client (OQ-066). The delivery filter stays a placeholder in `design.md`. | Resolved as a working assumption (DEC-025, 2026-12-21): service areas assigned by operations; lunch deadline only for delivery time; redirects outside the areas not refused but alerted; most free capacity first until OQ-013. Real areas, redirects allowed or not, final order open (OQ-066) | User (chat, 2026-12-21) |
| M4-F-003 | requirements | How capacity is counted when a customer subscribes is undefined (every subscriber as full attendance, or allowing for expected skips), how long room is held while the customer pays, what happens when a cook lowers capacity below the meals allocated, and whether a re-made meal after a wrong-meal report (AC-020) counts. The launch ratio of about 130 meals per cook per day (OQ-030) makes this practical. | Medium | Ask (OQ-067, OQ-059, OQ-012, OQ-030). | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M4-F-004 | requirements | Price, menu and diet differences when a meal is replaced are not decided: what the customer is told, may she decline, and what price applies. Linked to the revenue model, which is undecided (OQ-034, OQ-010). | Medium | Ask (OQ-068). | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M4-F-005 | requirements | What a cook is told and when is undefined: when the day's list is final, how she is told of a meal added late, and whether she must accept. Cooks are likely low-tech (my inference from D-003). | Medium | Ask (OQ-069, OQ-064). | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M4-F-006 | requirements | Operations allocating a meal by hand, which the pilot did by phone (D-016), is held. Allowed limits are not stated. | Medium | Ask (OQ-070). Held (M4-FR-17). | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M4-F-007 | requirements | Ratings influencing allocation (REQ-014, BR-009) are Proposed and held. Without an order rule, suggestions have no rank and a new cook could be shown first or last with no rule behind it. | Medium | Keep Held (M4-FR-16); order rule with OQ-066, OQ-013. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M4-F-008 | security | M1's role table covers people. M4 is called by modules and itself reads the customer's location and dietary data. A rule for access between modules and the exact fields M4 may read is not yet in M1. | Medium | Add module-to-module access and M4's read list to the M1 spec when M4 is approved. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M4-F-009 | security | Diet and allergen matching is a safety function but rests on cook declarations and menu allergen data that nobody verifies yet (OQ-062, OQ-058, OQ-039). M4 refuses to use an ineligible cook, but a wrong declaration is still a wrong meal. | Medium | Ask OQ-062; liability wording stays with the client's legal adviser (DEC-021). | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M4-F-010 | requirements | The values M4 needs are not yet confirmed parameters (latest time to attempt a replacement, room hold time, delivery limit; lunch deadline OQ-003; cutoff OQ-004). | Medium | Confirm with OQ-047; M4 supplies no defaults. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M4-F-011 | architecture | Technology and repositories are undecided. Contracts with M5, M6, M7 and M8 are not final because those modules are not specified. | Low | Finalise as those modules are specified (T-M4-000). | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M4-F-012 | requirements | Shared subscriptions and more than one meal per subscriber (REQ-005, OQ-054, OQ-049) change how meals count toward capacity. Held. | Low | Revisit when REQ-005 is decided (M4-FR-18). | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M4-F-013 | tests | TC-M4-21 to 24 are held and TC-M4-25 needs client figures. Every Approved criterion in M4 scope (AC-001, 004, 005, 009, 011, 014) has a test. | Low | Release as questions are answered. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M4-F-014 | architecture | Events from M2 and M3 can arrive twice, late or out of order, for example a skip arriving while a replacement runs. The design reads the current state before every write and de-duplicates by change id, but ordering rules between M2, M3 and M4 are not specified. | Low | Settle with the M2 and M3 contracts at Gate B (T-M4-012). | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |

No Critical finding. The two High findings (M4-F-001, M4-F-002) were resolved as working assumptions by the user on 2026-12-21 (DEC-025), together with two new M3 items (M3-FR-18, M3-FR-19); the client still has to confirm the open details. The Medium and Low findings remain Open. After DEC-025 the module gained M4-FR-19, M4-BR-05, AC-M4-16 and 17, TC-M4-22 (now defined) and TC-M4-26, and T-M4-018; these additions have not had a separate review pass and are Proposed.

**Change after Gate A (DEC-029, 2026-12-21):** M6 specification added M4-FR-20 (replacement allocation on request from M6 for a wrong meal), AC-M4-18, TC-M4-27, T-M4-019 and the operation RequestReplacementAllocation. It reuses the replacement rule of DEC-025. Gate A stands; the addition is Proposed (working assumption) and has not had a separate review pass.

## Checklist results (summary)
- **Requirements:** sources and statuses present; values left unset; held items marked; scope, out of scope and dependencies stated; acceptance exists for every non-held requirement. Gaps: findings 001 to 010.
- **Architecture and database:** one owner per fact (capacity in M3, the count in M4); atomic check and allocation; append-only decision record; time and idempotency rules stated; contracts with M5 to M8 pending.
- **API:** consumers named; read-only views; idempotent holds and events; errors stated; schemas and versioning wait for the architecture stage.
- **Security and privacy:** need-to-know for cooks; gap in findings 008 and 009.
- **UX:** the cook's list and notices (finding 005); no screens specified here.
- **Testing:** every Approved criterion traced (`TRACEABILITY.md`); capacity, concurrency, permission, failure and held tests present.

## Approval gates
| Gate | Condition | Status | Approved by | Date |
|---|---|---|---|---|
| A: ready for design | requirements complete; open questions answered or parked | Pending. Drafted in one pass. The open questions that affect M4 are parked as OQ-065 to OQ-070 and OQ-012, OQ-013, OQ-024, OQ-030, OQ-034, OQ-039. The two High findings are resolved as working assumptions (DEC-025). **Approved (DEC-026).** | User (chat) | 2026-12-21 |
| B: ready to implement | spec, design, tests, tasks reviewed; no Critical/High open | **Approved for the local-development scope only (2026-12-22, DEC-048).** Covers building and testing M4 on the user's machine with fake data (DEC-046, DEC-047, `architecture/local-development.md`). Not covered: the backend repository (own approval when implementation starts), production, any hosting or provider, real data or money. Earlier hold: DEC-038. | User (chat) | 2026-12-22 |
| C: done | acceptance criteria pass; docs updated | Pending (no implementation) | | |

Rule: no gate passes while a Critical finding is Open. Approval is recorded only after the user confirms in chat.

## Change note, DEC-035 (2026-12-21)

DEC-035, DEC-036 and DEC-037 add working assumptions to this module (sections headed "DEC-035 working assumptions" in requirements, spec, tests and tasks). They were added after this module's Gate A. **No gate was re-run and no gate status changed here.** Gate A and Gate B stay as recorded in the gate table above; a focused re-review of the added items is still due before Gate B. The cross-module check is in `requirements/dec-035-consistency-check.md`. All new tasks are Blocked.

## Review of the DEC-035 additions (2026-12-21)

Checked against the requirements, architecture, security and privacy, UX and test checklists, and against the approved rules (BR-001 to BR-017, REQ approvals, DEC-019 to DEC-034). **Result: not passed.** The findings below are Open. No gate status changed. Gate B stays held. A High finding blocks Gate B, not Gate A.

| ID | Area | Finding | Severity | Resolution (proposed) | Status | Approved by |
|---|---|---|---|---|---|---|
| M4-F-015 | design | The added requirements, acceptance criteria, tests and tasks have no matching entries in design.md (no logical operations, data or events for the DEC-035 items). | High | Extend design.md for every new requirement of this module, then re-run this review. | Closed by the re-review of 2026-12-21 (design covers the requirement) | none |
| M4-F-016 | dependencies | M4-FR-22 needs the payment result from M7 to release a held room; M7 has no such contract yet (X-5). | Medium | Add the event to the M7 design and to DEPENDENCIES.md. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M4-F-017 | requirements | M4-FR-24 equates "the list is final" with the customer cutoff. Replacements and approved exceptions can still add or change meals after it. The rule says so, but AC-M4-22 does not test a replacement after the cutoff. | Low | Add that case to AC-M4-22 and TC-M4-31. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |

## Re-review of the DEC-035 designs (2026-12-21)

Checked every row of "DEC-035 design additions" against its requirement, acceptance criteria, tests and tasks, the approved rules, and the architecture, security and privacy, API and test checklists. Coverage: every new requirement has a design row. **The eight High design findings are closed because the design now covers their requirements. The re-review is not a gate: no gate changed and Gate B stays held.**

| ID | Area | Finding | Severity | Resolution (proposed) | Status | Approved by |
|---|---|---|---|---|---|---|
| M4-F-018 | tests | The design releases a held room on PaymentFailed and counts it against capacity while held, but AC-M4-20 and TC-M4-29 test only release at expiry. | Low | Add both cases to AC-M4-20 and TC-M4-29. | Closed by the fix of 2026-12-21 | none |

## Gate B readiness after DEC-038 (2026-12-21)

Met: the working assumptions are accepted and every Medium and Low finding is accepted for Gate B (open points kept in each finding). Not met: (1) technology, repositories and providers are not decided (T-x-000 task of this module); (2) contracts with the neighbouring modules exist only at the logical level and are not final; (3) the Gate B review of this module has not been run. **Gate A and Gate B statuses are unchanged; Gate B stays held.**

## Gate B review for the local-development scope, consolidated pass M2 to M8 (2026-12-22)
Basis: DEC-047 and `architecture/local-development.md`. Checked: coverage complete; no open finding beyond those accepted in DEC-038; M4's contract with M2 (SuggestCooks, ReserveCookRoom, ReleaseCookRoom) is now matched on the M2 side (X-11, M2-FR-28); the rule chain needs no map service (DEC-025). **Local scope:** the capacity guard is the single guarded update proven by spike S-5 (guarded update plus a check constraint). **Result:** no Critical or High finding open; **M4 Gate B can pass for the local scope**; not recorded as passed. Build against mocks of M2 and M3 first.
