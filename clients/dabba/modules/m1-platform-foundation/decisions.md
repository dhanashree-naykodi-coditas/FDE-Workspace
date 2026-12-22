# M1 Platform Foundation: Decisions

Module-specific design decisions only. Project-wide decisions go to the client `DECISIONS.md`. Nothing here is Approved; the user approves with Gate B.

| ID | Decision | Alternatives | Reason | Status | Approved by / date |
|---|---|---|---|---|---|
| M1-DEC-001 | Use a small fixed list of roles (customer, cook, rider, operations user, operations lead; finance if confirmed). The permissions of each role are written in the spec. | Roles that operations can create and edit themselves. | With about three operations users (D-030) and four apps, custom roles add screens, risk of mistakes and testing effort for no stated need. The list can grow by a requirements change. | Proposed | |
| M1-DEC-002 | One shared access decision that every module and app asks, default deny. | Each module checks permissions itself. | The rule in AC-007 is written and tested once; no module can forget it. Cost: every module depends on M1. | Proposed | |
| M1-DEC-003 | Parameter values are dated and never overwritten; the value in force is chosen by the time asked. | Overwrite the value in place and keep only a change log. | BR-012, BR-014 and BR-016 are decided against the cutoff, deadline and credit in force at the time, and month-end reconciliation (BR-011) must be explainable. Cost: slightly more data. | Proposed | |
| M1-DEC-004 | Keep one global value per parameter for now, with a scope field left empty. | Per-cook or per-area values from the start. | The client has not said any parameter differs per cook or area (OQ-004 is open). Building scope now would be a guess. | Proposed | |

Possible later decision (not proposed now): whether a change to a money-relevant parameter needs a second person to approve it (OQ-032).
