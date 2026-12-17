# API Design and Review

- [ ] Each endpoint/operation traces to a requirement; consumers are named.
- [ ] Naming and structure are consistent; resources and actions are clear.
- [ ] Request and response schemas defined with types, required fields, limits and examples.
- [ ] Errors: consistent format, meaningful codes, no internal details leaked.
- [ ] Authentication and authorisation defined per operation.
- [ ] Idempotency for operations that must not run twice (payments, bookings, orders).
- [ ] Pagination, filtering and sorting for lists; rate limits where relevant.
- [ ] Versioning and backward-compatibility rules; breaking changes flagged.
- [ ] Behaviour for slow/offline clients: retries, timeouts, conflict handling, sync.
- [ ] Contract agreed with consumer repos BEFORE implementation; recorded in `DEPENDENCIES.md`.
- [ ] Contract tests or mocks exist so consumers can build in parallel.
