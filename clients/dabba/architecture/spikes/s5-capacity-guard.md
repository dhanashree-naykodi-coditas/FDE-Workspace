# Spike S-5: capacity guard under simultaneous requests

Run: 2026-12-22 · Approval: DEC-041 · Result: **Pass** · Proposed decision (not recorded): use the guarded single-statement update with a check constraint for the capacity rule (BR-003, M4-FR-21, M4-FR-22).

**Question:** does one guarded update in one transaction stop a cook exceeding capacity when many requests arrive together?

**Setup (throwaway):** a separate local PostgreSQL 17 server started from the installed program files in a scratch folder on its own port, with no credentials and no link to the existing server; stopped and deleted afterwards. Test data only: one cook, one day, capacity 10 (a test value, not a business value). 40 clients, each a separate database session, released at the same instant by an advisory lock so the requests overlapped.

| Variant | Method | Replies "granted" | Final count | Result |
|---|---|---|---|---|
| A (control) | one update that reads the count inside its own set clause | 40 | 1 | Wrong: 40 customers told yes, only 1 counted (lost updates) |
| D (control) | read the count, then a separate write | 40 | 1 | Wrong, same reason |
| B | guarded update: increase only where count is below capacity, return a row if it worked | 10 | 10 | Pass: exactly the capacity; the other 30 got no row (a clear refusal) |
| C | B plus a check constraint on the table | 10 | 10 | Pass; the constraint never fired and is a safety net |

**Shows:** the guarded update is correct under the default isolation level, and the control variants show the test would have caught a wrong approach.
**Does not show:** behaviour on a managed database service, with a connection pool, with the room hold and its expiry, or at a higher client count; one hot row only. These are covered when the module is built (T-M4-020).
**Proposed for the design:** keep the guarded update in M4-FR-21 and M4-FR-22, add the check constraint, and write the refusal as the normal "no room" result. DB-1 is considered mitigated at design level.
