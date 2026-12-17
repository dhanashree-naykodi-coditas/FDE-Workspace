# SDD Methodology (Specification-Driven Development)

Rule: **no implementation until the module's documents are reviewed and the user has approved them.**

## 1. Where documents live (one owner per fact)
| Document | Owns | Location |
|---|---|---|
| Discovery transcript, notes | raw client input | `discovery/` |
| Business requirements, rules, edge cases, acceptance criteria | project-wide registers | `requirements/` |
| `plan.md` | scope, approach, dependencies, order | `modules/<m>/` |
| `requirements.md` | module requirements (functional, non-functional, rules, edge cases), linked by ID to project registers | `modules/<m>/` |
| `spec.md` | expected behaviour, workflows, acceptance criteria | `modules/<m>/` |
| `design.md` | architecture, components, DB changes, API contracts | `modules/<m>/` |
| `tasks.md` | ordered tasks, dependencies, status, repo tag `[repo: x]` | `modules/<m>/` |
| `tests.md` | test scenarios and expected results | `modules/<m>/` |
| `review.md` | findings, severity, resolution, approval | `modules/<m>/` |
| Optional: `research.md`, `decisions.md`, `implementation-notes.md`, `deployment.md` | investigation, module decisions, deviations, deploy needs | `modules/<m>/` |
| Project architecture, DB, API, security, testing, devops | whole-project design | `architecture/` (created when that stage is reached) |
| Repo-local technical docs | how one repo is built | `<repo>/docs/`, `<repo>/CLAUDE.md` |

Do not repeat content across files. Link by ID or path. If two files disagree, the document that OWNS the fact wins; fix the other.

## 2. Module workflow (17 steps)
1. Analyse requirements. 2. Identify missing information and edge cases. 3. Define scope and dependencies.
4. `plan.md`. 5. `requirements.md`. 6. `spec.md`. 7. `design.md`. 8. Define API and DB changes.
9. `tests.md`. 10. `tasks.md`.
11. Reviews: requirement, architecture, security, UX. 12. Record in `review.md`.
13. Resolve findings and **get the user's approval (Gate B)**.
14. Implement only after approval. 15. Run tests and code review.
16. Update every affected document. 17. Mark complete only after acceptance criteria pass **(Gate C)**.
Follow dependency order; finalise shared contracts first.

## 3. Gates
- **Gate A, Definition of Ready for design:** requirements have sources; open questions that affect the module are answered or explicitly parked; scope and dependencies are clear.
- **Gate B, Definition of Ready for implementation:** spec with acceptance criteria; design; contracts for dependencies final; tests defined; tasks ordered; `review.md` has no unresolved Critical/High finding; **user approval recorded**.
- **Gate C, Definition of Done:** all acceptance criteria pass; tests run and results recorded; code review done; no unresolved Critical/High security finding; docs updated; deployment notes written where relevant; `PROGRESS.md` updated; user accepts.
Never pass a gate with an unresolved Critical issue.

## 4. Change control
When a requirement changes: update `requirements.md` → `spec.md` → `design.md` → `tasks.md` → `tests.md` → `review.md` (in that order), then `DECISIONS.md` and `PROGRESS.md`. Record deviations found during coding in `implementation-notes.md`, and update the spec if behaviour changed.

## 5. Traceability
Chain: `D-` (discovery) → `REQ-`/`BR-`/`EC-` → `AC-` / spec section → design section → `T-` → `TC-`.
- The **source** (`D-` ids) is recorded in the requirement registers.
- `TRACEABILITY.md` records the **downstream** links per ID. Gap = an approved item with no test, or a test with no requirement.

## 6. Review severity
Critical (blocks gate) · High (fix before implementation or release) · Medium (fix or accept with reason) · Low (note). Each finding in `review.md`: ID, area, description, severity, resolution, status, approver.
