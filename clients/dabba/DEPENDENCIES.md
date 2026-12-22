# Dabba: Dependencies

Last updated: 2026-12-17. Cross-repository and external dependencies. Contract details live in the owning module's `design.md`; list the contract and its status here.

| Provider | Consumer | Type (API / event / DB / library / external service) | Contract location | Status (Proposed / Approved / Implemented) | Notes |
|---|---|---|---|---|---|
| M1 Platform foundation | M2 to M8, the four apps | Logical operation: CheckAccess | `modules/m1-platform-foundation/design.md` (API contracts) | Proposed | Default deny; read-only. Technology not decided. |
| M1 Platform foundation | M2 to M8 | Logical operation: GetParameter (value in force at a time, or "not set") | same | Proposed | Never returns a default value. |
| M1 Platform foundation | M6, M8 | Logical operation: ListAccountsWithRole | same | Proposed | Lead lookup (BR-016), alert recipients. |
| M1 Platform foundation | M2 | Logical operation: FindCustomerByIdentifier | same | Proposed | Free-trial identity check (BR-007, held). |
| M1 Platform foundation | operations/admin app | Logical operations: AssignRole, RemoveRole, ProposeParameterValue, ApproveParameterValue, CreateAccount, DeactivateAccount, RecordPersonalDataView | same | Proposed | Administrators and second approver per DEC-019; who the administrators are: OQ-032. |
| M2 Customer subscriptions | M4, M5, operations | Logical operation: GetMealList(day) | `modules/m2-customer-subscriptions/design.md` (API contracts) | Proposed | Read-only; fields per M1 role table. |
| M2 Customer subscriptions | M7, M4, M8 | Logical event: MealDayChanged | same | Proposed | At-least-once, de-duplicated by request id and day. |
| M2 Customer subscriptions | M6 | Logical operation: ApplyApprovedException | same | Proposed | Only M6 may call. |
| M7 Payments and finance | M2 | Logical operation: AdvanceConfirmed | same | Proposed | Only M7 may call; idempotent (M7-FR-31). |
| M2 Customer subscriptions | customer app, operations app | Logical operations: CreateSubscription, SubmitSkip, SubmitPause, SubmitRedirect, GetSubscriptionView, UpdateProfile | same | Proposed | Idempotent on a request key; own data only. |
| M3 Cooks and menus | M4, M2, M5, M7 | Logical operation: GetCookDayView(cook, day) | `modules/m3-cooks-and-menus/design.md` (API contracts) | Proposed | Read-only; status, availability, capacity, menu entry, price, diets, rating; fields per M1 role table. |
| M3 Cooks and menus | customer app | Logical operation: GetCookPublicView | same | Proposed | Name, published menu, ratings; no phone or exact kitchen address (DEC-019). |
| M3 Cooks and menus | M4, M8, M2 | Logical events: CookAvailabilityChanged, CookStatusChanged, MenuPublished (M8 only; M2 reads the menu on demand) | same | Proposed | At-least-once, de-duplicated by change id. |
| M3 Cooks and menus | cook app, operations app | Logical operations: PublishMenu, SetCapacity, SetPrice, MarkUnavailable, DeclareDiets, SetCookStatus | same | Proposed | Own data only; operations acting for a cook is held (OQ-064). |
| M4 Matching and allocation | customer app (through M2) | Logical operation: SuggestCooks | `modules/m4-matching-and-allocation/design.md` (API contracts) | Proposed | Read-only; filters: active, free capacity, diet, menu allergen, delivery area (working assumption, DEC-025; real areas open, OQ-066). |
| M3 Cooks and menus | M4 | Added to GetCookDayView by DEC-025: accepts replacement meals (yes or no) and delivery areas | `modules/m3-cooks-and-menus/design.md` | Proposed | Set by the cook (opt-in) and by operations (areas). The list of areas is configuration in M1. |
| M4 Matching and allocation | M2 | Logical operations: ReserveCookRoom, ReleaseCookRoom | same | Proposed | Idempotent on a request key; hold length open (OQ-067). |
| M4 Matching and allocation | cook app | Logical operation: GetCookDayAllocation | same | Proposed | Own meals only; dietary information, no customer phone or address (DEC-019). |
| M4 Matching and allocation | M5, M7, M6, operations | Logical operation: GetAllocation(day) | same | Proposed | Read-only; fields per M1 role table. |
| M4 Matching and allocation | M8, M5, M7 | Logical event: MealReassigned | same | Proposed | At-least-once, de-duplicated. |
| M4 Matching and allocation | M7, M6, M8 | Logical event: MealUnfulfilled | same | Proposed | Not charged (M7), credit (M6), customer notice and operations alert (M8). |
| M2 and M3 | M4 | M4 consumes GetMealList, MealDayChanged, GetCookDayView, CookAvailabilityChanged, CookStatusChanged | M2 and M3 designs | Proposed | M4 re-reads current state before every write. |
| M5 Delivery | rider app | Logical operations: GetMyTasks, MarkPickedUp, MarkDelivered, MarkNotDelivered, RecordBoxEvent | `modules/m5-delivery/design.md` (API contracts) | Proposed | Idempotent on an action key made on the phone; assigned rider only; no allergies or payment data (DEC-019). |
| M5 Delivery | cook app | Logical operation: MarkMealReady | same | Proposed | Own meals only; the mark is evidence (BR-017). |
| M5 Delivery | operations app | Logical operation: AssignRider | same | Proposed | Method open (OQ-071). |
| M5 Delivery | M6, M7, operations | Logical operation: GetDeliveryRecord | same | Proposed | Read-only; fields per M1 role table. |
| M5 Delivery | M7, M6 | Logical events: MealDelivered, MealNotDelivered | same | Proposed | At-least-once, de-duplicated. A reception handover counts as received unless M7 decides otherwise (M5-BR-03). |
| M5 Delivery | M8, M6 | Logical events: DeliveryAtRisk, DeliveryLate | same | Proposed | Operations alert through M8; late flag to M6. |
| M2, M3 and M4 | M5 | M5 consumes GetMealList, MealDayChanged, cook kitchen details, GetAllocation, MealReassigned, MealUnfulfilled | M2, M3 and M4 designs | Proposed | M5 re-reads current state before every write. |
| M6 Operations | M2 | Logical operation: ApplyApprovedException (exception approved by operations) | same | Proposed | Only M6 may call; idempotent. |
| M6 Operations | M7 | Logical instructions (names not set): credit, charge, held deduction and its release, cook payment, with the case link | same | Proposed | M6 decides remedy and bearer; M7 holds money (M6-DEC-005). M7 not specified yet. |
| M6 Operations | M8 | Logical notices: alerts to operations, remedy and decision notices to customer, cook and rider | same | Proposed | M8 not specified yet. |
| M6 Operations | M4, M5 | Logical notice: exception approved, so the cook and rider are not sent | same | Proposed | Effect on an allocated or picked-up meal is open (OQ-082). |
| M6 Operations | M4 | Logical operation: RequestReplacementAllocation (name not set), answered with the new allocation or "none found" | M4 design | Proposed | Uses M4's replacement rule (DEC-025); a change after M4 Gate A (DEC-029). |
| M4 Matching and allocation | M5 | Logical event: ReplacementAllocated, creating an urgent replacement task | M5 design | Proposed | A change after M5 Gate A (DEC-029). |
| M1, M4, M5 | M6 | M6 consumes CheckAccess, GetLeadUsers, GetParameter; allocation history, MealUnfulfilled; GetDeliveryRecord, DeliveryLate, DeliveryAtRisk, MealNotDelivered | same | Proposed | Read-only except events. |
| M7 Payments and finance | M2 | Logical operation: AdvanceConfirmed | M7 design | Proposed | Only M7 may call; idempotent. |
| M7 Payments and finance | M6, M2 | Logical operations (names not set): ApplyNotCharged, ApplyCredit, ApplyException, RecordCostBearer, HoldDeduction, ReleaseDeduction | M7 design | Proposed | M6 decides remedy and bearer and sends no amount; M7 computes and applies once by action key (M7-DEC-002, working assumption, DEC-031). |
| M7 Payments and finance | customer, cook, finance | Logical operations: GetBalance, GetEntries, GetCookEarnings, RunWeeklyPayout, CloseMonth, GetMonthView | M7 design | Proposed | Role-checked by M1; finance role open (OQ-031). |
| M1, M2, M3, M4, M5 | M7 | M7 consumes CheckAccess, GetParameter; MealDayChanged; GetCookDayView (price); MealUnfulfilled, MealReassigned; MealDelivered, MealNotDelivered, GetDeliveryRecord | same | Proposed | Read-only except events. |
| M7 Payments and finance | external payment provider | Collection of the advance and payout transfer; card details are never stored by the platform (DEC-031) | not decided | Open | Provider, methods and fees not decided (OQ-088). |
| M7 Payments and finance | M2 | Logical event: PaymentProblem (subscription) | M7 design | Proposed | Working assumption, DEC-031; received by M2 under M2-FR-27 (added at the Gate B review, 2026-12-22). |
| M1 to M7 | M8 | Logical operation: RequestNotice (type, audience, data, priority, action key), answered accepted or duplicate | M8 design | Proposed | Only modules may call; M8 never decides whether to notify (M8-DEC-001). |
| M8 Notifications | M1 | Logical operation: SendVerificationCode | M8 design | Proposed | Short life; not stored or logged in clear (M8-DEC-006). |
| M1 Platform foundation | M8 | Logical operation: GetContactDetails (account: phone, email, language) | M1 design | Proposed (working assumption, DEC-033) | Added to M1 (M1-FR-016); only M8 may call; a change after M1 Gate A. |
| M8 Notifications | external channel or provider | Sending push notifications and text messages and reporting a result | not decided | Open | Kinds of channel are a working assumption (DEC-033); the provider, budget and numbers are open (OQ-093). |

## Implementation order constraints
- M1 contracts (above) must be final before M2 and M3 are specified in detail or built; every module depends on M1 (`requirements/candidate-modules.md`).
- M2 needs the M1 contracts and, for payment, allocation, exceptions and notices, the contracts of M7, M4, M6 and M8, which are not specified yet.
- No module can be built before the project architecture stage decides technology and repositories (T-M1-000).

## DEC-035 additions (2026-12-21)
Working assumptions, not approved rules. Each adds no new module; it uses or extends a contract that already exists.
- **M1 to every module:** the new parameters of `modules/m1-platform-foundation/requirements.md` (M1-FR-020), the several roles per person (M1-FR-017) and the effective-date rule for a changed value (M1-FR-018).
- **M7 to M4:** M4-FR-22 releases a held room when a payment fails or the hold time ends, so M4 needs the payment result from M7.
- **M4 to M8:** M4-FR-23 asks M8 to tell the customer of a replacement (the contract of M4-FR-07 is reused).
- **M5 to M6 to M8:** M5-FR-23 sends late and early-warning events to M6, which owns alert state; M8 only delivers (M8-BR-03).
- **M3 to M4:** M3-FR-20 weekday capacity and M3-FR-21 unavailability feed M4's existing capacity and replacement events.
- **M6 to M7 and M2:** M6-FR-20 exception approval is told to M2 (day skipped by exception) and M7 (not charged, cook paid `[parameter]`), as in M6-FR-10.
- **M5 to M7:** M5-FR-24 delivery record is read by M7 and finance only; no rider pay contract exists in the first release (OQ-038).

## DEC-035 fixes (2026-12-21)
- **M1 offers CheckSeparation** to M6, M7 and the parameter flow (M1-FR-017; a change after M1 Gate A).
- **M1-FR-021** is the one event-delivery rule for every module (at least once, unique key, receiver de-duplicates). It applies to PaymentConfirmed, PaymentFailed, PaymentReversed, DeliveryLate, EarlyWarning, DeliveryFailed, CapacityShortfall, CapacityReduced, DietChangeNeedsReview and ParameterNotSet.
- **M7 offers GetCreditTotals** to M6 (M7-FR-27).
- **M7 to M4:** PaymentConfirmed, PaymentFailed and PaymentReversed are now in the M7 design (M7-FR-26).

## Architecture stage (2026-12-21)
The project-level technology and shape are proposed in `architecture/` (not approved). When approved they resolve the prerequisite tasks T-M1-000 to T-M8-000. External parties proposed: a payment provider (M7), text and push providers (M8, M1), an email provider (M7 finance), file storage (M5, M6, M2). No module dependency changed.

## DEC-044 additions (2026-12-22)
- M7 reads the cook's food-safety number from M3 (new read on GetCookPublicView, M3-FR-26 to M7-FR-29).
- M1 asks M8 for a breach notice (M1-FR-023 to M8-FR-21); M8 sends it as an essential notice.
- M7's held settlement of contested amounts waits for M6's final case result (M7-FR-30).

## Gate B review additions (2026-12-22)
- M2 calls M4 SuggestCooks and ReserveCookRoom or ReleaseCookRoom on subscribe (M2-FR-28); M2 and M7 ask M8 for the notices M8's catalogue lists (M2-FR-29, M7-FR-32); M7 sends PaymentProblem and AdvanceConfirmed to M2 (M7-FR-31).
