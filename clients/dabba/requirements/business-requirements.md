# Dabba: Business Requirements

Project-wide register. Last updated: 2026-12-20.
Status: `Candidate` = stated in the discovery call, not confirmed. `Proposed` = wording sharpened from the user's answers of 2026-12-19 (OQ answers), waiting for the user's confirmation. `Approved` = confirmed by the user in chat and recorded in `DECISIONS.md`.
Do not implement Candidate or Proposed items. Unclear words are in the transcript header. Open details are in `OPEN_QUESTIONS.md`.
"Basis" shows where the meaning comes from: `D-` = discovery call statement, `OQ-` = the user's answer to that open question.

| ID | Requirement | Basis | Actor | Status | Notes |
|---|---|---|---|---|---|
| REQ-001 | Provide four separate interfaces: customer, cook, rider, and operations/admin. | D-035, OQ-022 | All | Approved | Platforms and languages open (OQ-022). Finance users' interface open (OQ-031). Approved by User (chat, 2026-12-20). |
| REQ-002 | A customer can subscribe to a cook on a monthly plan and pay in advance. | D-005, OQ-023 | Customer | Approved | How the advance is collected: open (OQ-023). Plans and prices: configurable (DEC-005), values open (OQ-028, OQ-034). Approved by User (chat, 2026-12-20). |
| REQ-003 | A customer can skip a meal day by informing the platform before the cutoff. | D-005, D-006, D-007, OQ-004 | Customer | Approved | Cutoff is configurable (DEC-005); default hours not set (OQ-004). See BR-002, EC-001. Approved by User (chat, 2026-12-20). |
| REQ-004 | A customer can record allergies and dietary preferences (for example Jain) on their profile. | D-011, OQ-021 | Customer | Approved | Filtering cooks or labelling meals not decided (OQ-021). Approved by User (chat, 2026-12-20). |
| REQ-005 | Family members or flatmates can share one subscription. | D-011, OQ-020 | Customer | Approved | Sharing rules are configurable (DEC-005); the rules are open (OQ-020). Approved by User (chat, 2026-12-20). |
| REQ-006 | A cook can publish a weekly menu. | D-013 | Cook | Approved | The capacity part moved to REQ-022. Approved by User (chat, 2026-12-20). |
| REQ-007 | When a cook is unavailable on a day, the system finds another available cook for the affected customers' meals. | D-014, D-016, D-017, OQ-010 | System | Approved | How a replacement is chosen, and the case with no replacement, are open (OQ-010). See EC-003. Approved by User (chat, 2026-12-20). |
| REQ-008 | Riders pick up meals from the kitchens and deliver them before lunchtime. | D-020, OQ-003 | Rider | Approved | The lunchtime deadline is configurable (DEC-005); the time is open. Pickup windows open (OQ-024). Approved by User (chat, 2026-12-20). |
| REQ-009 | The platform tracks the collection and return of steel boxes. | D-020, OQ-015 | Rider, Cook | Approved | Deposit, penalty and who bears the loss are open (OQ-015). See EC-006. Approved by User (chat, 2026-12-20). |
| REQ-010 | The rider app supports poor or no network and always shows the rider a clear delivery status. | D-020, D-022, OQ-016 | Rider | Approved | Approved by User (chat, 2026-12-21, DEC-027). Working assumption: every rider action works offline (OQ-072); which phones riders have, the allowed time difference and the wait before "not sent" are open. See EC-004 (still Proposed). |
| REQ-011 | A new customer can get a free trial. | D-024, OQ-007 | Customer | Proposed | One trial per customer: BR-007. Length and number of meals open (OQ-007). |
| REQ-012 | A customer who brings a friend gets a reward. | D-024, OQ-008 | Customer | Proposed | The reward is undecided and configurable (DEC-005). |
| REQ-013 | A customer is compensated when food is late, wrong, or not delivered. | D-026, OQ-009, DEC-012 | Customer | Approved | Rules: BR-008, BR-014 to BR-017. Amounts, the reporting window and the late threshold are open (OQ-040, OQ-036). Approved by User (chat, 2026-12-20). |
| REQ-014 | Ratings influence how orders are allocated to cooks, and new cooks also get opportunities. | D-028, OQ-013 | Customer, Cook | Proposed | See BR-009. Who rates what, and the balance, are open (OQ-013). |
| REQ-015 | The operations team receives alerts for delays, missing meals, cook unavailability and delivery issues. | D-030, OQ-018 | Ops | Approved | Alert channel and number of ops users open (OQ-018). Approved by User (chat, 2026-12-20). |
| REQ-016 | The platform tracks subscriptions, advance payments, refunds, compensation credits, platform-paid costs, cook payouts and deductions (including held deductions), and reconciles them at month end. | D-031, OQ-019, DEC-012, DEC-013 | Finance | Approved | See BR-011. The revenue part stays with BR-010 (held). What finance needs at month end, and what went wrong last month, are open (OQ-019); finance users' application: OQ-031. Reworded 2026-12-20 to add compensation items. Approved by User (chat, 2026-12-20). |
| REQ-017 | Initial launch scale is 15 cooks and 2,000 subscribers. 50 cooks is a possible later expansion. | D-033, D-034, DEC-004 | All | Approved | Approved by the user in chat, 2026-12-19 (DEC-004). Check of the ratio: OQ-030. |
| REQ-018 | The platform suggests cooks to a customer using location, availability, capacity, ratings and delivery feasibility. | D-005, OQ-024 | Customer | Approved | Split from old REQ-002 ("find a cook near them"). How "near" is decided: open (OQ-024). Approved by User (chat, 2026-12-20). |
| REQ-019 | A customer can pause their subscription for a period (for example holidays) by informing the platform before the cutoff. | D-005, D-006, OQ-004 | Customer | Approved | Split from old REQ-003. Same cutoff as REQ-003. Approved by User (chat, 2026-12-20). |
| REQ-020 | A customer can redirect a day's meal to another address (for example another office) by informing the platform before the cutoff. | D-005, D-006, OQ-004 | Customer | Approved | Split from old REQ-003. Same cutoff as REQ-003. Approved by User (chat, 2026-12-20). |
| REQ-021 | A customer's allergies and dietary preferences are visible to the cooks concerned. | D-011, OQ-021 | Cook | Approved | Split from old REQ-004. Responsibility for a wrong meal is open (OQ-021). Approved by User (chat, 2026-12-20). |
| REQ-022 | A cook can set her daily meal capacity. | D-013, OQ-012 | Cook | Approved | Split from old REQ-006. Rule: BR-003. Changing it after menu publication is open (OQ-012). Approved by User (chat, 2026-12-20). |
| REQ-023 | The platform notifies the affected customers when their cook is unavailable and the meal is reassigned. | D-016, OQ-010 | Customer | Approved | Split from old REQ-007. Channel open (OQ-018, OQ-032). Approved by User (chat, 2026-12-20). |
| REQ-024 | A rider can mark a delivery as handed over at office reception when direct delivery is not possible. | D-020, OQ-017 | Rider | Approved | See EC-005. Approved by User (chat, 2026-12-20). |
| REQ-025 | The platform automatically adjusts a customer's advance balance when a meal is skipped, paused or redirected. | D-005, D-009, OQ-023 | Customer, Finance | Approved | How a redirected meal is priced is open (OQ-023). Approved by User (chat, 2026-12-20). |
| REQ-026 | Access to customer and cook information is role-based; authorised operations users can see it. | OQ-025 | Ops | Approved | New from the user's answer; roles and permissions open (OQ-026, OQ-032). Approved by User (chat, 2026-12-20). |
| REQ-027 | The platform keeps these parameters configurable and does not hard-code them: lunch delivery deadline, skip/pause/redirect cutoff, working days, referral reward, payout day and deductions, shared-subscription rules, customer plans and platform charges. | DEC-005 | Ops | Approved | Approved by the user in chat, 2026-12-19 (DEC-005). Who may change them is open (OQ-032). |

## Assumptions (user direction, 2026-12-19)
- No existing pilot system or integration is assumed. Migration of pilot data is a possible later requirement (OQ-029).
- Customers and cooks were not heard directly (OQ-025).

## Out of scope
Not yet stated by the client (OQ-033).

## Non-functional needs
Not discussed in the call. Only the offline rider app (REQ-010) and role-based access (REQ-026) have come up. Scale, availability, privacy, audit and language needs are open (OQ-030, OQ-032).
