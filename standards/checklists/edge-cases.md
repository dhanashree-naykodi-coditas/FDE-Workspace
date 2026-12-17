# Business-Rule and Edge-Case Review

Walk each requirement through these lenses. Record findings as `EC-` items (status `Proposed` unless the stakeholder raised them).
- [ ] **Empty / zero / maximum:** none, one, many, limit reached.
- [ ] **Timing:** too early, too late, at the cutoff, overlapping actions, time zones, holidays.
- [ ] **Concurrency:** two users or systems acting at once; duplicate submissions; retries.
- [ ] **Failure:** dependency down, partial success, no network, timeout; what is the recovery?
- [ ] **Cancellation / reversal:** undo, refund, correction, who bears the cost.
- [ ] **Abuse / fraud:** repeated use of one-time offers, fake accounts, collusion.
- [ ] **Roles / permissions:** wrong person attempts the action; delegation; shared accounts.
- [ ] **Data quality:** missing, duplicate, stale, inconsistent data; migration of existing data.
- [ ] **Money:** rounding, partial payments, advance/balance, reconciliation, audit trail.
- [ ] **Disputes:** conflicting claims between parties; evidence needed; who decides.
- [ ] **Change over time:** rules that differ by date, region or customer group; versioned rules.
- [ ] Each edge case has an expected behaviour, or is logged as an open question.
