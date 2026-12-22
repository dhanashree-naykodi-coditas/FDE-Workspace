# M3 Cooks and Menus: Technical Design

Status: Draft · Last updated: 2026-12-21 · Owner of facts: how it is built

**Logical design only.** No technology, platform, repository or database product is decided. All content is `Proposed`. Operations of M4, M5, M7 and M8 named below are not final until those modules are specified.

## Architecture summary
M3 is the owner of what a cook declares. Four logical parts:

```
 Cook app / operations app / customer app
              |
   [Cook data handling] --asks--> M1 (access, values)
        |            \
   [Cook profile    [Change record]
    and status]
   [Menu, capacity, price, availability, diets]  (dated values)
        |
   [Cook-and-day view] (read-only) --> M4, M2, M5, M7
   events: CookAvailabilityChanged, CookStatusChanged --> M4, M8, M2; MenuPublished --> M8
```

## Components and responsibilities
| Component | Repo | Responsibility |
|---|---|---|
| Cook profile and status | not decided | Profile linked to the M1 account; status and its history (M3-FR-01, 08). |
| Menu, capacity, price, availability, diets | not decided | Dated values with history (M3-FR-02 to 06). |
| Cook-and-day view | not decided | Read-only combined view for one cook and one day (M3-FR-09), and the customer-facing public view (M3-FR-07). |
| Change record | not decided | Append-only record of every change (M3-FR-10). |
| Events out | not decided | One notice per change to M4, M8, M2 (proposed). |

## Data / database changes
Logical entities (checked against `checklists/database.md`). Fields beyond those the client stated are "to confirm".

| Entity | Fields | Rules |
|---|---|---|
| Cook profile | account id (M1); display name; kitchen area and pickup details, including her pickup window (set by operations with the cook, DEC-027; shared with M5); status; status history; accepts replacement meals (yes or no, DEC-025); delivery areas, assigned by operations (DEC-025); onboarding record (checked by, checked at, kind of check; DEC-023); reason for each status change | Phone, address and bank details are personal; bank details belong to M7. |
| Weekly menu | cook; week; per-day entry: name, description, allergens (shared fixed list), diet tags, optional photo (DEC-023); published at; version | One current version per cook and week; earlier versions kept. |
| Capacity | cook; value; effective from; set by; set at | Dated; the value in force on a day is the latest start date not after that day. No value = "not set". |
| Price | cook; amount; currency (to confirm, OQ-047); effective from; set by; set at | Dated and never overwritten (same approach as M1-DEC-003). |
| Availability period | cook; from day; to day; set by (cook or operations); set at | Overlapping periods merge in the view. |
| Declared diets | cook; list of diets and allergen exclusions (format: OQ-062); declared at | History kept. |
| Rating (held) | cook; rating data (OQ-013) | Not designed. |
| Change record | what; cook; old; new; who; when | Append-only. |

Design points:
- **Time:** moments in a universal standard, read in the business time zone stated in M1 (OQ-047). "A day" is a business day.
- **Money:** prices are amounts with an explicit currency; M3 does no calculation.
- **Capacity versus allocation:** M3 stores the declared figure only. The count of meals allocated to her for a day belongs to M4 (`M3-DEC-001`).
- **Deletion:** no hard deletion of cooks, menus, prices or records until retention is decided (OQ-032, OQ-046).
- **Volume:** 15 to 50 cooks and weekly menus is tiny; no special storage is proposed.

## API contracts
Logical operations. Technology-neutral; to be listed in `DEPENDENCIES.md`. All Proposed.

| Operation | Input | Result | Callers | Errors and notes |
|---|---|---|---|---|
| PublishMenu | cook; week; entries | saved | cook app; operations (on behalf, held) | Own data only. Active cooks only. Idempotent per cook and week and version. |
| SetCapacity | cook; value; effective from | saved | cook app; operations (held) | Active cooks only. Refused or accepted when below allocated meals: not defined (OQ-059). |
| SetPrice | cook; amount; effective from | saved | cook app | Active cooks only. No limit (D-017). |
| MarkUnavailable | cook; from; to | saved; events sent | cook app; operations (held) | Idempotent. |
| DeclareDiets | cook; diets | saved | cook app | Held until format and approval (OQ-062). |
| ApproveMenuChange | cook; week; change; reason | new version saved; urgent notice event if an allergen or diet tag changed | operations (authorised) | Needed only after the change deadline (M3-FR-15); recorded with the reason. |
| RecordCookCheck | cook; kind of check | recorded | operations (authorised) | Required before status active (M3-FR-14). |
| SetCookStatus | cook; status; reason | saved; events sent | operations | Suspend: any authorised operations user. Reinstate or remove: operations lead or administrator. Reason required; refused for other roles (DEC-023). |
| GetCookDayView | cook; day | status, availability, capacity, menu entry, price, diets, rating | M4, M2, M5, M7 | Read-only; fields per M1 role table; "not set" is returned as such. |
| GetCookPublicView | cook | name, published menu, allergens, diet tags, area (ratings only after the ratings decision, M3-FR-23) | customer app | No phone or exact kitchen address. |
| Event CookAvailabilityChanged / CookStatusChanged | cook; period or status | delivered once | to M4, M8, M2 | At-least-once with receiver-side de-duplication on change id (proposed). |
| Event MenuPublished | cook; week | delivered once | to M8 (M2 reads the current menu on demand through GetCookPublicView, so it needs no event) | Whether subscribers are notified: not defined. |

## Key flows
- **Cook marks unavailable:** app → MarkUnavailable → M1 CheckAccess → save → change record → events to M4 (replace) and M8 (notify customers).
- **Suspend a cook:** operations → SetCookStatus → record → events; M4 reads her as unavailable for every day.
- **Allocation read:** M4 → GetCookDayView → capacity, availability, diets, status → M4 allocates within capacity (BR-003).
- **Failure:** if M1 cannot answer, the change is refused ("cannot process now"); reads return no data rather than stale data. If an event fails it is retried; M4 must not rely on a missed event and re-reads the day view before allocating.

## Security and privacy notes
Findings: `review.md` (`M3-F-*`). Summary:
- Cooks change only their own data; operations acting for a cook is held and would be recorded as such (OQ-064).
- Customers get only the public view; kitchen address and phone stay hidden (DEC-019).
- Diet declarations affect customer safety: they are recorded with time and history, and a wrong claim is handled as a safety incident (DEC-021, OQ-039).
- Cook bank details are never held in M3.

## Decisions and alternatives
`decisions.md` (`M3-DEC-001` to `M3-DEC-004`). Project-wide decisions stay in `DECISIONS.md`.

## DEC-035 design additions (2026-12-21)

Logical design only; no technology, repository or name is decided. All items are Proposed working assumptions (DEC-035, DEC-036, DEC-037), not approved rules. Values stay `[parameter]` and are read from M1. Requirements, acceptance criteria and tests are in the sections of the same name in the other module files.

| Requirement | Logical design (entities, operations, events, rules) | Security and privacy | Open point |
|---|---|---|---|
| M3-FR-20 | CapacityByWeekday holds cook, weekday, capacity and effective-from. A change after the deadline `[parameter]` needs operations approval. A reduction below allocated meals sends CapacityReduced to M4 (M4-FR-15) and an alert to M6. | Only the cook or operations changes it. | Deadline value. |
| M3-FR-21 | UnavailabilityReport holds cook, dates, reason, reported_by (cook or operations) and notice length. It raises the existing CookUnavailable event to M4. Operations has a list of repeated cases. | Reason text is shown to operations only. | Notice value. |
| M3-FR-22 | A price keeps its start date. The earliest allowed start is computed against the next plan period. Customers' periods begin on different dates, so the rule is not final. GetCookDayView still returns the price in force that day (DEC-031). | Price changes are recorded. | The meaning of "next plan period" (X-1, M3-F-015). |
| M3-FR-23 | GetCookPublicView returns name, published menu, allergens, diet tags and area. Ratings are not returned until the ratings decision. | No phone and no exact kitchen address. | Ratings (OQ-013). |
| M3-FR-24 | Menu, capacity, price and unavailability records get an entered_by field (cook or operations user). | Entries by operations are recorded with the user. | None. |
| M3-FR-25 | ReadyMark holds meal, cook, marked_at (system time), and method (single or group). The time cannot be edited. MealReady goes to M5 and M6. No group operation exists in the first release. | Times are evidence (BR-017) and are append-only. | Cook load (M3-F-016, OQ-025). |

Events in the DEC-035 additions follow the platform rule M1-FR-021 (at least once, unique event key, de-duplicated by the receiver). No module restates it.

## DEC-044 design additions (2026-12-22)

| Requirement | Logical design | Security and privacy | Open point |
|---|---|---|---|
| M3-FR-26 | Cook profile gains a registration number and a state (valid, invalid). Activation checks the number. GetCookPublicView returns it. M7 reads it for receipts. | The number is business data shown publicly; no extra personal data. | The rules on who needs which type of registration (OQ-105, adviser). |
