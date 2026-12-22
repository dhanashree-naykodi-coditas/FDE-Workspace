# M3 Cooks and Menus: Decisions

Module-specific design decisions only. Project-wide decisions go to the client `DECISIONS.md`. Nothing here is Approved; the user approves with Gate B.

| ID | Decision | Alternatives | Reason | Status | Approved by / date |
|---|---|---|---|---|---|
| M3-DEC-001 | M3 stores the capacity a cook declares; M4 owns the count of meals allocated and enforces BR-003. | M3 also tracks allocated meals and refuses over-allocation. | One owner per fact: allocation happens in M4, so the count must live there. Cost: M4 depends on reading M3's capacity at allocation time. | Proposed | |
| M3-DEC-002 | A cook's status (invited, active, suspended, left) decides whether she can receive meals; availability decides which days. | Use availability periods only, with a very long period for "left". | Leaving, suspension and a sick day are different events with different follow-ups (notify, contact, choose new cook). Cost: two things to read. | Proposed | |
| M3-DEC-003 | Menus, capacity, prices and declared diets are dated values with history. | Overwrite in place and keep a change log only. | Payouts, disputes and the safety incidents of DEC-021 need what was true at the time (same reasoning as M1-DEC-003). | Proposed | |
| M3-DEC-004 | Customers see a filtered public view of a cook built from the M1 role table (name, menu, ratings). | Customers see the full cook profile. | Least privilege (DEC-019); kitchen address and phone stay hidden. | Proposed | |

Possible later decisions (not proposed now): whether operations may enter data for a cook (OQ-064); whether a published menu may change (OQ-058).
