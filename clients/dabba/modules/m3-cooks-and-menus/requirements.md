# M3 Cooks and Menus: Requirements

Status: Draft · Last updated: 2026-12-21 · Owner of facts: what the module must do and obey

Project items are linked by ID, not copied. Approved items M3 serves: REQ-006, REQ-022, REQ-001, REQ-017, REQ-007 (trigger), REQ-021, BR-003, BR-006, AC-001, AC-005, AC-015, AC-016, EC-003. Proposed and held: REQ-014, BR-009.
Every `M3-` item is **Proposed**: it is my wording of an approved item or a consequence of one. Nothing here sets a value.

## Functional requirements
| ID | Requirement | Source | Status | Acceptance |
|---|---|---|---|---|
| M3-FR-01 | Each cook has a profile linked to her M1 account, with a status: invited, active, suspended or left. Only active cooks can receive meals. | REQ-001, DEC-019, DEC-023, M1-F-016 | Proposed (working assumption, DEC-023; vetting criteria, reinstatement, final payout open: OQ-057) | AC-M3-01 |
| M3-FR-02 | A cook can publish a menu for a week. Each working day has one entry: the meal's name, a short description, allergens chosen from a fixed list, diet tags, and an optional photo. Customers see the published menu, with allergens and diet tags, before subscribing. | REQ-006, D-013, DEC-021, DEC-023 | Proposed (working assumption, DEC-023; allergen list and deadline values open: OQ-058) | AC-015, AC-M3-02 |
| M3-FR-03 | A cook can set her daily meal capacity. M3 holds the figure; M4 must never allocate more than it. | REQ-022, BR-003, D-013 | Proposed (weekday differences, deadline, lowering below allocated open: OQ-059, OQ-012) | AC-001, AC-M3-03 |
| M3-FR-04 | A cook can set and change her own meal price. Each price has a start date; earlier prices stay readable. | BR-006, D-017 | Proposed (timing, relation to customer price open: OQ-061, OQ-034) | AC-016, AC-M3-04 |
| M3-FR-05 | A cook can mark herself unavailable for a day or a period. M3 tells M4 (to find a replacement) and M8 (to notify). | D-016, REQ-007, EC-003 | Proposed (notice rule open: OQ-060) | AC-005, AC-M3-05 |
| M3-FR-06 | A cook can declare which diets and allergen exclusions she can serve (for example Jain). M4 uses this to suggest only matching cooks to a customer with a recorded dietary restriction. | DEC-021 (R-039-3), REQ-004, REQ-021 | Approved as a requirement (DEC-023, User, chat, 2026-12-21); format is a working assumption (fixed list plus note); list and renewal interval open: OQ-062 | AC-M3-07 |
| M3-FR-07 | A customer sees a cook's public profile: name, published menu, ratings. Not her phone or exact kitchen address. Operations sees all cook information. | DEC-019, REQ-026 | Proposed (profile content open: OQ-063). Narrowed by M3-FR-23 (DEC-035): ratings are not shown until the ratings decision is made | AC-M3-08 |
| M3-FR-08 | Any authorised operations user can suspend a cook at once. Reinstating or removing her is done by the operations lead or an administrator. Every status change records a reason. A suspended or left cook is treated as unavailable for every day, so M4 covers her meals and operations contacts the customers. | DEC-021 (cook leaves), REQ-007, DEC-019, DEC-023 | Proposed (working assumption, DEC-023; reinstatement details and final payout open: OQ-057) | AC-M3-01, AC-M3-16 |
| M3-FR-09 | Other modules read cook data through a read-only view per cook and day: status, availability, capacity, menu entry, price, declared diets, whether she accepts replacement meals, her delivery areas, rating. | REQ-018, REQ-007, BR-003 | Proposed | AC-M3-09 |
| M3-FR-10 | Every change to status, menu, capacity, price, availability and diets is recorded: who, what, when, old value, new value. The record cannot be altered. | BR-011, BR-016, M1-FR-010 | Proposed | AC-M3-10 |
| M3-FR-11 | M3 reads any configurable value it needs (such as a menu or capacity deadline) from M1 and hard-codes none. | REQ-027 | Proposed (the parameters are not yet confirmed: OQ-047) | AC-M3-11 |
| M3-FR-12 | Operations may enter a menu, capacity, price or availability for a cook who cannot use the app. Each such entry is recorded as made on her behalf. | D-003 (inference), OQ-064 | Held (OQ-064) | none yet |
| M3-FR-13 | Ratings: ratings influence order allocation and new cooks also get opportunities. M3 will hold the ratings. | REQ-014, BR-009, OQ-013 | Held | none yet |
| M3-FR-14 | Cook onboarding: operations invites a cook; she sets up her profile (name, kitchen area, pickup details, diets she can serve, capacity); operations checks her (a call or a visit), records who did it and when, and then sets her active. Vetting criteria and any food-safety registration are the client's to define; M3 records that the check was done. | M1-F-016, DEC-019, DEC-023, OQ-057 | Proposed (working assumption, DEC-023; criteria open: OQ-057) | AC-M3-12 |
| M3-FR-15 | A cook may edit her published menu before the change deadline. After it, only an authorised operations user may approve a change, with a reason. Every version is kept. | DEC-023, REQ-006 | Proposed (working assumption, DEC-023; deadline value open: OQ-058) | AC-M3-13 |
| M3-FR-16 | A change that adds or alters an allergen or a diet tag for a day sends an urgent notice (through M8) to customers with a recorded restriction who have that day's meal. Operations may approve an exception for them (BR-013). | DEC-023, DEC-021, BR-013 | Proposed (working assumption, DEC-023; who else is notified open: OQ-058) | AC-M3-14 |
| M3-FR-17 | If a cook has not published her menu by the publication deadline, operations is alerted and customers see "menu not yet published". Nothing is removed automatically. | DEC-023, REQ-015 | Proposed (working assumption, DEC-023) | AC-M3-15 |
| M3-FR-18 | A cook can state once, in her profile, that she accepts replacement meals up to her declared capacity (yes or no). M4 uses only cooks who said yes when it replaces a meal. She is told when a meal is added; there is no per-meal accept step. | DEC-025, D-013, BR-003 | Approved as a requirement (DEC-025, User, chat, 2026-12-21); the way she is told depends on M8 and open items OQ-065, OQ-069 | AC-M3-17 |
| M3-FR-19 | A cook has a list of delivery areas she serves, assigned by operations. M4 uses it to decide whether she can deliver to an address. The list of areas is configuration kept in M1. | DEC-025, REQ-018, AC-011 | Approved as a requirement (DEC-025, User, chat, 2026-12-21); the real areas and who keeps them are open (OQ-066) | AC-M3-18 |

## Parameters M3 may read from M1 (no value is set)
| Parameter | Used for | Source | Value |
|---|---|---|---|
| Menu publication deadline | M3-FR-02, M3-FR-17 | OQ-058, DEC-023 | Not set; not yet a confirmed parameter (OQ-047) |
| Menu change deadline | M3-FR-15 | OQ-058, DEC-023 | Not set; not yet a confirmed parameter (OQ-047) |
| Capacity change deadline | M3-FR-03 | OQ-012, OQ-059 | Not set; not yet a confirmed parameter (OQ-047) |
| Notice a cook must give before being unavailable | M3-FR-05 | OQ-060 | Not set; not yet a confirmed parameter (OQ-047) |

## Non-functional requirements
| ID | Requirement (measurable where the client gave a number) | Source | Status |
|---|---|---|---|
| M3-NFR-01 | Handles 15 cooks at launch and 50 later; no design limit below 50. | REQ-017, DEC-004 | Proposed |
| M3-NFR-02 | The cook app is simple enough for a cook who is not used to apps. Not measurable until the client describes the cooks and their phones (OQ-064). | D-003 (inference), REQ-001 | Proposed (value open) |
| M3-NFR-03 | A cook's phone, address and bank details are personal data, shown only as the M1 role table allows; kitchen address is not shown to customers. | DEC-019, M1-NFR-04 | Proposed |
| M3-NFR-04 | Capacity, status and availability are readable by M4 whenever meals are allocated, including the time around the cooks' early shopping (D-006). The availability figure is not set (OQ-032). | D-006, OQ-032 | Proposed (value open) |
| M3-NFR-05 | Records of changes are kept so a dispute or payout can be explained with what was true then. Retention not set. | BR-011, OQ-032 | Proposed (value open) |

## Business rules
| ID | Rule | Source | Status | Confirmed by |
|---|---|---|---|---|
| BR-003 (project) | The platform never allocates a cook more meals than her declared daily capacity. M3 holds the figure; M4 enforces. | D-013, OQ-012 | Approved | User (chat, 2026-12-20) |
| BR-006 (project) | Cooks set their own meal prices. | D-017 | Approved | User (chat, 2026-12-20) |
| BR-009 (project) | Ratings influence order allocation, and new cooks also get opportunities. | D-028, OQ-013 | Proposed (held) | |
| BR-005, BR-017 (project) | Payouts (M7); the "ready" mark (M5, recorded in the cook app). Not M3. | | Approved | User (chat, 2026-12-20) |
| M3-BR-01 | Capacity is the cook's own figure. M3 stores it as she gives it and does not change it on her behalf, except an operations entry on her behalf if allowed (OQ-064). | D-013 | Proposed | |
| M3-BR-02 | The price in force on the day of a meal is the price that applies to that meal. Dabba does not limit or approve cook prices (D-017). | BR-006, D-017, BR-011 | Proposed | |
| M3-BR-03 | A cook with no capacity set has no capacity: nothing is allocated to her. M3 supplies no default capacity, price or menu. | BR-003, DEC-005 | Proposed | |
| M3-BR-04 | A cook who is suspended or left is unavailable for every day from the moment the status changes. | DEC-021, REQ-007 | Proposed | |
| M3-BR-05 | A cook is suggested to a customer with a recorded dietary restriction only if she has declared that diet. | DEC-021 (R-039-3), DEC-023 | Approved | User (chat, 2026-12-21) |
| M3-BR-06 | Menu allergens and diet tags, cook diet declarations and customer dietary profiles use one shared fixed list, extended by operations. | DEC-023, OQ-053, OQ-062 | Proposed (working assumption, DEC-023) | |

## Edge cases
| ID | Situation | Expected behaviour | Source | Status |
|---|---|---|---|---|
| EC-003 (project) | A cook cannot cook (sick, gas finished, festival). | The system finds another available cook and notifies customers (M4, M8). | D-016 | Approved |
| M3-EC-01 | A cook lowers her capacity below the meals already allocated for a day. | Not defined (OQ-012, OQ-059). | OQ-012 | Open |
| M3-EC-02 | A cook changes a menu after publishing it, when customers (some with allergies) already expect it. | Before the change deadline she may edit; after it only operations approves, with a reason; an allergen or diet change gives an urgent notice and the exception route (M3-FR-15, M3-FR-16). Deadline value open (OQ-058). | REQ-006, OQ-039, DEC-023 | Proposed |
| M3-EC-03 | A cook declares a capacity far above what is plausible for a home kitchen (the launch ratio is about 130 meals per cook per day, OQ-030). | Not defined; no limit is set. | OQ-030 | Open |
| M3-EC-04 | A cook marks herself unavailable after meals are allocated, or at the last minute. | The day goes to M4 for replacement (REQ-007). Notice rule and consequence for repeats: not defined (OQ-060). | EC-003 | Open |
| M3-EC-05 | A cook changes her price while customers have already paid in advance. | Not defined (OQ-061, OQ-034). The new price applies from its start date (M3-BR-02). | BR-006 | Open |
| M3-EC-06 | A cook declares a diet she cannot reliably serve and a customer gets a wrong meal. | An allergy or Jain wrong meal is an urgent safety incident (DEC-021); consequences for the cook: OQ-039. | DEC-021 | Proposed (open) |
| M3-EC-07 | A cook has active subscribers but no published menu for a week. | Operations is alerted and customers see "menu not yet published" (M3-FR-17). | REQ-006, REQ-015, DEC-023 | Proposed |
| M3-EC-08 | A cook has no capacity set. | Nothing is allocated to her (M3-BR-03). | BR-003 | Proposed |
| M3-EC-09 | A cook leaves for good or her account is deactivated (M1). | Unavailable for all days (M3-BR-04); M4 covers; operations contacts customers; the customer picks a new cook (DEC-021). | DEC-021, M1-EC-07 | Proposed |
| M3-EC-10 | A cook's status is suspended and she tries to publish or change data. | Refused except for reading her own data. | M3-FR-01 | Proposed |

## Out of scope / parked
- Allocation, suggestion, replacement choice (M4); payouts (M7); delivery and the "ready" mark (M5); compensation (M6); messages (M8); accounts (M1).
- Recruitment and vetting criteria (OQ-057); ratings (held); cook-side languages and platforms (OQ-022); what the first launch excludes (OQ-033).

## DEC-035 working assumptions (added 2026-12-21)

Working assumptions from DEC-035 and DEC-037, not approved business rules. Values stay `[parameter]`.

| ID | Requirement | Source | Status | Acceptance |
|---|---|---|---|---|
| M3-FR-20 | A cook's capacity may differ by weekday. A change has a deadline of `[parameter]`. If she lowers it below the meals already allocated, M4 moves the excess (M4-FR-15) and operations is alerted. | BR-003, REQ-022, OQ-059 | Working assumption (DEC-035) | AC-M3-19 |
| M3-FR-21 | A cook reports that she cannot cook in her app, or operations enters it for her. A notice period of `[parameter]` applies. Repeated cases are listed for operations to review. | BR-004, REQ-007, OQ-060 | Working assumption (DEC-035) | AC-M3-20 |
| M3-FR-22 | A price a cook sets starts on a date that is not earlier than the next plan period. A customer who already paid keeps the price of her period. Prices are read by day as in DEC-031. | BR-006, OQ-061, DEC-031 | Proposed new business rule, working assumption (DEC-035) | AC-M3-21 |
| M3-FR-23 | A customer sees a cook's name, published menu with allergens and diet tags, and kitchen area. She never sees her phone or exact kitchen address. Ratings are not shown until the ratings decision is made. | REQ-026, OQ-063, OQ-013 | Working assumption (DEC-035). Ratings visibility is a project-owner decision. | AC-M3-22 |
| M3-FR-24 | Operations can enter or change a cook's menu, capacity, price or unavailability for her. Each entry is recorded as made by operations. | OQ-064, DEC-023 | Working assumption (DEC-035) | AC-M3-23 |
| M3-FR-25 | The cook marks each meal ready on its own, and each mark keeps its own time (BR-017). The app offers no "mark all" in the first release. If a group mark is added later, every meal is chosen one by one, the record keeps the method, and a mark is never backdated. | BR-017, OQ-077, M5-BR-04 | Working assumption (DEC-035) | AC-M3-24 |

## DEC-044 working assumptions (added 2026-12-22)

| ID | Requirement | Source | Status | Acceptance |
|---|---|---|---|---|
| M3-FR-26 | At onboarding the operations user records the cook's food-safety registration or licence number (FSSAI). A cook cannot be activated without it. The number is shown on her public profile (M3-FR-23) and is read by M7 for receipts (M7-FR-29). A number that is removed or marked invalid makes her unavailable until it is corrected. | P-1, OQ-105, OQ-057, M3-FR-01 | Working assumption (DEC-044); not legal advice, to be checked by an adviser | AC-M3-25 |
