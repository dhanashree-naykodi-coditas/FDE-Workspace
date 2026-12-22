# M4 Matching and Allocation: Decisions

Module-specific design decisions only. Project-wide decisions go to the client `DECISIONS.md`. Nothing here is Approved; the user approves with Gate B.

| ID | Decision | Alternatives | Reason | Status | Approved by / date |
|---|---|---|---|---|---|
| M4-DEC-001 | There is one allocation per meal day, defaulting to the subscribed cook. M4 owns the count of meals allocated to a cook for a day; M3 owns the capacity she declared. | Recompute the count from M2 each time; or let M3 hold the count. | One owner per fact (same as M3-DEC-001). The count changes with every allocation and must be exact. Cost: M4 and M3 must agree on how the capacity is read. | Proposed | |
| M4-DEC-002 | One rule chain (active, available, capacity, diet, menu allergen, delivery feasibility) is used for suggestions, room holds and replacements. | Separate logic for each use. | A cook who is suggested must be one who can then take the meal; separate logic would let them drift apart. | Proposed | |
| M4-DEC-003 | The capacity check and the allocation are one step. | Check first, allocate later, and fix over-allocation afterwards. | BR-003 is absolute and the pilot lost two cooks to overloading (D-013). A later fix would mean a cook is briefly over capacity. Cost: a small coordination step per cook and day. | Proposed | |
| M4-DEC-004 | If nobody qualifies, the meal is Unfulfilled and the approved no-charge and credit path applies. It is never forced on an ineligible cook, not even by operations. | Let operations override capacity or diet in an emergency. | BR-003 and the diet rule (DEC-021, DEC-023) are safety and trust rules. Manual allocation, if allowed, is still within them (OQ-070). | Proposed | |

Possible later decisions (not proposed now): whether a replacement cook must accept (OQ-065); how ratings order suggestions (OQ-013); manual allocation (OQ-070).
