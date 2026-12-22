# Spike status (2026-12-22)

| Spike | State | Note |
|---|---|---|
| S-5 capacity guard | **Done, pass** | `s5-capacity-guard.md` |
| S-1 offline queue | **Logic done, pass; device part deferred (DEC-042)** | `s1-offline-queue-logic.md`; the device part needs the S-2 app and a phone |
| S-2 React Native fit | **Skipped (DEC-042)** | Fit is checked in the first M3 and M5 build tasks instead |
| S-4 sign-in service | **Deferred (DEC-046): local sign-in used** | Needs a test account at a managed identity service. Creating an account needs your approval and a decision on which service to test. |
| S-3 | **Plan prepared (DEC-045); deferred by DEC-046 (no real provider in scope)** | `s3-payment-gateway-plan.md`; needs approval for test accounts and for sending the questions |
| S-6, D-1, S-4 | Deferred by DEC-046 (production scope). Desk comparison done (DEC-043); test runs and accounts not approved | `architecture/provider-research.md` |
