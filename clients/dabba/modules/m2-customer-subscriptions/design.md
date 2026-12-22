# M2 Customer Subscriptions: Technical Design

Status: Draft · Last updated: 2026-12-21 · Owner of facts: how it is built

**Logical design only.** No technology, platform, repository or database product is decided (OQ-022; project architecture stage not started). All content is `Proposed`. Operations of M1, M4, M6, M7 and M8 named below are not final until those modules are specified.

## Architecture summary
M2 is the owner of the customer's intent. Four logical parts:

```
 Customer app / operations app
          |
   [Request handling] --reads--> M1 (cutoff, access, accounts)
          |
   [Meal days] <---- [Subscriptions and customer profile]
      |      \
      |       +--> events: MealDayChanged -> M7 (balance), M4 (allocation), M8 (notices)
      +--> meal list (read-only) -> M4, M5
 M6 --ApplyApprovedException--> [Meal days]
```

## Components and responsibilities
| Component | Repo | Responsibility |
|---|---|---|
| Subscriptions and customer profile | not decided | Subscription, its state, links to customer and cook; addresses; allergies and preferences (M2-FR-01, 02). |
| Request handling | not decided | Receives skip, pause, redirect; stamps time; reads the cutoff; decides; records (M2-FR-03 to 08). |
| Meal days | not decided | One record per subscription and working day with its state and the address for that day (M2-BR-02, M2-BR-04). |
| Meal list | not decided | Read-only view of meal days for one day (M2-FR-10). |
| Events out | not decided | One notice per changed meal day to M7, M4, M8 (M2-FR-11). |

## Data / database changes
Logical entities (checked against `checklists/database.md`). Fields beyond those the client stated are marked "to confirm".

| Entity | Fields | Rules |
|---|---|---|
| Customer profile | account id (from M1); addresses (label, text, area to confirm); allergies and preferences (format: OQ-053); changed at | Owned by M2; personal and health-related data (M2-NFR-05). History of changes kept. |
| Subscription | id; customer; one cook (from M3) per plan period; plan (from M1 parameter); period start and end (one month from the start date, DEC-021); state (awaiting advance, active, ended) | State changes only as in the spec. Payment is M7's data; M2 holds only the confirmation reference. |
| Meal day | subscription; date; state (scheduled, skipped, paused, redirected, skipped by exception); address for the day; last change reference | Unique per subscription and date. Locked after the cutoff except by approved exception (M2-BR-04). |
| Request | id; type; subscription; days; received at; cutoff used; outcome (accepted, not accepted: cutoff passed, refused: reason); entered by (customer or operations user, OQ-056) | Append-only (M2-NFR-04). Same request key twice gives one record (M2-EC-02). |
| Trial and referral (held) | customer identity reference; start; state; referrer | Not designed until OQ-007, OQ-008, OQ-055 are answered. |
| Shared subscription (held) | subscription; members; payer | Not designed until OQ-054 is answered. |

Design points:
- **Time:** moments stored in a universal standard and read in the business time zone stated in M1 (OQ-047). The cutoff is a clock time on an earlier day (DEC-021): the cutoff for a meal day is "time T on the day N days before" (T and N set in M1; calendar or working day open, OQ-048). The computation is isolated in one place so the open part does not change the rest.
- **Cutoff per cook:** one global value for now, as in M1-DEC-004; a per-cook value (OQ-004) would be added through M1's scope field.
- **Money:** M2 stores no amounts. Charging and adjustment are M7's.
- **Deletion:** no hard deletion of requests or meal days until retention is decided (OQ-032, OQ-046).
- **Volume:** about 2,000 subscribers and one meal day per working day each is small; no special storage is proposed.

## API contracts
Logical operations. Technology-neutral; to be listed in `DEPENDENCIES.md`. All Proposed.

| Operation | Input | Result | Callers | Errors and notes |
|---|---|---|---|---|
| CreateSubscription | customer; plan; cook | subscription awaiting advance | customer app | Access via M1 CheckAccess; own account only. Plan and cook rules: OQ-049, OQ-050. |
| AdvanceConfirmed | subscription; payment reference | subscription active | M7 | Idempotent. Only M7 may call. |
| SubmitSkip / SubmitPause / SubmitRedirect | subscription; day(s); address (redirect); request key | per-day outcome: accepted, not accepted (cutoff passed), refused (reason) | customer app; operations app on behalf of a customer (OQ-056) | Idempotent on the request key (M2-EC-02). Never returns a default when a value is unset; returns "cannot process now" (M2-EC-08). |
| GetMealList | day | list of meals with cook, address, dietary information | M4, M5, operations | Read-only. Visibility per M1 role table; the list carries only the fields the caller may see. |
| ApplyApprovedException | subscription; day; approval reference | meal day skipped by exception | M6 | Only M6 may call. Idempotent. Refused if the day is already delivered (M5 state): behaviour not defined. |
| GetSubscriptionView | customer | subscription, state, upcoming meal days, cutoff per day | customer app | Own data only (AC-M1-04). |
| UpdateProfile | addresses, allergies, preferences | saved | customer app | Own data only. |
| Event MealDayChanged | subscription; day; new state; request id | delivered once | to M7, M4, M8 | At-least-once delivery with receiver-side de-duplication on request id and day (proposed). |

## Key flows
- **Skip:** app → SubmitSkip → M1 CheckAccess → stamp time → M1 GetParameter(cutoff) → compare → save request and meal day → event to M7, M4, M8 → outcome to the app.
- **Late request:** same up to the compare → "not accepted: cutoff passed" recorded → app shows that the meal will be delivered and the exception route (W5).
- **Exception:** M6 decision → ApplyApprovedException → meal day updated → event to M7 (not charged), M4 (remove from allocation).
- **Failure:** if M1 cannot answer, the request is refused with "cannot process now" and nothing is decided or recorded as accepted; the customer may retry. If the event to M7 fails, it is retried; a meal day is not shown as adjusted until M7 has it (reconciliation, BR-011).

## Security and privacy notes
Findings: `review.md` (`M2-F-*`). Summary:
- Customers see only their own subscription (AC-M1-04); operations access and views follow M1 (DEC-019); allergy data is health-related (`M2-F-012`).
- A request on behalf of a customer by operations must be recorded as such (OQ-056) to prevent misuse of the cutoff.
- Time of receipt must come from the platform, not the device (M2-NFR-02) to prevent cutoff cheating.
- No personal data in event payloads beyond ids; receivers fetch what they may see.

## Decisions and alternatives
`decisions.md` (`M2-DEC-001` to `M2-DEC-004`). Project-wide decisions stay in `DECISIONS.md`.

## DEC-035 design additions (2026-12-21)

Logical design only; no technology, repository or name is decided. All items are Proposed working assumptions (DEC-035, DEC-036, DEC-037), not approved rules. Values stay `[parameter]` and are read from M1. Requirements, acceptance criteria and tests are in the sections of the same name in the other module files.

| Requirement | Logical design (entities, operations, events, rules) | Security and privacy | Open point |
|---|---|---|---|
| M2-FR-19 | The Pause entity checks its length against the longest-pause parameter. Operations ExtendPause and EndPause work only before the day's cutoff. A balance change goes to M7 as in REQ-025. | Customers change only their own pause. | Whether paused days extend the plan end date (OQ-035, M2-F-021). |
| M2-FR-20 | A redirect takes a start day, an end day and an address. Each day is checked against its own cutoff. A day whose address area is not on the cook's list is accepted and an event goes to M4 (M4-FR-19). | Address changes are recorded. | Any fee (OQ-052). |
| M2-FR-21 | The customer preference holds fixed-list item ids plus a note. The effective day is the next meal day whose cutoff has not passed. A change touching an allocated meal sends DietChangeNeedsReview to M6. | Allergy data is visible only as DEC-019 allows. | The fixed list is shared with M3. |
| M2-FR-22 | A Subscription has a payer account and Member rows (member, diet, may-act flag). Skip, pause and redirect check that the caller is the payer or a member she named. | Members see only their own diet. | How capacity counts shared meals (M4-FR-18 Held). |
| M2-FR-23 | A Trial record is keyed by the verified phone and email identity, one per identity (BR-007). Trial meal days can be skipped. A referral reward is a held entity. | Identity data is kept as M1 allows. | Trial length and referral details (OQ-055). |
| M2-FR-24 | Skip, pause and redirect carry entered_by, the customer's message time and a message reference. The cutoff check uses the message time. | Each operations entry is recorded (M1-FR-014). | How the time is proved (M2-F-019). |
| M2-FR-25 | The report screen calls M6 CreateReport with up to `[parameter]` photos. M2 holds no case. | Photos are sent to M6 only. | Photo retention (M5-F-018, M1). |
| M2-FR-26 | Subscribing computes the first meal day with the same cutoff function as skip, pause and redirect, and tells the customer when the start date moves. | None. | Cutoff form (OQ-048). |

Events in the DEC-035 additions follow the platform rule M1-FR-021 (at least once, unique event key, de-duplicated by the receiver). No module restates it.

## Added at the Gate B review (2026-12-22)

| Requirement | Logical design | Security and privacy | Open point |
|---|---|---|---|
| M2-FR-27 | Subscription gains a payment-problem flag set by the PaymentProblem event from M7 and cleared by AdvanceConfirmed; meal-day creation checks it and the paid period; GetSubscriptionView returns it. Only M7 may send the event; the receiver de-duplicates by event key (M1-FR-021). | The customer sees the fact, not the payment details. | The wording of the customer message is M8's (OQ-095). |
| M2-FR-28 | CreateSubscription calls M4 SuggestCooks (read-only) and then ReserveCookRoom with the request key; the subscription stays "awaiting advance" holding the key; AdvanceConfirmed starts it; a missing payment, a cancellation or a hold timeout calls ReleaseCookRoom. | No extra personal data to M4 beyond the diets the rule chain needs. | Hold length (OQ-067, M4). |
| M2-FR-29 | After each accepted or refused request and each exception outcome, M2 calls M8 RequestNotice (type, the customer, data, normal priority, action key = request id and day). | M8 gets only what the notice needs. | Wording and channel (OQ-095). |
