# M4 Matching and Allocation: Requirements

Status: Draft · Last updated: 2026-12-21 · Owner of facts: what the module must do and obey

Project items are linked by ID, not copied. Approved items M4 serves: REQ-018, REQ-007, REQ-023, REQ-015, REQ-021, REQ-017, REQ-022, BR-003, BR-004, AC-001, AC-004, AC-005, AC-009, AC-011, AC-014, EC-003, DEC-021, DEC-023. Proposed and held: REQ-014, BR-009, REQ-005.
Every `M4-` item is **Proposed**: it is my wording of an approved item or a consequence of one. Nothing here sets a value.

## Functional requirements
| ID | Requirement | Source | Status | Acceptance |
|---|---|---|---|---|
| M4-FR-01 | For each meal day in M2's meal list, M4 holds an allocation: the cook who will cook it. By default it is the cook the customer subscribed to. No allocation is made on a non-working day. | BR-003, BR-004, DEC-021, DEC-005 | Proposed | AC-M4-01 |
| M4-FR-02 | M4 never allocates a cook more meals for a day than her declared capacity in M3. The check and the allocation are one step, so simultaneous requests cannot together exceed it. | BR-003, AC-001, D-013 | Proposed | AC-001, AC-M4-02 |
| M4-FR-03 | A cook who is not active, is unavailable that day, or has no capacity set receives no allocation. | M3-BR-03, M3-BR-04, EC-003 | Proposed | AC-M4-03 |
| M4-FR-04 | When a customer subscribes, M4 tells M2 whether the chosen cook has room for every working day of the plan, and holds that room until the subscription starts or the hold ends. | REQ-018, BR-003, M2-FR-01 | Proposed (how room is counted and how long a hold lasts: OQ-067) | AC-M4-04 |
| M4-FR-05 | For a customer's location and dietary information, M4 returns the cooks who pass every filter: active, free capacity, can serve the customer's diets, no allergen conflict in her menu, can deliver to the location. "Can deliver" means the area of the customer's address is on the cook's delivery list (M3-FR-19). Until ratings are decided every eligible cook is shown, most free capacity first. | REQ-018, AC-011, DEC-021, DEC-023, DEC-025 | Proposed (working assumption, DEC-025; real areas and final order open: OQ-066, OQ-013) | AC-011, AC-M4-05 |
| M4-FR-06 | When a cook becomes unavailable, suspended or left, M4 finds, for each meal affected, another cook who passes the same filters, and moves the meal to her. Only cooks who accepted replacement meals (M3-FR-18) are used. Among them the order is: best delivery-area match, then most free capacity that day, then fewest replacement meals this month. M4 keeps trying until the latest time to attempt a replacement and moves a meal again if its replacement cook becomes unavailable. | REQ-007, BR-004, EC-003, AC-005, DEC-021, DEC-025 | Proposed (working assumption, DEC-025; the time value open: OQ-065) | AC-005, AC-M4-06, AC-M4-16 |
| M4-FR-07 | When a meal is moved, M4 tells M8 so the customer is notified once, tells the new cook, and shows M5 the new cook for pickup. | REQ-023, AC-005 | Proposed (channel open: OQ-018) | AC-M4-06 |
| M4-FR-08 | If no cook passes the filters, the meal is marked unfulfilled. M4 tells M7 (not charged), M6 (credit and platform-caused cost), M8 (customer notice) and raises an operations alert. | BR-004, BR-014, BR-008, REQ-015, AC-014, DEC-025 | Proposed (working assumption, DEC-025: runs by itself, nobody confirms, operations is alerted; operations acting by hand: OQ-070) | AC-M4-07 |
| M4-FR-09 | When M2 reports a skip, a pause or an approved exception, M4 removes that meal day's allocation and the capacity it held becomes free. A removed meal is never allocated again. | AC-009, BR-002, BR-013 | Proposed | AC-M4-08 |
| M4-FR-10 | M4 gives each cook the meals allocated to her for a day: how many, and each meal's dietary information. Not the customer's phone or address. | REQ-021, AC-004, DEC-019 | Proposed (when the list is final, late changes: OQ-069) | AC-M4-09 |
| M4-FR-11 | M5, M7, M6 and operations read the allocation per day: meal, cook, state, reason. Fields follow the M1 role table. Read-only. | AC-028, BR-016, REQ-016 | Proposed | AC-M4-10 |
| M4-FR-12 | Every allocation decision is recorded: meal day, cook, previous cook, rule used, the values it used, who or what decided, when. The record cannot be altered. | BR-016, BR-011, M1-FR-010 | Proposed | AC-M4-11 |
| M4-FR-13 | M4 reads any configurable value it needs from M1 and hard-codes none. A value that is "not set" is not replaced by a default; operations is alerted. | REQ-027 | Proposed (the values are not yet confirmed parameters: OQ-047) | AC-M4-12 |
| M4-FR-14 | M4 handles the same event twice, or out of order, without changing the result. | M2 and M3 event contracts | Proposed | AC-M4-13 |
| M4-FR-15 | When a cook lowers her capacity below the meals already allocated, M4 cannot keep the excess. Which meals move, and how the customers are told, is open. | BR-003, OQ-012 | Proposed (open: OQ-067) | AC-M4-14 |
| M4-FR-16 | Ratings influence the order of suggestions and allocations, and new cooks also get opportunities. | REQ-014, BR-009, OQ-013 | Held | none yet |
| M4-FR-17 | Operations may allocate a meal to a cook by hand when automatic replacement fails. It never exceeds capacity and is recorded as manual. | D-016 (manual calls in the pilot), OQ-070 | Superseded by M4-FR-25 (DEC-035) | AC-M4-23 |
| M4-FR-18 | Shared subscriptions and more than one meal per subscriber: how each meal counts toward capacity. | REQ-005, OQ-054, OQ-049 | Held | none yet |
| M4-FR-19 | A redirect to an address whose area is not on the cook's list is not refused (AC-010); operations is alerted. Whether it is allowed is the client's to decide. | AC-010, DEC-025, OQ-066 | Proposed (working assumption, DEC-025; allowed or not open: OQ-066) | AC-M4-17 |
| M4-FR-20 | When M6 asks for a replacement for a wrong meal (a customer report with a photo), M4 allocates a replacement by the same rule as a cook who cannot cook: opted-in cooks, delivery area, free capacity, never beyond capacity, then fewest replacement meals; the original cook is not preferred. For an allergy or Jain meal only a cook whose declaration matches is used. M4 answers M6 with the new allocation or "none found". A change after Gate A, from DEC-029. | BR-014, AC-020, D-013, DEC-021, DEC-025, DEC-029 | Proposed (working assumption, DEC-029) | AC-M4-18 |

## Parameters M4 may read from M1 (no value is set)
| Parameter | Used for | Source | Value |
|---|---|---|---|
| Working days | M4-FR-01 | BR-004, DEC-005 | Not set |
| Lunch delivery deadline | the last moment a replacement can still work | REQ-008, OQ-003 | Not set |
| Latest time to attempt a replacement | M4-FR-06 | OQ-065, DEC-025 | Not set; not yet a confirmed parameter (OQ-047) |
| How long room is held for a new subscription | M4-FR-04 | OQ-067 | Not set; not yet a confirmed parameter (OQ-047) |
| List of delivery areas (kept in M1, assigned to cooks through M3) | M4-FR-05, M4-FR-06, M4-FR-19 | OQ-066, DEC-025 | Not set; the real areas are the client's |
| The skip cutoff | when a day's allocation is final | OQ-004, DEC-021 | Not set (owned by M2) |

## Non-functional requirements
| ID | Requirement (measurable where the client gave a number) | Source | Status |
|---|---|---|---|
| M4-NFR-01 | Handles 15 cooks and 2,000 subscribers at launch, and 50 cooks later; no design limit below 50. | REQ-017, DEC-004 | Proposed |
| M4-NFR-02 | A cook is never over capacity, even with simultaneous requests (for example two cooks unavailable at once sharing a few free places). | BR-003, D-013 | Proposed |
| M4-NFR-03 | A replacement is finished in time for lunch. The figure is not known. | BR-004, OQ-003, OQ-065 | Proposed (value open) |
| M4-NFR-04 | Works at the busy moments (before the cutoff and in the morning). The availability figure is not known. | OQ-032 | Proposed (value open) |
| M4-NFR-05 | Any allocation can be explained later from its record. Retention is not decided. | BR-016, OQ-046 | Proposed (value open) |
| M4-NFR-06 | M4 reads only the customer fields it needs (location or area, dietary information) and shows cooks only the dietary information of their own meals. | DEC-019, REQ-026 | Proposed |

## Business rules (module level)
| ID | Rule | Source | Status | Approved by |
|---|---|---|---|---|
| M4-BR-01 | A meal is never allocated to a cook who is not active, is unavailable that day, has no capacity set, or is already at capacity. | BR-003, M3-BR-03, M3-BR-04 | Proposed | |
| M4-BR-02 | Only the cook can raise her capacity (through M3). M4 never raises it, and a replacement never goes beyond it. | BR-003, D-013 | Proposed | |
| M4-BR-03 | A meal is never allocated to a cook who has not declared the customer's recorded diets, or whose menu for that day contains an allergen the customer has recorded. | DEC-021, DEC-023, M3-BR-05 | Proposed (the menu-allergen part is my consequence of the approved diet rule) | |
| M4-BR-04 | If nobody qualifies, the meal is unfulfilled; it is not forced on an ineligible cook. The approved not-charged and credit path applies. | BR-004, BR-003 | Proposed | |
| M4-BR-05 | A meal is replaced only by a cook who has accepted replacement meals, and never beyond her declared capacity. | DEC-025, M3-FR-18, BR-003, D-013 | Proposed (working assumption, DEC-025) | |

## Edge cases (module level)
| ID | Situation | Proposed handling | Source | Status |
|---|---|---|---|---|
| M4-EC-01 | A cook is suspended or leaves in the middle of a month. | Every future meal day of hers is re-allocated; customers are told and choose a new cook (DEC-021). | DEC-021, M3-FR-08 | Proposed |
| M4-EC-02 | Two cooks become unavailable the same day and compete for the same few free places. | Allocation is one step per cook and day, so the places are never given twice. | BR-003 | Proposed |
| M4-EC-03 | The replacement cook then becomes unavailable. | The meal is moved again by the same rules until the latest time to attempt a replacement; that time limit stops the loop, so no count is needed (DEC-025). | EC-003, DEC-025 | Proposed |
| M4-EC-04 | A skip arrives while meals are being re-allocated. | M4 reads the meal day's current state before writing; a skipped meal is never allocated. | AC-009, AC-017 | Proposed |
| M4-EC-05 | An active cook has subscribers but has not set capacity. | Nothing is allocated to her; her meals are replaced and operations is alerted. | M3-BR-03, REQ-015 | Proposed |
| M4-EC-06 | The customer has an allergy and every matching cook is unavailable. | The meal is unfulfilled; it is never given to a mismatching cook. | M4-BR-03, M4-BR-04 | Proposed |
| M4-EC-07 | The only free cook is too far to deliver before lunch. | She is not eligible: the customer's area is not on her list (DEC-025). | AC-011, OQ-066 | Proposed |
| M4-EC-08 | A cook lowers her capacity below the meals allocated. | See M4-FR-15. | OQ-012, OQ-067 | Proposed (open) |
| M4-EC-09 | A meal is added after the cook has started cooking or the rider has picked up. | Late-change handling and notice to the cook are open. | OQ-069 | Open |
| M4-EC-10 | A customer redirects a meal to an address the cook cannot reach. | The redirect is not refused; operations is alerted (M4-FR-19, DEC-025). Whether it is allowed is open. | AC-010, OQ-066 | Proposed (open) |
| M4-EC-11 | A wrong-meal report leads to a replacement meal (AC-020). | Whether it counts against capacity is open. | AC-020, OQ-067 | Open |
| M4-EC-12 | No cook is near a new customer. | The customer sees an empty suggestion list; whether operations is told is not defined. | REQ-018, AC-011 | Proposed (open) |
| M4-EC-13 | A customer has no recorded restriction. | Any cook who passes the other filters is eligible. | DEC-021 | Proposed |

## Handed over to other modules (not specified here)
- **M2:** call the room check and hold when subscribing; send meal-day changes and approved exceptions; the customer's location and dietary data.
- **M3:** capacity, availability, status, diets and menu allergens through the day view and events.
- **M5:** the allocation per day and cook (what to pick up and where); late changes; delivery feasibility rule.
- **M6:** unfulfilled meals and allocation history as evidence for the decision on cause.
- **M7:** unfulfilled meals (not charged); which cook cooked each meal, for payout.
- **M8:** notices to customers and cooks, and operations alerts.

## DEC-035 working assumptions (added 2026-12-21)

Working assumptions from DEC-035 and DEC-037, not approved business rules. Values stay `[parameter]`. M4-FR-25 replaces the Held M4-FR-17 for the manual case.

| ID | Requirement | Source | Status | Acceptance |
|---|---|---|---|---|
| M4-FR-21 | For each working day, the meals allocated to a cook never exceed her declared capacity for that day. This is checked at allocation and when she lowers capacity. Operations sees each working day's total declared capacity against meals expected and is alerted on a shortfall. No meals-per-cook figure is used as a target. | BR-003, REQ-017, OQ-030 | Working assumption (DEC-035) | AC-M4-19 |
| M4-FR-22 | When a customer subscribes, M4 counts the full capacity for each working day of the plan. Room is held for the time `[parameter]` while the customer pays. It counts against capacity while held and is released when the time ends or the payment fails (PaymentFailed from M7). | BR-003, OQ-067 | Working assumption (DEC-035) | AC-M4-20 |
| M4-FR-23 | When a replacement cook is allocated, M4 tells M8 to inform the customer of the day and the new cook. The customer is charged once for that meal day (BR-014). No right to decline is built in the first release; a customer who does not want it contacts operations, who may use the existing BR-013 route. Who absorbs a price difference between cooks is open. | BR-004, BR-014, REQ-023, OQ-068 | Working assumption (DEC-035). The price difference is a project-owner decision. | AC-M4-21 |
| M4-FR-24 | The day's list for a cook is final at the cutoff. Nothing is added after the rider collects. A later meal comes only through an approved exception (BR-013) or a replacement. | BR-003, BR-004, OQ-069 | Working assumption (DEC-035) | AC-M4-22 |
| M4-FR-25 | Operations may assign a replacement by hand when automatic allocation finds nobody. M4 applies every filter of the automatic rule: cook active, available, opted in, within capacity, diet and allergen declaration matching, and not later than the latest replacement time. There is no override. Who assigned, when and why is recorded as manual (M4-FR-12). | OQ-070, BR-003, BR-004, M4-FR-17 | Working assumption (DEC-035) | AC-M4-23 |
