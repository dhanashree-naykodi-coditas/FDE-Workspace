# M2 Customer Subscriptions: Review

Status: Gate A approved; Gate B approved for the local-development scope (DEC-048) · Last updated: 2026-12-21 · Owner of facts: findings and approvals

Reviews done by Claude on 2026-12-21 against `standards/checklists/` (requirements, architecture, database, api, security-privacy, ui-ux, testing). Nothing is approved. Resolutions are `Proposed`; only the user decides. Recommended defaults for the four High findings (M2-F-001 to 004) are in `research.md`, marked as recommendations.

## Findings
| ID | Area | Finding | Severity | Resolution (proposed) | Status | Approved by |
|---|---|---|---|---|---|---|
| M2-F-001 | requirements | The cutoff form is undefined: time of day the day before, hours before lunch, hours before the cook shops, or other. The number is configurable, but the form decides what "the cutoff for a day" means, so AC-002, AC-009, AC-010 and AC-017 cannot be tested without it. Per-cook differences (OQ-004) are also open. | High | Ask the client (OQ-048). Design isolates the computation in one place (design.md). | Resolved as a working assumption (DEC-021, 2026-12-21): a clock time on an earlier day; time, offset and calendar-or-working-day open (OQ-048) | User (chat, 2026-12-21) |
| M2-F-002 | requirements | The subscription structure is undefined: meals per day, which meals (lunch only?), meal days per week, plan length (calendar month or fixed days), renewal, ending, and handling of unused balance on ending. REQ-002 says only "monthly plan, pay in advance". | High | Ask the client (OQ-049; with OQ-041, OQ-030). | Resolved as a working assumption (DEC-021, 2026-12-21): one lunch per working day, one-month plan, renewal by paying the next advance; month type, leftover balance, mid-period leaving open (OQ-049) | User (chat, 2026-12-21) |
| M2-F-003 | requirements | How the customer picks a cook and dishes is undefined: one named cook (REQ-002) or system-assigned; can the customer change cook; choose dishes from the weekly menu or take what the cook prepares; what if the cook leaves permanently. | High | Ask the client (OQ-050); relates to M3 and M4. | Resolved as a working assumption (DEC-021, 2026-12-21): one named cook from suggestions, the cook's weekly menu, change at period start; mid-period change open (OQ-050) | User (chat, 2026-12-21) |
| M2-F-004 | requirements | Responsibility for a wrong meal when allergy or Jain data was stored is undecided (OQ-039, High). M2 stores and passes on dietary data but cannot define what the platform promises about it. | High | Carry OQ-039 to the client call; M2 specifies storage and visibility only. | Resolved as a working assumption (DEC-021, 2026-12-21): urgent safety incident, cooks declare diets and M4 filters (M3 and M4 requirements), repeat incidents reviewed; liability and wording for the client's legal adviser (OQ-039) | User (chat, 2026-12-21) |
| M2-F-005 | requirements | Every parameter M2 needs is unset. M2 must not assume defaults (M2-BR-05); launch needs all of them set. Behaviour while unset (M2-EC-08) is my proposal. | Medium | User confirms M2-EC-08 and M2-DEC-004; add "all M2 values set" to the launch checklist (devops stage). | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M2-F-006 | requirements | Pause details are open: longest pause (OQ-035), early end, extension, automatic resume, effect on the plan end date or price (OQ-051). | Medium | Ask (OQ-035, OQ-051). AC-M2-05 is held. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M2-F-007 | requirements | REQ-005 (shared subscription) is Approved but has no rules and no acceptance criterion: payer, members, accounts, who may skip, different diets (OQ-054). | Medium | Ask; M2-FR-13 stays Held. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M2-F-008 | requirements | Free trial and referral are Proposed or held (REQ-011, REQ-012, BR-007, AC-003). Trial length, meals, conversion to paid, and the reward trigger are open (OQ-007, OQ-008, OQ-055). | Medium | Ask; keep M2-FR-14 and 15 Held. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M2-F-009 | requirements | The channel for requests is undefined: app only, or may operations enter a request for a customer (phone, WhatsApp)? Entry time versus the customer's time of intent affects the cutoff and disputes (OQ-056). | Medium | Ask; record "entered by". | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M2-F-010 | requirements | Redirect limits: address outside the cook's delivery area, several days, new addresses, price difference (OQ-052, OQ-023). | Medium | Ask. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M2-F-011 | requirements | Advance collection, plans and prices are undecided (OQ-023, OQ-028, OQ-034). M2 cannot define the plan chosen at subscription beyond a reference to M1. | Medium | Ask; depends on M7. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M2-F-012 | security | Addresses and allergy data are personal; allergy data is health-related. The applicable law and retention are not identified (M1-F-007, OQ-032). | Medium | Raise with the client; no hard deletion until decided. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M2-F-013 | requirements | Launch-scale check: about 130 meals per cook per day if each subscriber takes one meal daily (OQ-030). The plan structure and capacity assumptions depend on it. | Medium | Ask (OQ-030, OQ-049). | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M2-F-014 | requirements | When a dietary change takes effect for meals already allocated or cooked, and its format (list or free text), are undefined (OQ-053, M2-EC-06). | Medium | Ask. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M2-F-015 | UX | No screens yet. Cutoff visible before acting is specified (M2-NFR-06). Platforms and languages are open (OQ-022). | Low | Carry into screen design. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M2-F-016 | architecture | Technology and repositories are undecided; reviewed at the logical level. Contracts with M4, M5, M6, M7 and M8 are not final because those modules are not specified. | Low | Finalise as those modules are specified (T-M2-000). | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M2-F-017 | tests | TC-M2-07 and TC-M2-21 are held; TC-M2-19 needs client figures. All Approved criteria have a test (AC-002, AC-004, AC-009, AC-010, AC-017, AC-018). | Low | Release as questions are answered. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |

No Critical finding. The four High findings (M2-F-001 to 004) were resolved as working assumptions by the user on 2026-12-21 (DEC-021); the client still has to confirm the open details. The Medium and Low findings remain Open. After DEC-021 the module gained M2-FR-16 to 18, M2-BR-06 and 07, AC-M2-14 to 16, TC-M2-22 to 24 and a handover list for M3, M4, M6 and M7; these additions have not been through a separate review pass and are Proposed.

**Possible change after Gate A (DEC-031, 2026-12-21):** the M7 working assumptions say a subscription shows a payment problem when a payment is reversed after the start, and that no new meal days are scheduled past the period until it is resolved. M2 may need a small addition to show this and to refuse new meal days. Not yet specified in M2; Gate A stands. To be decided when M2 is next updated.

## Checklist results (summary)
- **Requirements:** sources and statuses present; values left unset; held items marked Held; scope, out of scope, dependencies stated; acceptance exists for every non-held M2 requirement. Gaps: findings 001 to 014.
- **Architecture and database:** meal-day model gives one source of truth; append-only requests; idempotency and retry stated; time rule stated; alternatives in `decisions.md`; contracts with other modules pending.
- **API:** consumers named; idempotency on request keys; errors stated; only M6 and M7 may call their operations; schemas and versioning wait for the architecture stage.
- **Security and privacy:** own-data access via M1; server-side time; on-behalf requests recorded; gaps are findings 009 and 012.
- **UX:** finding 015.
- **Testing:** every Approved criterion traced (`TRACEABILITY.md`); boundary, duplicate, conflict, failure and permission tests present.

## Approval gates
| Gate | Condition | Status | Approved by | Date |
|---|---|---|---|---|
| A: ready for design | requirements complete; open questions answered or parked | **Approved (2026-12-21, DEC-022).** Drafted in one pass. The open questions that affect M2 are parked as OQ-048 to OQ-056 and OQ-004, OQ-007, OQ-008, OQ-035, OQ-039. The four High findings are resolved as working assumptions (DEC-021). | User (chat, 2026-12-21) | 2026-12-21 |
| B: ready to implement | spec, design, tests, tasks reviewed; no Critical/High open | **Approved for the local-development scope only (2026-12-22, DEC-048).** Covers building and testing M2 on the user's machine with fake data (DEC-046, DEC-047, `architecture/local-development.md`). Not covered: the backend repository (own approval when implementation starts), production, any hosting or provider, real data or money. Earlier hold: DEC-038. | User (chat) | 2026-12-22 |
| C: done | acceptance criteria pass; docs updated | Pending (no implementation) | | |

Rule: no gate passes while a Critical finding is Open. Approval is recorded only after the user confirms in chat.

## Change note, DEC-035 (2026-12-21)

DEC-035, DEC-036 and DEC-037 add working assumptions to this module (sections headed "DEC-035 working assumptions" in requirements, spec, tests and tasks). They were added after this module's Gate A. **No gate was re-run and no gate status changed here.** Gate A and Gate B stay as recorded in the gate table above; a focused re-review of the added items is still due before Gate B. The cross-module check is in `requirements/dec-035-consistency-check.md`. All new tasks are Blocked.

## Review of the DEC-035 additions (2026-12-21)

Checked against the requirements, architecture, security and privacy, UX and test checklists, and against the approved rules (BR-001 to BR-017, REQ approvals, DEC-019 to DEC-034). **Result: not passed.** The findings below are Open. No gate status changed. Gate B stays held. A High finding blocks Gate B, not Gate A.

| ID | Area | Finding | Severity | Resolution (proposed) | Status | Approved by |
|---|---|---|---|---|---|---|
| M2-F-018 | design | The added requirements, acceptance criteria, tests and tasks have no matching entries in design.md (no logical operations, data or events for the DEC-035 items). | High | Extend design.md for every new requirement of this module, then re-run this review. | Closed by the re-review of 2026-12-21 (design covers the requirement) | none |
| M2-F-019 | requirements | M2-FR-24 counts the time of the customer's own message as the cutoff time, but nothing says how that time is proved (X-4). A user could enter a wrong time. | Medium | Require the message or call note to be attached and the entry recorded (M1-FR-014); decide the proof in design. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M2-F-020 | requirements | M2-FR-25 (report screen) and M6-FR-03 (customer report) describe one step (X-3). | Medium | Fix ownership in design: M2 holds the screen, M6 holds the case. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M2-F-021 | requirements | M2-FR-19 cannot be finished until the owner decides whether paused days extend the plan (OQ-035, X-6). | Medium | Owner decision. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |

## Re-review of the DEC-035 designs (2026-12-21)

Checked every row of "DEC-035 design additions" against its requirement, acceptance criteria, tests and tasks, the approved rules, and the architecture, security and privacy, API and test checklists. Coverage: every new requirement has a design row. **The eight High design findings are closed because the design now covers their requirements. The re-review is not a gate: no gate changed and Gate B stays held.**

| ID | Area | Finding | Severity | Resolution (proposed) | Status | Approved by |
|---|---|---|---|---|---|---|
| M2-F-022 | requirements | No rule says the first meal day of a new subscription must be a day whose cutoff has not passed. M4 seals a day list at the cutoff (M4-FR-24), so a subscription starting on a sealed day cannot be placed. | Medium | Add the rule to M2 (first meal day is the first day with an open cutoff) and a test. | Closed by the fix of 2026-12-21 | none |

## Gate B readiness after DEC-038 (2026-12-21)

Met: the working assumptions are accepted and every Medium and Low finding is accepted for Gate B (open points kept in each finding). Not met: (1) technology, repositories and providers are not decided (T-x-000 task of this module); (2) contracts with the neighbouring modules exist only at the logical level and are not final; (3) the Gate B review of this module has not been run. **Gate A and Gate B statuses are unchanged; Gate B stays held.**

## Gate B review for the local-development scope, single consolidated pass (2026-12-22)

Scope: M2 against DEC-019 to DEC-047, BR-001 to BR-017, the approved architecture, `architecture/local-development.md`, and what M2 needs from M1, M3, M4, M7 and M8 and offers to M4, M5, M6, M7. Settled decisions and the accepted Medium and Low findings (DEC-038) were not reopened.

**Checked and consistent:** every active requirement (M2-FR-01 to M2-FR-12, M2-FR-16 to M2-FR-26) has an acceptance criterion, a test and a task; M2 reads the cutoff and plans from M1 and never holds its own copy (M2-FR-09); events follow M1-FR-021 (MealDayChanged de-duplicated by request id and day); operations M2 offers (GetMealList, MealDayChanged, ApplyApprovedException, the customer operations) match what M4, M5, M6 and M7 call; what M2 needs from others (CheckAccess, GetParameter, FindCustomerByIdentifier from M1; SuggestCooks and ReserveCookRoom from M4; AdvanceConfirmed from M7) is in those modules' contracts; the allergy and diet rules (DEC-021) and BR-001 are respected; no numeric value was invented.

**Contradictions and gaps found and fixed (2):**
| ID | Finding | Severity | Fix | Status |
|---|---|---|---|---|
| M2-F-023 | The old Held rows M2-FR-13 (shared subscription) and M2-FR-14 (free trial) and tasks T-M2-013 and T-M2-014 duplicated the DEC-035 requirements M2-FR-22 and M2-FR-23 and tasks T-M2-017 and T-M2-018, so it was unclear which to build. | Low | The Held rows now point to the detailed requirements; the two tasks are marked Superseded. T-M2-015 (referral reward) stays Blocked: the reward is undecided. | Resolved |
| M2-F-024 | M7 reports a payment problem on a subscription (M7-EC-02) but M2 had no requirement, test or task to receive it; `DEPENDENCIES.md` carried it as "not yet specified in M2". | Medium | Added M2-FR-27, AC-M2-25, TC-M2-33, T-M2-020 and a design row; the dependency is now a named event, PaymentProblem. | Resolved |

**Local scope notes (no new findings):** the customer phone app is not needed for M2; the customer views are tested through backend tests and a plain web screen (local-development.md section 2). Photos use the local folder, the cutoff tests use the injectable clock, the trial identity check uses seeded accounts, and the payment side runs against the fake gateway and an M7 mock. T-M2-012 (launch-volume check) runs on the machine. Build order locally: M1 first, then M2 against mocks of M4 and M7 (T-M2-011 and the contract mocks), because M4 and M7 depend on M2 as well.

**Remaining open items, none blocking:** the Held referral reward (T-M2-015), the Proposed rule BR-007 behind the trial (M2-FR-23 is a working assumption), and the production items on the readiness list.

**Result for the local scope:** no Critical or High finding is open. **M2 Gate B can pass for the local-development scope.** It is **not** recorded as passed: it needs your approval in chat. The approval would cover local build and test only, and the build starts after the backend repository and M1 are in place.

**Addendum, consolidated pass M2 to M8 (2026-12-22):** two more gaps closed in M2: X-11 (M2 did not call M4's SuggestCooks and ReserveCookRoom although the M4 design relies on it; now M2-FR-28, AC-M2-26, TC-M2-34, T-M2-021) and X-12 (M2 had no requirement to ask M8 for the request-outcome notices in M8's catalogue; now M2-FR-29, AC-M2-27, TC-M2-35, T-M2-022). Result unchanged: no Critical or High finding open; Gate B can pass for the local scope; not recorded as passed.
