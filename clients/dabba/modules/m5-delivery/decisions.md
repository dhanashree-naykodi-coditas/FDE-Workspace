# M5 Delivery: Decisions

Module-specific design decisions only. Project-wide decisions go to the client `DECISIONS.md`. Nothing here is Approved; the user approves with Gate B.

| ID | Decision | Alternatives | Reason | Status | Approved by / date |
|---|---|---|---|---|---|
| M5-DEC-001 | One delivery task per allocated meal. M5 owns its state and times; M4 owns who cooks, M2 owns where it goes, M3 owns the kitchen. | Keep the state inside M4's allocation; or one task per rider run. | One owner per fact. Lateness and disputes are about one meal, so the meal is the unit. Cost: M5 must keep its copies up to date from events. | Proposed | |
| M5-DEC-002 | Every rider action is saved on the phone first and sent later. The platform keeps the phone's time and the time it received the action. | Online only, with a retry message; or keep only the server time. | The pilot app hangs in basements and the rider does not know if an action was marked (D-020, D-022). The times are evidence for BR-016. Cost: the phone's clock can be wrong, so the platform keeps the phone's time, the clock difference noted when last connected, and the received time; the adjusted phone time counts for "late" and a big gap is flagged (DEC-027, to be reviewed if a rider deduction is introduced). | Proposed (working assumption, DEC-027) | |
| M5-DEC-003 | The cook's "ready" mark and the rider's actions are separate facts. A missing "ready" mark never blocks pickup. | Block pickup until the cook marks ready. | BR-017 and AC-027 already expect cases with no mark; blocking pickup would turn a forgotten tap into a late meal. | Proposed | |
| M5-DEC-004 | Steel-box events attach to the meal's delivery task. Whether single boxes get an identity is not decided. | Track each box by an identity from the start; or only count boxes per cook. | Events are all the approved requirement asks for (REQ-009, AC-013). Identity depends on OQ-073 and costs labelling work. | Proposed | |

Possible later decisions (not proposed now): how riders are assigned (OQ-071); proof of delivery (OQ-074); live location (OQ-078).
