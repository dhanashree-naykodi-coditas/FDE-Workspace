# M2 Customer Subscriptions: Decisions

Module-specific design decisions only. Project-wide decisions go to the client `DECISIONS.md`. Nothing here is Approved; the user approves with Gate B.

| ID | Decision | Alternatives | Reason | Status | Approved by / date |
|---|---|---|---|---|---|
| M2-DEC-001 | Model the customer's intent as one record per subscription and working day (the "meal day"); requests change meal days. | Store only requests and compute the state when asked. | The meal list, balance adjustment and disputes all ask "what was the state of this day"; one record per day answers it directly and keeps M4, M5 and M7 simple. Cost: records are created in advance for the plan's working days. | Proposed | |
| M2-DEC-002 | Judge each request once, at the time the platform receives it, against the cutoff in force then; store the outcome and never change it except by an approved exception. | Re-evaluate when the cutoff value changes; let operations edit outcomes. | BR-002 and BR-012 are decided at the moment of the request; re-evaluation or editing would let disputes change history. Cost: a cutoff change does not rescue earlier late requests (OQ-045). | Proposed | |
| M2-DEC-003 | The meal list is a read-only view of meal days; M4 and M5 read it and never change a meal day. | M4 keeps its own copy of what customers need. | One source of truth for what a customer wants (architecture checklist). Cost: M4 and M5 depend on M2 being available at lunch time. | Proposed | |
| M2-DEC-004 | When a needed value is unset, M2 does not decide the request and tells operations, instead of assuming a default. | Assume a default; accept everything; refuse everything. | Project rule "do not assume values" (M1-BR-03). Cost: launch needs all M2 values set first. | Proposed | |

Possible later decisions (not proposed now): whether operations may enter a request for a customer (OQ-056); whether a withdrawn request is allowed (OQ-051).
