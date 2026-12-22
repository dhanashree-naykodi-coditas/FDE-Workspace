# Dabba: Session Log

Chronological, append only. Short entry per session; full detail in `archive/session-NNN-*.md`.

<!-- Entry format:
## Session NNN, <date>, <topic>
- Done:
- Decisions (Proposed/Approved/Rejected):
- Open questions:
- Next:
-->

## Session 001, 2026-12-19, Instructions check and open-questions review
- Done: confirmed which CLAUDE.md files load and the Fixed rules; summarised the 29 open questions by priority (High 13, Medium 13, Low 3).
- Decisions (Proposed/Approved/Rejected): none. Proposed only: consider raising OQ-025 and OQ-028 above Medium.
- Open questions: no new ones; all 29 remain Open.
- Next: confirm roles and approver (OQ-026), launch scale (OQ-002) and deadline (OQ-003); review Candidate items; then `/fde-requirements-analysis`.

## Session 001 (continued), 2026-12-20, Open-question answers, requirements analysis and review
- Done: 29 open questions answered; requirements analysis (REQ 17 to 27, 18 acceptance criteria, 8 candidate modules); four review batches plus the late-cancellation decision. Approved: 19 REQ, 7 BR, 5 EC, 17 AC.
- Decisions (Proposed/Approved/Rejected): DEC-004 to DEC-011 Approved by the user. Proposed only: module list, compensation proposal (OQ-009), the held items.
- Open questions: OQ-030 to OQ-037 added; 37 in total (21 Answered, 8 Partly answered, 8 Open).
- Next: decide OQ-009 and BR-004; settle OQ-037, OQ-004, OQ-030, OQ-034, project deadline; approve the module list.

## Session 002, 2026-12-20, Compensation rules, lunch guarantee, held-item review and module list
- Done: compensation rules decided and recorded (BR-008, BR-014 to BR-017); lunch guarantee BR-004 confirmed with a fallback; batch 5 of the held items approved; acceptance criteria AC-019 to AC-033 approved; candidate module list approved. No code or repositories.
- Decisions (Proposed/Approved/Rejected): DEC-012 to DEC-018 Approved by the user in chat. Nothing left as Proposed from this session except the held items, which wait on client answers.
- Open questions: OQ-009 answered; OQ-038 to OQ-041 added; OQ-037 and OQ-025 extended; 41 in total (22 Answered, 7 Partly answered, 12 Open).
- Next: client call on the open High items and missing values; start module documents for M1 to M3 when the user decides.

## Session 003, 2026-12-21, Module documentation M1 to M8 (documentation only)
- Done: client-call agenda; full documentation sets for M1 to M8 (plan, requirements, spec, design, decisions, tests, tasks, review, research); OQ-065 to OQ-097 added; REQ-010 approved; project files kept current. No code, technology or repositories.
- Decisions (Proposed/Approved/Rejected): DEC-019 to DEC-034 Approved by the user in chat (working assumptions per module and Gate A approved / Gate B held for M1 to M8). All module items and the working-assumption values stay Proposed; the client has not confirmed them.
- Open questions: 97 in total at the end of this session's work (22 Answered, 27 Partly answered, 48 Open). DEC-035 to DEC-039 and `architecture/` come from another session and are not covered here.
- Next: client call on the open questions, or carry on with the architecture stage; review the Medium findings; Gate B once technology and client confirmation are in place.

## Session 004, 2026-12-21 to 2026-12-22, Open-question finalisation, architecture, India research, local scope and Gate B
- Done: 48 Open questions finalised as working assumptions; `architecture/` (overview, technology decisions, database, review, spikes, India provider research, local-development scope); spikes S-5 and S-1 logic passed, S-2 skipped, S-3 prepared only; M1 to M8 updated; seven cross-module gaps fixed (X-11 to X-17); Gate B approved for M1 to M8 for the local-development scope only. No code, no repository.
- Decisions (Proposed/Approved/Rejected): DEC-035 to DEC-048 recorded; Approved by the user in chat except DEC-036 (Proposed). Scope: development and testing on the user's machine; production hosting and providers out of scope (DEC-046).
- Open questions: 106 in total (76 Answered, 29 Partly answered, 1 Open: OQ-104). OQ-098 to OQ-106 added.
- Next: approve creating the backend repository; implement M1, M8 core, M3, M2, M4, M5, M6, M7 in order; answer OQ-104 before real money.

## Session 005, 2026-12-22, Local implementation of M1 to M8
- Done: backend repository created at the user's approval and all eight modules built and committed locally (M1, M8 core, M3, M2, M4, M5, M6, M7, then the M8 and M1 leftovers); 223 tests pass; task statuses and `PROGRESS.md` updated. Nothing pushed.
- Decisions (Proposed/Approved/Rejected): no new DEC- ids. Approved in chat: creating the repository, committing locally, the build order. Proposed: every working assumption made in code (listed in the archive) and the three-at-a-time M8 delivery limit.
- Open questions: OQ-107 to OQ-111 added (see `OPEN_QUESTIONS.md`).
- Next: user reviews the assumptions and held items; record test results in `tests.md`; screens and contract mocks.

## Session 006, 2026-12-22, Frontend for customer, cook, staff and rider
- Done: new repository `repos/dabba-web` (React, Vite, TypeScript) approved by the user; backend HTTP layer and routes; customer, cook, staff (operations, lead, administrator, finance) and rider screens; customer diet, redirect and report photos; local file stand-in (migration 010). Full backend suite 229 tests pass. Committed locally; nothing pushed.
- Decisions (Proposed/Approved/Rejected): no new DEC- ids. Approved in chat: the `dabba-web` repository and the React stack. Proposed: staff shell with role tabs, photos in the database, rider contact through the platform.
- Open questions: OQ-107 to OQ-111 still open; photo storage and retention not yet logged.
- Next: user decides where, if anywhere, to push (no remotes exist); remaining staff screens; test results into `tests.md`.
