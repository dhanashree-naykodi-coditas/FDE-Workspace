# Dabba: Project Context

Last updated: 2026-12-22. Owner of facts: business and technical context of this client.
All content below comes from discovery call 1 (`D-` ids) and is **Candidate** unless stated. Decisions DEC-004 to DEC-018 (in `DECISIONS.md`) are Approved. The user's answers to the open questions (2026-12-19) are in `OPEN_QUESTIONS.md`; the requirements were reviewed on 2026-12-20 (`requirements/`).

## Client background
Dabba connects two groups (D-003):
- Home cooks (the transcript says "aunties, retired people") who make good food but have no proper way to sell it.
- Office workers and students who want home-cooked food ("ghar ka khana") every day without having to think about it.
A pilot has already been run (D-013, D-025, D-031). Its size and results are not stated.

## Business objectives (as stated)
- Give home cooks a way to sell (D-003).
- Give customers daily home-cooked meals on a monthly subscription (D-003, D-005).
- Customers pay only for what they actually get (D-009).
- Never give a cook more meals than she declared; the pilot lost two cooks this way (D-013).
- Guarantee a lunch to each subscriber on every working day (D-014).
- Operations should learn about problems before customers call (D-030).
- Month-end books must tally to the rupee (D-031).

## Stakeholders and user groups
Summary only. Details and inferred roles: `discovery/stakeholders.md`.
On the call: Aniruddha, Vandith, Rahul, Mitul, Shatakshi. User groups: customers, cooks, riders, operations team, finance team. Customers and cooks were not on the call.

## Workflows (as described)
- **Customer:** finds a cook nearby, subscribes monthly, pays in advance; can skip a day, pause for holidays, or redirect a day's meal to another office, if they tell Dabba in time (D-005).
- **Cook:** publishes a weekly menu and how many meals she can do (D-013); sets her own prices (D-017); is paid weekly (D-017).
- **Delivery:** riders pick up from several kitchens and drop before lunch; steel boxes must come back; some offices do not let riders past reception; some places have no network (D-020).
- **Cook unavailable:** happens often (illness, gas cylinder finished, festival); the customer must still eat; the pilot solved it by calling other cooks manually (D-016).
- **Money:** a platform fee on every meal (D-024, wording unclear); free trial for new customers; friend-referral reward (undecided); compensation for late, wrong or missing food (D-024, D-026).
- **Operations:** a team of three (Rahul and two more) coordinates through WhatsApp groups today (D-030).
- **Finance:** advance money, refunds and cook payouts must reconcile at month end (D-031).

## Scope (high level)
Four applications: customer, cook, rider, operations team (D-035). Eight business modules are approved (DEC-018, `requirements/candidate-modules.md`); documentation sets for all eight exist in `modules/` (Gate A approved, Gate B held, DEC-020 to DEC-034). Technology, platforms, repositories and delivery date are not decided.

## Constraints stated
- Launch scale: initial assumption is 15 cooks and 2,000 subscribers; 50 cooks is a possible later expansion (D-033, D-034; DEC-004, resolves OQ-002).
- Delivery deadline: the project deadline is still unknown (D-035; OQ-003, partly answered; the user confirmed the answer given covers only the daily lunch deadline). The daily meal delivery must finish before lunchtime; the exact time is configurable (DEC-005).
- Poor or no network in some locations (D-020); some offices restrict riders (D-020).

## Glossary (language notes)
Dabba = tiffin / lunch box, and the product name · ghar ka khana = home-cooked food · sabzi = vegetables (used for ingredient cost, D-008) · matlab = "I mean" · accha / arre / haan = okay / hey / yes · bilkul nahi = absolutely not.

## Current status
Discovery call 1 (incomplete; the call ended early, D-037) is preserved and analysed. Requirements and rules: see `requirements/`. Modules M1 to M8 are specified and Gate B is approved for the local-development scope only (DEC-047, DEC-048); production is out of scope for now (DEC-046). Architecture: `architecture/`. The backend (`repos/dabba-backend`) is built and committed locally for all eight modules (session 005); the web screens for customer, cook, staff and rider are in `repos/dabba-web` (session 006). See `PROGRESS.md`.
