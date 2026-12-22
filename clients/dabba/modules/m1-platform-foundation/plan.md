# M1 Platform Foundation: Plan

Status: Draft · Last updated: 2026-12-20 · Owner of facts: scope, approach, order

Module approved in the candidate module list (DEC-018, `requirements/candidate-modules.md`). All module items below are `Proposed` until the user confirms them (Gate A / Gate B in `review.md`). Documentation only: no code, repository, technology or platform is decided.

Module-level ID prefixes (so they do not clash with the project registers): `M1-FR-` functional requirement, `M1-NFR-` non-functional, `M1-BR-` module rule, `M1-EC-` edge case, `AC-M1-` acceptance criterion, `T-M1-` task, `TC-M1-` test case, `M1-DEC-` module decision, `M1-F-` review finding.

## Objective
Give every other module the common base it needs: who a user is and which role they have, what each role may see and do, and one place where the configurable parameters live (REQ-026, REQ-027, REQ-001; the identity part of BR-007). M1 holds no meal, money or delivery logic; it only supplies identities, permissions and parameter values to the modules that do.

## Scope
In scope:
- User identity and accounts for customers, cooks, riders and operations users (REQ-001, identity part of BR-007).
- Roles and role assignment, including the designated lead (BR-016 says "who is the lead is a configured assignment").
- Role-based access to information and actions, with "deny by default" for unauthorised roles (REQ-026, AC-007).
- Which interface (customer, cook, rider, operations/admin) a role may use (REQ-001, AC-012).
- The parameter registry: named configurable parameters, their values, who changed them and when (REQ-027, DEC-005).
- A record of changes to roles and parameters (proposed, see M1-FR-010 and OQ-032).

Out of scope (owned elsewhere or not decided):
- Free-trial rules and the "one trial per customer" check: M2 (BR-007 itself is held, OQ-007). M1 only provides the identity the check uses.
- What the parameter values are (deadline hours, credit amounts, plan prices): client decisions, open (OQ-003, OQ-004, OQ-037, OQ-040, OQ-028, OQ-034). M1 stores them; it never decides them.
- Sending messages: M8. Payments and money records: M7.
- Platforms, languages, screens and visual design of the four apps (OQ-022). Technology and repositories.
- A finance interface: finance users' application is undecided (OQ-031); M1 will hold a finance role only after the user confirms it (OQ-043).
- Pilot data migration (OQ-029: assume no existing system).

## Approach
Keep it as small as the launch scale allows (REQ-017: 15 cooks, 2,000 subscribers; operations is Rahul and two more, D-030):
1. A fixed, small set of roles with the permissions of each written in the spec, rather than roles that operations can design themselves (`M1-DEC-001`).
2. One access check that every module asks, so the rule "unauthorised roles are denied" is written once (`M1-DEC-002`).
3. Parameters kept as dated values with history, so a past decision can be explained with the value that applied then (`M1-DEC-003`).
Alternatives and reasons are in `decisions.md`.

## Dependencies
| Depends on | Type | Needed by (step) | Status |
|---|---|---|---|
| Client confirmation of OQ-042, OQ-044 (working assumptions, DEC-019) and answer to OQ-043 | person (Aniruddha, Rahul, Mitul) | Spec sign-off for roles, visibility and sign-in | Working assumption; client to confirm |
| Client answer OQ-032 (who the administrators are; availability; retention; law) | person | Spec W3, W4 and the NFR values | Partly answered (DEC-019) |
| Client answer OQ-022 (platforms, languages) | person | Technical design beyond the logical level | Open |
| Provider of M1 to M2 to M8 (all modules use roles, access check and parameters) | module | Every other module's spec | Proposed contract in `design.md`, registered in `DEPENDENCIES.md` |

M1 itself depends on no other module.

## Execution sequence
1. Confirm the roles and the information each role may see (OQ-042, OQ-043).
2. Confirm the parameter list and who may change it (OQ-032, OQ-047).
3. Finalise the access-check and parameter contracts (`design.md`) before M2 and M3 specs rely on them.
4. Gate B review. Only then tasks `T-M1-*` may start.

## Risks and open questions
- The conflict between AC-007 and REQ-021/REQ-008 was settled by DEC-019 (AC-007 reworded, role table in `spec.md`); the exact fields still need the client (OQ-042, finding `M1-F-001`).
- Sign-in and account creation follow DEC-019; the client's preference, vetting of cooks and riders, and lifetimes are still open (OQ-044).
- Whether a changed parameter affects bookings already made: OQ-045.
- The parameter list may be longer than REQ-027 names (values written as "[parameter]" in BR-013 to BR-016): OQ-047.
- Account suspension, deletion and data retention are not discussed: OQ-046, OQ-032.
- Per-cook differences for the cutoff are open (OQ-004), which decides whether a parameter can have more than one value.
