# Dabba: Architecture Review

Status: **Proposed**, not a gate · Last updated: 2026-12-21 · Owner of facts: architecture findings, risks, spikes.
Reviewed: `overview.md`, `technology-decisions.md`, `database.md` against `standards/checklists/architecture.md` and `database.md`. No gate is approved here.

## 1. Architecture checklist
| Check | Result | Note |
|---|---|---|
| Satisfies every Approved requirement (traceable) | Met for the logical level | Modules M1 to M8 map to components (overview 3); finer mapping happens in each module's design |
| Simplest solution; each component justified | Met | One backend, one database, one worker; reasons in overview 2 and TD-01, TD-04, TD-09 |
| Alternatives and reasons recorded | Met | 2 or 3 options for each of TD-01 to TD-10 |
| Responsibilities clear; no hidden coupling | Met with a rule | Strict module boundaries need a review rule (AR-F-004) |
| One source of truth per fact | Met | overview 4, database 3 |
| Integration points, contracts, failure behaviour | Partly | Event rule and outbox defined; exact contract names and shapes not final (Gate B step) |
| Scale matches stated volumes | Met | database 7 |
| Reliability: retries, idempotency, timeouts, offline, recovery | Partly | Designed (overview 5, 6, 9); recovery targets are parameters (OQ-103); offline needs spike S-1 |
| Observability | Partly | Listed (overview 9); concrete alerts set by the devops step |
| Security and privacy | Partly | Summary in overview 8; full security review per module before Gate B (skill `fde-security-privacy-review`) |
| Configuration and secrets externalised; environments consistent | Met | overview 10, TD-11 |
| Team can build, run and maintain it | **Not known** | Skills, size and budget unknown (OQ-098, OQ-099) |
| Risks and unknowns listed with mitigation or spike | Met | section 4 |

## 2. Database checklist
| Check | Result | Note |
|---|---|---|
| Entities trace to requirements; names consistent | Met | from module designs |
| Keys, constraints enforce rules | Met at logical level | database 3 |
| Normalisation | Met | no deliberate denormalisation except derived balances (DB-2) |
| Money as integer minor units, currency explicit | Met | database 5; currency is a parameter (X-9) |
| Time in UTC with a rule for business days | Met | database 5 |
| Status values and transitions defined | Partly | database 4 is proposed and must be aligned with each module spec |
| Audit trail; delete decided | Met | append-only; no delete for money and decisions |
| Indexes and volume estimated | Met | database 7 |
| Migrations versioned and reversible | Met | database 8 |
| Personal data minimised, classified, protected | Met at design level | retention values are parameters (OQ-046, OQ-101) |
| Backup, restore, retention | Partly | defined; targets are parameters (OQ-103) |

## 3. Findings
| ID | Area | Finding | Severity | Resolution (proposed) | Status |
|---|---|---|---|---|---|
| AR-F-001 | team | The builders' skills, size and budget are not known, so TD-02, TD-03 and TD-05 cannot be final. | High | Answer OQ-098 and OQ-099, or approve the stated working assumptions. | Resolved by DEC-040 (language and tool); hosting provider still to name |
| AR-F-002 | external | The payment gateway and its payout support are not known (TD-06). Weekly payouts (BR-005) depend on it. | High | Answer OQ-102; run spike S-3 on the shortlist. | Open |
| AR-F-003 | legal | The country and the legal rules (data protection, text sender rules, tax) are not stated. They decide data location, retention and the text provider. | High | Answer OQ-101. The design avoids assuming a country. | Open |
| AR-F-004 | structure | A modular monolith depends on discipline: a module reading another's tables breaks the boundary. | Medium | A written rule in the backend repo's `CLAUDE.md` and a check in the pipeline. | Open |
| AR-F-005 | offline | Background sending and photo upload on phones can be limited by the operating system and battery settings. | Medium | Spike S-1. | Open |
| AR-F-006 | data | Status tables in database 4 are not yet aligned with every module spec. | Medium | Align during each module's Gate B review. | Open |
| AR-F-007 | operations | Production access, secrets handling and on-call are not planned. | Medium | The devops step (skill `fde-devops-plan`) after approval. | Open |
| AR-F-008 | scope | Recovery and availability targets are not set (OQ-103). | Low | Parameters; working assumption stated. | Open |
| AR-F-009 | documentation | The mapping from each T-Mx-000 task to the approved decisions is not written yet. | Low | Done when decisions are approved. | Open |

No Critical finding. The three High findings are missing inputs, not design faults. They can be resolved by your decision (approve the working assumptions) or by answers.

## 4. Spikes (short experiments before the choice is final)
| ID | Question | Decides | Done when |
|---|---|---|---|
| S-1 | Does the offline queue send reliably in the background on the target phones, with photos, in a basement test? | TD-02, rider app design | A rider-like test passes on the phones in OQ-100 |
| S-2 | Can the chosen cross-platform tool do everything the three apps need (push, local store, camera)? | TD-02 tool | A small app does all four |
| S-3 | Do the shortlisted gateways collect the advance, reverse a payment and pay out weekly in test mode? | TD-06 | A test-mode run of each flow |
| S-4 | Does the managed identity service support phone codes, invitation-only accounts and a second step? | TD-08 | A test with each account type |
| S-5 | Does the guarded capacity update hold under two simultaneous requests? | DB-1, BR-003 | A concurrent test shows no overbooking |
| S-6 | Do text and push messages arrive in time for urgent notices in the target area? | TD-07 | Delivery times recorded at lunch hours |

## 5. What approval of this stage unblocks
Approving TD-01 to TD-11 (in full, or with the "choose after" wording for TD-02, TD-03, TD-05, TD-06, TD-07) resolves the prerequisite tasks T-M1-000 to T-M8-000. Each module's Gate B still needs its own review and your approval. No repository is created until you approve it (fixed rule 5).

## 6. After DEC-039 (2026-12-21)
The direction is approved; findings AR-F-001 to AR-F-003 stay Open because the product choices wait on OQ-098 to OQ-102. The prerequisite tasks T-M1-000 to T-M8-000 stay Blocked until those choices are recorded. No gate changed.

## 7. After DEC-040 (2026-12-21)
AR-F-001 (team and budget) is resolved by accepted working assumptions for the language and tool; the hosting provider is still unnamed. AR-F-002 stays Open until spike S-3 and a gateway choice. AR-F-003 stays Open in substance: no country is assumed, so the text provider and retention values wait on the data. Four product choices remain (hosting provider, payment gateway, message providers, identity service). No gate changed.

The plan for S-1 to S-6 and the hosting comparison D-1 is in `architecture/spikes.md` (Proposed; nothing run; running needs approval).

## 8. After the first spikes (2026-12-22)
S-5 passed: DB-1 is mitigated at design level. S-1 logic passed; the device part waits for S-2. S-2 and S-4 are blocked on an approval (mobile tools install; a test account). No finding was closed by this. No decision was recorded. No gate changed.

## 9. After skipping S-2 (DEC-042, 2026-12-22)
| ID | Area | Finding | Severity | Resolution | Status |
|---|---|---|---|---|---|
| AR-F-010 | technology | React Native's fit for push, local storage, camera and the offline queue is unverified, and the device part of S-1 is deferred with S-2. | Medium | Accepted risk (DEC-042). Check in the first build tasks of M3 and M5 with a small vertical slice before the full apps; re-open TD-02 if it fails. | Accepted for build |

## 10. After the India research (DEC-043, 2026-12-22)
| ID | Area | Finding | Severity | Resolution | Status |
|---|---|---|---|---|---|
| AR-F-011 | money flow | India's payment aggregator rules may not allow the DEC-031 money model (monthly advance held as balance, weekly payouts after deductions) as designed. The rules do not address it directly (OQ-104). | High | Written answer from the gateway and an adviser before M7 Gate B; S-3 tests the flows. | Open |
| AR-F-012 | compliance | FSSAI registration of cooks, GST handling and DPDP duties are not in the requirements (OQ-105, OQ-106). | High | Proposals P-1 to P-4 in `provider-research.md`; approve or reject them; adviser review. | Open |
| AR-F-013 | go-live | Text messages need a registered entity (DLT); the legal entity is not stated. | Medium | OQ-106; push and in-app notices work without it. | Open |
No gate changed and no product was chosen.

## 11. After DEC-044 (2026-12-22)
P-1 to P-4 are approved as working assumptions and added to the modules: M3-FR-26 (food-safety number), M7-FR-29 and M7-FR-30 (receipt, held settlement of contested amounts), M1-FR-022 and M1-FR-023 (consent and incident records), M8-FR-21 (breach notice). AR-F-011 stays Open (the gateway's written answer on the money structure, OQ-104). AR-F-012 is Partly resolved: the requirements exist, the adviser check is still wanted (OQ-105, OQ-106). AR-F-013 stays Open (the legal entity). No gate changed.

## 12. After DEC-046: local development scope (2026-12-22)
Production hosting and provider setup are out of scope for now. Effect on the findings: AR-F-001 (team and hosting), AR-F-002 (gateway), AR-F-003 (legal rules) and AR-F-013 (legal entity) are **deferred to the production-readiness list** (`local-development.md` section 6) and do not block local building; AR-F-011 (money structure, OQ-104) must be answered before M7 handles real money and before M7 goes live, not before it is built and tested against the fake gateway. AR-F-010 (mobile tool fit) is unchanged and is checked when the phone apps start. New finding:
| ID | Area | Finding | Severity | Resolution | Status |
|---|---|---|---|---|---|
| AR-F-014 | local scope | Local-only shortcuts (fixed test code, "sign in as") could reach a shared environment. | Medium | Local-only by design: shortcuts only in test code, refused unless the environment is `local`, a test proves they are absent otherwise, and the application fails closed. | Proposed (needs approval of `local-development.md`) |
No product was chosen and no account opened.
