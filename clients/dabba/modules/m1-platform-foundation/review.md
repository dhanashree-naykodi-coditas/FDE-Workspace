# M1 Platform Foundation: Review

Status: Gate A approved (DEC-020); Gate B approved for the local-development scope (DEC-047) · Last updated: 2026-12-22 · Owner of facts: findings and approvals

Reviews done by Claude on 2026-12-20 against `standards/checklists/` (requirements, architecture, database, api, security-privacy, ui-ux, testing). Nothing is approved. Items found are `Proposed` resolutions for the user to decide. Recommended defaults for the three High findings (M1-F-001 to 003) are in `research.md`, marked as recommendations.

## Findings
| ID | Area | Finding | Severity | Resolution (proposed) | Status | Approved by |
|---|---|---|---|---|---|---|
| M1-F-001 | requirements | AC-007 (Approved) says any role other than authorised operations is denied customer and cook information. REQ-021/AC-004 (Approved) need the cook to see customers' allergies, and REQ-008 needs the rider to know where to deliver. Read literally, the two conflict. | High | Treat AC-007 as the general rule and list task-based exceptions in the spec (role table in `spec.md`). The user confirms the list and the wording of AC-007 (OQ-042). | Resolved as a working assumption (DEC-019, 2026-12-20); client to confirm the fields (OQ-042) | User (chat, 2026-12-20) |
| M1-F-002 | security | Sign-in method, identity verification, how cooks and riders get accounts, session lifetime and account recovery are not stated. M1 cannot be designed or tested beyond the logical level without them. | High | Ask the client (OQ-044). Until answered the design stays logical (W1 has open points). | Resolved as a working assumption (DEC-019, 2026-12-20); client to confirm preference, vetting, lifetimes (OQ-044) | User (chat, 2026-12-20) |
| M1-F-003 | security | Who may change parameter values and roles is not decided. These changes alter money outcomes (cutoff, credits, payouts), so unrestricted change is a fraud and error risk. | High | Ask (OQ-032). Proposed: a named authorised role; consider a second approver for money-relevant parameters (not decided; possible `M1-DEC`). | Resolved as a working assumption (DEC-019, 2026-12-20); administrators, money group, availability, retention, law still open (OQ-032) | User (chat, 2026-12-20) |
| M1-F-004 | requirements | The parameter list in REQ-027 is shorter than the "[parameter]" values used in BR-013 to BR-016, OQ-007 and OQ-035. | Medium | Confirm the extended list in `requirements.md` is in scope of the registry (OQ-047). | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M1-F-005 | requirements | Whether a changed parameter affects bookings or cases already open is not defined. | Medium | Ask (OQ-045). Dated values support either answer (M1-DEC-003). | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M1-F-006 | requirements | Non-functional values are missing: availability at lunch hours, data retention, privacy classification, audit needs (OQ-032). | Medium | Ask; NFR rows are marked "value open". | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M1-F-007 | security | The data-protection law that applies to Dabba's customer data (phone, email, addresses, allergies) has not been identified with the client. | Medium | Raise with the client (OQ-032, OQ-046). | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M1-F-008 | requirements | Time zone and currency for time-of-day and amount parameters are not stated. | Medium | Ask (OQ-047). | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M1-F-009 | requirements | Roles are inferred (OQ-026); whether one person may hold several roles, whether finance has a role, and whether "operations/admin" is one role are undecided. | Medium | Ask (OQ-043, OQ-031). | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M1-F-010 | requirements | The last holder of the lead role could be removed, leaving contested cases (BR-016) with no reviewer. | Medium | Proposed rule M1-EC-05: refuse removal of the last lead. User to confirm. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M1-F-011 | requirements | Account suspension, closure and deletion are not discussed (cook leaves; customer asks to be deleted). | Medium | Ask (OQ-046). Design avoids hard deletion until then. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M1-F-012 | UX | No screens exist yet. M1's own screens are few (sign-in, role and parameter admin). Cutoffs and deadlines shown to users come from the registry, so the checklist item "time-sensitive rules visible before acting" falls to M2, M5 and the apps. Languages and accessibility are parked (OQ-022). | Low | Carry the point into the M2 and M5 specs. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M1-F-013 | architecture | Technology and repository are undecided, so scalability, observability and recovery are reviewed only at the logical level. Launch volume is small (2,000 customers, 15 cooks), so no complex infrastructure is proposed. | Low | Revisit at the project architecture stage (T-M1-000). | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M1-F-014 | tests | TC-M1-13, 14, 18 and 19 are held on open questions or on other modules' specs (OQ-007, OQ-043, OQ-032 figures, M2). All Approved criteria (AC-007, AC-012) have a test. | Low | Release the held tests when the questions are answered. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M1-F-015 | requirements | Found at gate review (2026-12-21). Two-person approval (M1-FR-013) needs at least two authorised people; with an operations team of about three (D-030) one absence could stop a money-related change. Also, the lunch deadline, cutoff, working days and the late threshold are in the single-approver group, yet they decide who gets compensated (BR-012, BR-014). | Medium | Define who approves when the second person is unavailable, and decide whether the deadline, cutoff and late threshold join the money-related group (OQ-032). | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M1-F-016 | requirements | Found at gate review. M1 only creates accounts. The onboarding workflow for cooks and riders (application, vetting, approval screens) has no owning module; DEC-019 makes those accounts invite-only. | Medium | Decide the owner when M3 and M5 are specified (likely M3 for cooks, M5 for riders); ask about vetting (OQ-044). | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M1-F-017 | security | Found at gate review. The record of operations views of personal data (M1-FR-014) will grow quickly and its retention and who may read it are not defined. | Low | Define retention and reader with OQ-032. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |

No Critical finding. The three High findings (M1-F-001, 002, 003) were resolved as working assumptions by the user on 2026-12-20 (DEC-019); the client still has to confirm the open details, and the other findings (Medium and Low) remain Open. After DEC-019 the module gained M1-FR-013 to M1-FR-015, AC-M1-13 to AC-M1-18, TC-M1-20 to TC-M1-25 and changes to T-M1-001, T-M1-003 and T-M1-007; these additions were reviewed at the gate review of 2026-12-21 (findings M1-F-015 to 017) and are Proposed. The same pass corrected stale references (operation names, held-test list, plan dependencies) left over from DEC-019.

Change after Gate A (DEC-033, 2026-12-21): M8 needs to read an account's contact details and language, so M1-FR-016, AC-M1-19, TC-M1-26, T-M1-011 and the operation GetContactDetails were added. Gate A stands; Gate B stays held and the new item is Proposed (a working assumption the client has not confirmed).

## Checklist results (summary)
- **Requirements:** sources and statuses present; open values listed, not invented; actors named; scope and out-of-scope stated; dependencies listed; acceptance exists for every M1 requirement. Gaps: Medium findings 004 to 011, 015 and 016.
- **Architecture and database:** simplest option chosen (fixed roles, one access check); alternatives recorded in `decisions.md`; one source of truth per fact (roles, parameters); history for rule-sensitive changes; time and money rules stated; retention undecided.
- **API:** every operation names its callers; idempotency stated; error behaviour stated; contracts registered in `DEPENDENCIES.md` as Proposed; schemas, versioning and rate limits wait for the architecture stage.
- **Security and privacy:** default deny, fail closed, append-only record; remaining gaps are findings 007, 015 and 017 (002 and 003 resolved as working assumptions).
- **UX:** finding 012.
- **Testing:** every Approved criterion traced (see `TRACEABILITY.md`); negative and permission tests present.

## Approval gates
| Gate | Condition | Status | Approved by | Date |
|---|---|---|---|---|
| A: ready for design | requirements complete; open questions answered or parked | **Approved.** The open questions that affect the module are parked as OQ-032, OQ-042 to OQ-047 (Medium findings M1-F-004 to 011, 015, 016) and stay open. Recorded as DEC-020. | User (chat, 2026-12-21) | 2026-12-21 |
| B: ready to implement | spec, design, tests, tasks reviewed; no Critical/High open | **Approved for the local-development scope only (2026-12-22, DEC-047).** Covers building and testing M1 on the user's machine with fake data (DEC-046, `architecture/local-development.md`). Not covered: the backend repository (needs its own approval when implementation starts), production, any hosting or provider, real data or money. Earlier hold: DEC-020, DEC-038. M1-F-024 Resolved for the local scope. | User (chat) | 2026-12-22 |
| C: done | acceptance criteria pass; docs updated | Pending (no implementation) | | |

Rule: no gate passes while a Critical finding is Open. Approval is recorded only after the user confirms in chat.

## Change note, DEC-035 (2026-12-21)

DEC-035, DEC-036 and DEC-037 add working assumptions to this module (sections headed "DEC-035 working assumptions" in requirements, spec, tests and tasks). They were added after this module's Gate A. **No gate was re-run and no gate status changed here.** Gate A and Gate B stay as recorded in the gate table above; a focused re-review of the added items is still due before Gate B. The cross-module check is in `requirements/dec-035-consistency-check.md`. All new tasks are Blocked.

## Review of the DEC-035 additions (2026-12-21)

Checked against the requirements, architecture, security and privacy, UX and test checklists, and against the approved rules (BR-001 to BR-017, REQ approvals, DEC-019 to DEC-034). **Result: not passed.** The findings below are Open. No gate status changed. Gate B stays held. A High finding blocks Gate B, not Gate A.

| ID | Area | Finding | Severity | Resolution (proposed) | Status | Approved by |
|---|---|---|---|---|---|---|
| M1-F-018 | design | The added requirements, acceptance criteria, tests and tasks have no matching entries in design.md (no logical operations, data or events for the DEC-035 items). | High | Extend design.md for every new requirement of this module, then re-run this review. | Closed by the re-review of 2026-12-21 (design covers the requirement) | none |
| M1-F-019 | privacy | M1-FR-019 anonymises personal data after a retention period while BR-011 needs financial records to reconcile. The period and the applicable data-protection law are not set (OQ-046). | Medium | Ask the owner and the client's adviser; keep financial records unlinked, not deleted. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |
| M1-F-020 | requirements | The new parameters are listed in M1, but each module's own parameter table does not yet point to the M1 row, so a value could be defined twice. | Low | Add a pointer in each module's parameter table during design. | Accepted for Gate B (DEC-038, 2026-12-21; the open point stays recorded) | User (chat, 2026-12-21) |

## Re-review of the DEC-035 designs (2026-12-21)

Checked every row of "DEC-035 design additions" against its requirement, acceptance criteria, tests and tasks, the approved rules, and the architecture, security and privacy, API and test checklists. Coverage: every new requirement has a design row. **The eight High design findings are closed because the design now covers their requirements. The re-review is not a gate: no gate changed and Gate B stays held.**

| ID | Area | Finding | Severity | Resolution (proposed) | Status | Approved by |
|---|---|---|---|---|---|---|
| M1-F-021 | contract | CheckSeparation (M1-FR-017) is a new M1 operation offered to M6 and M7. It is a change after M1 Gate A, like GetContactDetails (DEC-033). | Low | Record it in the M1 contract list in design and DEPENDENCIES.md when Gate B is prepared. | Closed by the fix of 2026-12-21 | none |

## Gate B readiness after DEC-038 (2026-12-21)

Met: the working assumptions are accepted and every Medium and Low finding is accepted for Gate B (open points kept in each finding). Not met: (1) technology, repositories and providers are not decided (T-x-000 task of this module); (2) contracts with the neighbouring modules exist only at the logical level and are not final; (3) the Gate B review of this module has not been run. **Gate A and Gate B statuses are unchanged; Gate B stays held.**

## Gate B review, single consolidated pass (2026-12-22)

Scope: M1 against DEC-019 to DEC-045, BR-001 to BR-017, the approved architecture (DEC-039, DEC-040), the India research proposals (DEC-044) and what M2 to M8 call from M1. Settled decisions and the accepted Medium and Low findings (DEC-038) were not reopened.

**Checked and consistent:** every M1 requirement (M1-FR-001 to M1-FR-023) has an acceptance criterion, a test and a task; operations offered to other modules (CheckAccess, GetParameter, ListAccountsWithRole, FindCustomerByIdentifier, GetContactDetails, CheckSeparation) match what M2 to M8 call; event delivery follows M1-FR-021 and the outbox (TD-09); no default value is ever supplied (M1-FR-012); money in whole minor units and time in UTC with a business-day rule match `architecture/database.md`; no numeric value was invented.

**Contradictions found and fixed (2):**
| ID | Finding | Severity | Fix | Status |
|---|---|---|---|---|
| M1-F-022 | T-M1-015 (consent, notice and incident records) depended on the M8 task T-M8-016, but M1 is the foundation and M8 depends on M1 (T-M8-017 needs T-M1-014): a task cycle between the two modules. | Medium | Dependency removed; the notice leg is tested against an M8 mock (TC-M1-33). | Resolved |
| M1-F-023 | `architecture/database.md` did not list the Consent record and Incident record added by M1-FR-022 and M1-FR-023 (DEC-044). | Low | Added to the M1 entity row. | Resolved |

**Genuine blockers remaining (1):**
| ID | Blocker | Severity | What clears it |
|---|---|---|---|
| M1-F-024 | T-M1-000 is Blocked: the repository and the hosting provider and identity service are not chosen (TD-05, TD-08), so sign-in (M1-FR-015) cannot be built or its approach fixed. This is the known architecture blocker, not a specification fault. | High | Record the two product choices (hosting, identity), with S-4 run or the thin-sign-in fallback of TD-08 chosen; then T-M1-000 can be resolved. |

**Result:** the M1 specification is consistent and complete; no Critical finding; Gate B is **not passed** and remains **held** until M1-F-024 is cleared and you approve it in chat.

## Gate B reassessment for the local-development scope (DEC-046, 2026-12-22)

Basis: Dabba is developed and tested locally for now; production hosting and provider setup are out of scope. Proposals: `architecture/local-development.md` (local setup, local sign-in, deferred decisions). Nothing in M1's requirements, acceptance criteria or the approved rules changes.

**M1-F-024 re-assessed.** The blocker named the hosting provider and the identity service. Under the local scope neither is needed to build or test M1: the sign-in contract of M1-FR-015 is implemented by the local sign-in behind a `SignInMethod` interface (local-development.md section 3), and hosting is not needed to run the database and the application on the machine. M1-F-024 becomes **Resolved for the local scope, once you approve the local setup and local sign-in**. It remains a production-readiness item (identity service, hosting).

**Checks for the local scope:**
| Requirement or task | Local result |
|---|---|
| M1-FR-015, AC-M1-16 to AC-M1-18 | Testable locally with codes from the message sink and the same limits; provider-grade identity is a production item. |
| M1-FR-012 and the parameter values the tests need (code expiry, limits, idle time, retention) | Set as labelled test values in the registry; no hidden default; not business decisions. OQ-044 stays open for production values. |
| T-M1-009 (contract mocks for M2 to M8) | Unaffected; the local build provides the real operations. |
| T-M1-010 (scale and availability check) | Local part: measure the access decision at launch volumes on the machine. The availability part moves to the production-readiness list. |
| T-M1-000 | Resolved for the local scope by `local-development.md` when approved; creating the backend repository is the first implementation step and needs your approval at that time. |
| Risk: local-only shortcuts leaking to a shared environment | AR-F-014: local-only by design, guarded and tested. |

**Result for the local scope:** no Critical or High finding is open once the two proposals are approved; the two Medium and Low contradictions found earlier are fixed (M1-F-022, M1-F-023). **M1 Gate B can pass for the local-development scope.** It is **not** recorded as passed: it needs your approval in chat. The scope of that approval is local build and test only; it does not approve production, any provider, any repository creation or real data.
