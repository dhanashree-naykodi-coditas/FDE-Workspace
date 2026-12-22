# Dabba: Spike Plan

Status: **Proposed plan**, nothing run · Last updated: 2026-12-21 · Owner of facts: what each spike must prove, how, in what order, and what it decides.
Source: `architecture/review.md` section 4 (S-1 to S-6) and the four product choices still open after DEC-040 (hosting provider, payment gateway, message providers, identity service).

## What a spike is here
A short, throwaway experiment that answers one question with evidence, so a product or design choice can be recorded. The result is a one-page note in `architecture/spikes/` and a proposed decision. Spike code is **thrown away**: it is not a module, goes into no product repository, and is not reused unless you decide so later.
**Running a spike needs your approval**, because it needs code, test accounts and possibly a test-mode account with a provider (fixed rule 5 and the confirm-first rule). Nothing starts from this plan alone.

## Rules for every spike
- One question, a written pass rule before starting, a time box. The pass rule uses the requirement it protects. Where a limit is needed it stays `[parameter]` and is set with you before the run, never invented.
- Test mode and test data only. No real customer or cook data, no live money, no real card or bank numbers.
- Record: what was done, the result, the evidence, the proposed decision, and what the spike could not show.
- A failed spike is a result: it changes the recommendation, not the requirement.

## Inputs needed first
| Input | Needed by | Status |
|---|---|---|
| **Country and legal entity** (to shortlist gateways and text providers, and for sender rules) | S-3, S-6, hosting choice D-1 | Not stated (OQ-101 assumes none). **A genuine blocker for S-3, S-6 and D-1 only.** |
| The phones available for the test (any Android phone, and any iPhone if available) | S-1, S-2 | Needed, no client data involved (OQ-100) |
| A test-mode account at each shortlisted gateway or provider | S-3, S-4, S-6 | Created by you or with your approval |
| A hosting account for a test environment | D-1, S-5 | Not needed for S-5 (a local database is enough) |

## The spikes

### S-2: Cross-platform tool fits the three apps (React Native, DEC-040)
- **Question:** Can one React Native codebase deliver what the customer, cook and rider apps need?
- **Protects:** REQ-001, DEC-027, DEC-033, M3-FR-25, M5-FR-21.
- **Method:** Build one small app with three role-based entry screens that: receives a push message, stores data on the phone, takes and queues a photo, shows a status that changes ("saved on phone", "received"), and uses the phone's clock and server time.
- **Pass:** All four work on the test Android phone and, if available, an iPhone, with no native code written by hand beyond configuration.
- **If it fails:** Re-open TD-02 (the other options) and TD-03.
- **Effort:** Low to Medium. **Order:** 1 (S-1 builds on it).

### S-1: Offline action queue (rider and cook)
- **Question:** Does the queue send reliably in the background, with photos, after losing and regaining the network?
- **Protects:** D-022, OQ-016, DEC-027, M1-FR-021, M5-FR-21, M3-FR-25.
- **Method:** Using the S-2 app and a throwaway server that applies each event key once: record a sequence of actions in airplane mode, in a basement or lift, and with the app closed or the phone locked; restore the network; compare the server state with the actions.
- **Pass:** Every action is applied exactly once and in order, the rider sees the three statuses correctly, photos arrive after their action, and a repeat of the same key changes nothing. A time and battery limit, if wanted, is a `[parameter]` agreed first.
- **If it fails:** The offline design (overview 6) is changed, for example sending only when the app is open, and the requirement DEC-027 is re-checked with you.
- **Effort:** Medium. **Order:** 2.

### S-5: Capacity guard under simultaneous requests
- **Question:** Does the guarded update in one transaction stop a cook from exceeding her capacity when two requests arrive together?
- **Protects:** BR-003, M4-FR-21, M4-FR-22, DB-1.
- **Method:** A local relational database with a cook-day load table, the guarded update and a check constraint; fire many simultaneous reservations against one place.
- **Pass:** Never more reservations than capacity, and the failed ones get a clear refusal.
- **If it fails:** Use an explicit lock per (cook, date) or serialised handling for that operation.
- **Effort:** Low. **Order:** 2, in parallel with S-1. Needs no account.

### S-4: Sign-in service
- **Question:** Does a managed identity service support phone-code sign-in, invitation-only cook and rider accounts, and a second step for operations, with roles kept in M1?
- **Protects:** DEC-019, M1-FR-002, M1-FR-017.
- **Method:** Create a test tenant, configure one account of each kind, and walk each sign-in. Check that roles stay outside the service and that a code request limit exists.
- **Pass:** All three account types work as DEC-019 says; sessions end when idle; no personal data is needed beyond phone and email.
- **If it fails:** Thin sign-in in M1 on the text provider (TD-08, option A), which makes S-6 more important.
- **Effort:** Low to Medium. **Order:** 3.

### S-3: Payment gateway and payouts
- **Question:** Does the shortlisted gateway collect the advance, reverse a payment, and pay cooks weekly in test mode, with a reconciliation file?
- **Protects:** DEC-031, BR-005, BR-011, M7-FR-22, M7-FR-23.
- **Method:** For each gateway on a short list (2 or 3, after the country is known): test-mode payment, failure, reversal; a payout to a test account; the reconciliation report; check that no card data reaches the platform; read fees and payout rules.
- **Pass:** Every flow works; the report can be matched entry by entry; a payout failure is visible and retryable.
- **If it fails or lacks payouts:** The bank-channel fallback (TD-06, B), or a stopgap of manual transfers from a payout file (C) for the first weeks.
- **Effort:** Medium. **Order:** 4. **Needs:** the country and test accounts.

### S-6: Message delivery (text, push, email)
- **Question:** Do urgent notices and sign-in codes arrive in time at lunch hours, and what are the sender rules?
- **Protects:** DEC-033, M8-NFR-02, M8-NFR-04, M8-FR-09 code delivery.
- **Method:** Send test codes and urgent notices by text and push to test phones across lunch hours and in poor coverage; record delivery reports and delays; read the sender-registration steps and costs of each provider.
- **Pass:** Delivery reports arrive for each channel; the time to deliver is recorded and shown to you; the limit that counts as "in time" is a `[parameter]` set with you.
- **If it fails:** Another provider or an added channel (TD-07 option B is only considered then).
- **Effort:** Medium. **Order:** 4. **Needs:** the country and test accounts.

### D-1: Hosting provider (a comparison, not an experiment)
- **Question:** Which provider and region for managed services?
- **Method:** A one-page comparison of 2 or 3 providers against TD-05's needs (managed database with point-in-time recovery, managed container or app service, private file storage, secret store, a region near the users), with relative effort and a relative cost view, from the providers' own published terms.
- **Decides:** the hosting provider, then the devops plan.
- **Effort:** Low. **Order:** 4. **Needs:** the country, and any account or budget limit you state.

## Run status (2026-12-22)
See `architecture/spikes/status.md`: S-5 done (pass), S-1 logic done (pass), S-2 skipped (DEC-042), S-4 blocked on an install and on a test account, S-3, S-6 and D-1 not approved.

## Order and dependencies
1. **S-2** tool fit.
2. **S-1** and **S-5** in parallel (S-1 uses the S-2 app; S-5 is independent).
3. **S-4** sign-in.
4. **S-3**, **S-6** and **D-1** once the country is known.
Total effort is a few days for steps 1 to 3 and a few more for step 4, depending on the providers. No figure is promised.

## What each result unblocks
| Result | Records | Unblocks |
|---|---|---|
| S-2, S-1, S-5 pass | TD-02 and the offline and capacity designs confirmed | Module Gate B reviews of M3, M4, M5 on the technical side |
| S-4 | Identity service or thin sign-in | M1 Gate B |
| S-3 | Payment gateway and payout rail (TD-06) | M7 Gate B |
| S-6 | Message providers (TD-07) | M8 Gate B and M1 sign-in codes |
| D-1 | Hosting provider (TD-05) | Devops plan, environments |
When the four open product choices are recorded, the prerequisite tasks T-M1-000 to T-M8-000 can be unblocked, and Gate B reviews can start.

## Approval needed
1. Approve running the spikes as throwaway work outside any product repository, with test-mode accounts only.
2. Tell me the country and legal entity (or a decision to use a default shortlist). Without it S-3, S-6 and D-1 cannot start; S-2, S-1, S-5 and S-4 can.
