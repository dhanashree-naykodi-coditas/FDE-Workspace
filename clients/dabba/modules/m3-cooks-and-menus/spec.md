# M3 Cooks and Menus: Specification

Status: Draft · Last updated: 2026-12-21 · Owner of facts: expected behaviour and acceptance

All content is `Proposed`. Open points carry their OQ. Project criteria AC-001, AC-005, AC-015 and AC-016 apply and are not repeated here.

## Overview
A cook tells the platform what she can do: which dishes in which week, how many meals a day, at what price, on which days she cannot cook, and which diets she can serve. M3 keeps that, with history, and gives a filtered view to customers and a full read-only view to the modules that allocate, sell, deliver and pay.

## Actors
- Cook (own data only; M1 role table).
- Operations user (all cook information; may set status; acting for a cook is held, OQ-064).
- Customer (public view of a cook only).
- Other modules: M1 (access, values), M4, M2, M5, M7, M8.

## Workflows
### W1 Onboard a cook (DEC-023)
1. Trigger: operations invites a cook (cook accounts are invite-only, DEC-019).
2. Steps: the cook accepts and sets up her profile (name, kitchen area, pickup details, the diets she can serve, her capacity). Operations checks her (a call or a visit), and M3 records who did it, when and the kind of check. Operations then sets her active. Vetting criteria and any food-safety registration are the client's to define (OQ-057); bank details go to M7.
3. Outcome: an active cook with a profile.

### W2 Publish the weekly menu
1. Trigger: an active cook publishes her menu for a week.
2. Steps: M3 saves it as her menu for that week (AC-015), with the time published; customers see it as part of her public view; M8 may notify subscribers (not defined).
3. Outcome: a published menu for each working day of the week.
4. Content and rules (DEC-023): one entry per working day with the meal's name, a short description, allergens from the shared fixed list, diet tags and an optional photo. The menu must be published by the publication deadline (M1); if not, operations is alerted and customers see "menu not yet published" (M3-FR-17). Before the change deadline the cook may edit it; after that only an authorised operations user may approve a change, with a reason (M3-FR-15). A change that adds or alters an allergen or diet tag sends an urgent notice (M8) to customers with a recorded restriction who have that day's meal, and operations may approve an exception for them (M3-FR-16, BR-013). Every version is kept.
5. Open: the allergen list, the deadline values, whether all subscribers are told of every new menu (OQ-058).

### W3 Declare capacity
1. Trigger: the cook sets the number of meals she can cook per day (REQ-022).
2. Steps: M3 saves it with its start date. M4 reads it when allocating and never allocates more (BR-003, AC-001).
3. Outcome: a declared capacity; with none set, nothing is allocated (M3-BR-03).
4. Open: different capacity by weekday, a change deadline, lowering below meals already allocated (OQ-059, OQ-012).

### W4 Set a price
1. Trigger: the cook sets or changes her meal price (BR-006).
2. Steps: M3 saves the price as she entered it with a start date; the earlier price is kept (AC-016). Dabba does not limit or approve it (D-017).
3. Outcome: the price in force on a meal's day is what applies (M3-BR-02).
4. Open: whether the price is per meal or per menu, when a change starts, effect on customers who already paid, relation to the customer price (OQ-061, OQ-034).

### W5 Mark unavailable
1. Trigger: the cook cannot cook on a day or period (sick, gas finished, festival; D-016).
2. Steps: M3 saves the period and tells M4 (find a replacement, REQ-007) and M8 (notify customers, REQ-023). The change is recorded.
3. Outcome: M4 covers the meals; AC-005 applies.
4. Open: how early she must say it, how she says it if she cannot use the app, consequences for repeats (OQ-060, OQ-064).

### W6 Declare diets she can serve
1. Trigger: the cook states the diets and allergen exclusions she can serve.
2. Steps: M3 saves them with the time. M4 suggests only matching cooks to a customer with a recorded dietary restriction (M3-BR-05).
3. Outcome: a cook without a matching declaration is not suggested to such a customer.
4. Format (working assumption, DEC-023): a fixed list extended by operations plus an optional free-text note, shared with menus and customer profiles (M3-BR-06); checked at onboarding; renewed when her kitchen or menu changes and when operations asks. M3-FR-06 is approved as a requirement. Open: the list, the renewal interval, the cross-contamination wording (OQ-062).

### W7 Read a cook (other modules and customers)
1. Trigger: M4, M2, M5, M7 or a customer asks about a cook.
2. Steps: M1 CheckAccess decides what the caller may see. A customer gets the public view (name, published menu, ratings). Operations sees all. M4 and M2 get the cook-and-day view. M5 gets pickup details (not defined here).
3. Outcome: each caller sees only what its role allows.

### W8 Suspend or end a cook
1. Trigger: any authorised operations user suspends her at once; the operations lead or an administrator reinstates or removes her; a reason is recorded each time (DEC-023; repeat incidents: DEC-021, OQ-039).
2. Steps: from that moment she is unavailable for every day (M3-BR-04). M4 covers her meals, M8 and operations tell the customers, who pick a new cook (DEC-021). The change is recorded.
3. Alternative: a suspended cook can read her own data but not change it (M3-EC-10).

## Behaviour rules
M3-BR-01 to M3-BR-05 (`requirements.md`); BR-003, BR-006 at project level. Values come only from M1.

## States and transitions
Cook status:
| From | Event | To | Conditions |
|---|---|---|---|
| (new) | Operations invites a cook | Invited | Account created by an authorised person (M1) |
| Invited | Checked and approved by operations | Active | Check recorded (who, when, kind); criteria are the client's (OQ-057) |
| Active | Suspended by operations | Suspended | Authorised operations user |
| Suspended | Reinstated | Active | By the operations lead or an administrator, with a reason (DEC-023); conditions open (OQ-057) |
| Active / Suspended | Ended | Left | Cook leaves or account deactivated (M1) |

Weekly menu: Draft → Published for a week; later change not defined (OQ-058).
Availability period: Marked → Over when its end day passes.

## Acceptance criteria
Module-level. Project criteria are not repeated.

| AC id | Criterion (Given / When / Then) | Covers |
|---|---|---|
| AC-M3-01 | Given an active cook, When an authorised operations user sets her status to suspended or left, Then from that moment M4 reads her as unavailable for every day, she can no longer publish or change data, and the change is recorded. | M3-FR-01, M3-FR-08, M3-BR-04, M3-EC-10 |
| AC-M3-02 | Given a cook has published a menu for a week, When a customer views her, Then the published menu is shown; for a week with no published menu none is shown; and the earlier menus stay readable. | M3-FR-02, M3-FR-07 |
| AC-M3-03 | Given a cook has set capacity N from a start date, When M4 reads her day view, Then it gets N for days from that date; given no capacity is set, Then it gets "not set" and nothing is allocated to her. | M3-FR-03, M3-BR-03 |
| AC-M3-04 | Given a cook sets price P1 until a date and P2 from that date, When a module asks for the price on a day before the date, Then it gets P1; on or after, P2. | M3-FR-04, M3-BR-02 |
| AC-M3-05 | Given a cook marks a day unavailable, When it is saved, Then M4 and M8 are each told once, the day shows as unavailable in her day view, and the change is recorded with who and when. | M3-FR-05 |
| AC-M3-06 | Given another cook, a customer or a rider, When they try to change a cook's menu, capacity, price, availability or diets, Then it is refused; only that cook (and, if allowed, operations for her, OQ-064) can change them. | M3-FR-01, M3-FR-12 |
| AC-M3-07 | Given a cook has declared diets, When M4 reads her day view, Then it includes the declared diets; and given she has declared none, Then she is not suggested to a customer with a recorded dietary restriction (M3-FR-06 approved, DEC-023; the list and renewal interval are open, OQ-062). | M3-FR-06, M3-BR-05 |
| AC-M3-08 | Given a customer views a cook, When the profile is shown, Then it holds name, published menu, allergens, diet tags and area (ratings only after the ratings decision, M3-FR-23) and not her phone or exact kitchen address; and given an authorised operations user views her, Then all cook information is shown. | M3-FR-07, DEC-019 |
| AC-M3-09 | Given M4 asks for the view of a cook for a day, When M1 allows it, Then it returns status, availability, capacity, menu entry, price, declared diets and rating; and no module can edit these through the view. | M3-FR-09 |
| AC-M3-10 | Given any change to status, menu, capacity, price, availability or diets, When it is saved, Then a record shows who, what, when, old and new value, and it cannot be edited or deleted. | M3-FR-10, M3-NFR-05 |
| AC-M3-11 | Given a value M3 needs (for example a deadline) is changed in M1, When M3 next uses it after the start date, Then the new value applies with no change to M3; and given it is "not set", Then M3 supplies no default. | M3-FR-11 |
| AC-M3-12 | Given an invited cook, When operations records a check (who, when, kind) and sets her active, Then her status is active and she can publish and set capacity, price and availability; before that she cannot; and a status of active cannot be set without a recorded check. | M3-FR-14 |
| AC-M3-13 | Given a published menu, When the cook edits it before the change deadline, Then the new version is saved; after the deadline, Then her edit is refused and only an authorised operations user can approve a change, with a reason; and every version stays readable. | M3-FR-15 |
| AC-M3-14 | Given a change adds or alters an allergen or diet tag for a day, When it is saved, Then an urgent notice is sent through M8 to each customer with a recorded restriction who has that day's meal, and operations can approve an exception for them (BR-013). | M3-FR-16 |
| AC-M3-15 | Given a cook has not published by the publication deadline, When the deadline passes, Then operations is alerted, customers see "menu not yet published", and nothing is removed. | M3-FR-17, M3-EC-07 |
| AC-M3-16 | Given an active cook, When any authorised operations user suspends her, Then it takes effect at once with a recorded reason; given a suspended or left cook, When anyone other than the operations lead or an administrator tries to reinstate or remove her, Then it is refused. | M3-FR-08 |
| AC-M3-17 | Given an active cook, When she sets "accepts replacement meals" to yes or no, Then it is saved with the time and recorded; M4 reads it through the cook-and-day view; and no one else (a customer, a rider, another cook) can change it. | M3-FR-18 |
| AC-M3-18 | Given an authorised operations user assigns delivery areas to a cook, When it is saved, Then M4 reads the list through the cook-and-day view, the change is recorded, and a cook cannot assign areas to herself. | M3-FR-19 |

## Not covered yet
- Vetting criteria and food-safety registration, reinstatement details, the final payout (OQ-057); the allergen list, deadline values, who is told of every menu (OQ-058); diet list and renewal interval (OQ-062); capacity details (OQ-059, OQ-012, OQ-030); availability notice (OQ-060); price timing (OQ-061, OQ-034); diet declaration format (OQ-062); profile content (OQ-063); acting for a cook (OQ-064).
- Ratings (held, OQ-013); AC for M3-FR-12 to 14.
- All parameter values (unset).

## DEC-035 working assumptions: acceptance criteria (added 2026-12-21)

| ID | Criterion | Covers |
|---|---|---|
| AC-M3-19 | Given a weekday capacity, When the cook lowers it below allocated meals after the deadline, Then M4 moves the excess and operations is alerted; a change after the deadline needs operations approval. | M3-FR-20 |
| AC-M3-20 | Given a cook who reports she cannot cook, When the notice is shorter than `[parameter]`, Then operations is alerted; the case is added to her repeat-case list. | M3-FR-21 |
| AC-M3-21 | Given a cook who changes her price, When the start date is earlier than the next plan period, Then it is refused or moved to the next period; a paid customer is charged the price of her own period. | M3-FR-22 |
| AC-M3-22 | Given a customer viewing a cook, Then she sees name, published menu, allergens, diet tags and area, and not the phone, exact address or, until decided, ratings. | M3-FR-23 |
| AC-M3-23 | Given an operations user entering a menu or capacity for a cook, Then it is recorded as entered by operations, with who and when. | M3-FR-24 |
| AC-M3-24 | Given a cook with several meals, When she marks one, Then only that meal gets a ready time; there is no control that marks all; a mark cannot be given an earlier time. | M3-FR-25 |

## DEC-044 acceptance criteria (added 2026-12-22)

| ID | Criterion | Covers |
|---|---|---|
| AC-M3-25 | Given a cook without a recorded food-safety number, When operations tries to activate her, Then it is refused; given an active cook whose number is marked invalid, Then she is unavailable until it is corrected; the number appears on her public profile. | M3-FR-26 |
