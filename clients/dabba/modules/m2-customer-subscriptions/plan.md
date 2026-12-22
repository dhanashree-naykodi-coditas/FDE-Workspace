# M2 Customer Subscriptions: Plan

Status: Draft · Last updated: 2026-12-21 · Owner of facts: scope, approach, order

Module approved in the candidate module list (DEC-018). Specified second, after M1 (Gate A approved, DEC-020). All `M2-` items are `Proposed` until the user confirms them. Documentation only: no code, technology, platform or repository is decided.

Module-level ID prefixes: `M2-FR-` functional, `M2-NFR-` non-functional, `M2-BR-` module rule, `M2-EC-` edge case, `AC-M2-` acceptance criterion, `T-M2-` task, `TC-M2-` test, `M2-DEC-` module decision, `M2-F-` review finding.

## Objective
Let a customer subscribe to a cook on a monthly plan paid in advance, and manage their own days: skip a meal day, pause for a period, or send one day's meal to another address, provided they tell the platform before the cutoff (REQ-002, REQ-003, REQ-019, REQ-020, BR-002). M2 also holds the customer's addresses, allergies and dietary preferences (REQ-004), and the held items: shared subscriptions (REQ-005), free trial (REQ-011, BR-007) and referral reward (REQ-012). M2 decides what each customer wants for each meal day; it does not allocate cooks, deliver, take payments or send messages.

## Scope
In scope:
- Subscription: create, hold its state, link it to a customer and a cook, and start it when the advance payment is confirmed (REQ-002).
- Customer profile: delivery addresses, allergies and dietary preferences, as stored data (REQ-004). Who sees them is M1's role table (REQ-021, DEC-019).
- Skip, pause and redirect requests: receive, judge against the cutoff, record the outcome (REQ-003, REQ-019, REQ-020, BR-002).
- Late requests: not accepted as a skip, the meal counts as received (BR-012); carry out an exception that operations approved (BR-013).
- The list of meals needed per day, with address and dietary information, for the modules that allocate and deliver (the "meal list").
- Events that tell M7 to adjust the advance balance (REQ-025 is owned by M7).
- Held, documented only as placeholders: shared subscriptions (REQ-005, Approved but rules open), free trial and one-trial check (REQ-011, BR-007, Proposed), referral reward (REQ-012, Proposed).

Out of scope (owned elsewhere or undecided):
- Cook suggestion and allocation, replacement of an unavailable cook: M4 (REQ-018, REQ-007, BR-003, BR-004). Cook menus, capacity and prices: M3.
- Collecting the advance, balance adjustment, refunds, credits, payouts, platform charges: M7 (REQ-002 payment part, REQ-025, BR-001, BR-011).
- Deciding and paying an exception, compensation cases: M6 (BR-013, BR-014 to BR-017).
- Delivery and steel boxes: M5. Messages to customers: M8.
- Customer plan structure and prices (OQ-028, OQ-034); platforms and languages (OQ-022).
- What the first launch excludes (OQ-033).

## Approach
Keep it as small as launch scale allows (REQ-017: 2,000 subscribers; DEC-004):
1. Think in **meal days**: for each subscription and each working day there is one record of what the customer wants (scheduled, skipped, paused, redirected, or skipped by approved exception). Requests change meal days; nothing else does (`M2-DEC-001`).
2. Every request is judged once, against the cutoff read from M1 at the moment the platform receives it, and the outcome is stored and not changed (`M2-DEC-002`).
3. The cutoff and every other value come from the M1 parameter registry, so nothing is hard-coded (REQ-027).
4. The meal list is a read-out of meal days; M4 and M5 read it, they never edit it (`M2-DEC-003`).
Alternatives and reasons: `decisions.md`.

## Dependencies
| Depends on | Type | Needed by (step) | Status |
|---|---|---|---|
| M1: access check, accounts, GetParameter (cutoff, working days, plans, referral reward, shared-subscription rules, trial length, longest pause), FindCustomerByIdentifier | module | all workflows | M1 Gate A approved; contracts Proposed (technology undecided) |
| M7: confirmation that the advance is paid; balance adjustment for each changed meal day | module | W1, W2 to W4 | Not yet specified (M7 later); how the advance is collected: OQ-023 |
| M3 and M4: the cook a customer subscribes to, cook suggestion, allocation from the meal list | module | W1, W10 | Not yet specified; M3 is next |
| M6: approved exceptions for late requests | module | W5 | Not yet specified |
| M8: tell the customer the outcome of a request | module | W2 to W5 | Not yet specified |
| Client answers OQ-048 to OQ-056 and OQ-004, OQ-035, OQ-007 | person | Spec sign-off, Gate B | Open |

## Execution sequence
1. Confirm the cutoff form and the subscription structure (OQ-048, OQ-049, OQ-050).
2. Confirm pause, redirect and dietary details (OQ-051 to OQ-053, OQ-035).
3. Specify the held parts (shared subscription, trial, referral) only after their answers (OQ-054, OQ-055, OQ-007, OQ-008).
4. Finalise the contracts with M1, M4 and M7 in `design.md` before building.
5. Gate B review. Only then tasks `T-M2-*` may start.

## Risks and open questions
- **Cutoff form:** working assumption (DEC-021): a clock time on an earlier day. The time, the number of days before and calendar-or-working-day are open (OQ-048, `M2-F-001`). Per-cook cutoffs: OQ-004.
- **Subscription structure:** working assumption (DEC-021): one lunch per working day, one-month plan, renewal by paying the next advance. Month type, leftover balance, leaving mid-period are open (OQ-049).
- **Choosing a cook and dishes:** working assumption (DEC-021): one named cook from suggestions, the cook's weekly menu, change at period start. Mid-period change is open (OQ-050).
- **Allergy and Jain responsibility:** working assumption (DEC-021): urgent safety incident, cooks declare diets, M4 filters. Liability and wording are for the client's legal adviser (OQ-039).
- **No values yet:** every parameter M2 needs is unset. Launch cannot happen until they are set; behaviour while unset: `M2-EC-08`, `M2-F-005`.
- **Allergy and Jain responsibility** for a wrong meal is open (OQ-039); M2 can store dietary data but cannot define what the platform promises about it.
- **Held items** (REQ-011, REQ-012, BR-007) and **REQ-005 without rules** (OQ-054) cannot be specified fully.
- Pause length, resume and effect on the plan: OQ-035, OQ-051. Redirect limits: OQ-052. Request channel and recording on behalf: OQ-056.
- Launch scale check (OQ-030): meals per subscriber per day affects the plan design.
