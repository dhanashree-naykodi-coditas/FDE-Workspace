# Dabba: Candidate Modules (Approved)

Last updated: 2026-12-20. **Approved by the user in chat, 2026-12-20 (DEC-018).** Module documents can now start with `/fde-sdd-module`, one module at a time and only when the user asks; no implementation starts before each module's gates.
Technology, platforms and repositories are not decided. A module here is a business area, not a repository. The four applications (REQ-001) are interfaces over these modules.

| Module | Covers | Requirements and rules |
|---|---|---|
| M1 Platform foundation | Users and roles, role-based access, configurable parameters | REQ-026, REQ-027, REQ-001, BR-007 (identity part) |
| M2 Customer subscriptions | Subscribe, skip, pause, redirect, shared subscriptions, dietary needs, free trial, referral | REQ-002, REQ-003, REQ-004, REQ-005, REQ-011, REQ-012, REQ-019, REQ-020, BR-002, BR-007, BR-012 |
| M3 Cooks and menus | Weekly menu, daily capacity, cook prices, cook availability, ratings | REQ-006, REQ-014 (ratings), REQ-022, BR-003, BR-006, BR-009 |
| M4 Matching and allocation | Cook suggestion, meal allocation within capacity, replacement of an unavailable cook | REQ-007, REQ-014 (allocation), REQ-018, REQ-021, BR-003, BR-004, BR-009 |
| M5 Delivery | Pickup and drop before lunchtime, delivery status, poor-network behaviour, reception handover, steel boxes | REQ-008, REQ-009, REQ-010, REQ-024, BR-017 (the cook's ready mark; recorded in the cook app, read by M5 and M6) |
| M6 Operations | Alerts and issue handling, compensation cases | REQ-015, REQ-013 (case handling), BR-008, BR-013, BR-015, BR-016, BR-017 |
| M7 Payments and finance | Advance payments, balance adjustment, refunds, cook payouts, deductions, compensation payments, platform charges, reconciliation | REQ-002 (payment), REQ-013 (payment), REQ-016, REQ-025, BR-001, BR-005, BR-010, BR-011, BR-013, BR-014 |
| M8 Notifications | Messages to customers, cooks, riders and ops | REQ-023, REQ-015 (delivery of alerts) |

## Dependencies between modules
- M1 is needed by every other module.
- M2 and M3 feed M4 (who needs meals, who can cook them).
- M4 feeds M5 (what to pick up and deliver) and M7 (what was received).
- M5 reports problems to M6; M6 triggers M7 for compensation.
- M2, M4, M5 and M6 use M8.

## Choices (approved as proposed, DEC-018)
1. **Merge or split.** With 15 cooks at launch, M8 could be part of M6, and M3 and M4 could be one module. Merging means fewer documents; splitting means clearer ownership. Approved: keep them as listed until the design stage.
2. **Order of work.** Approved: specify M1, M2 and M3 first, because the other modules depend on them. This does not allow any implementation yet.
3. **Finance users.** M7 needs to know who uses it and in which application (OQ-031).

## Ready and blocked (2026-12-20)
- **Mapping fix at approval:** BR-012 to BR-017 were added to the modules that own them. No module was added, merged or removed.
- **Ready for the user's confirmation:** all `Proposed` REQ/BR/EC/AC rows. The unblocked ones with no major open detail: REQ-003, REQ-004, REQ-011, REQ-021, REQ-022, REQ-024, REQ-026, BR-003, BR-005.
- **Resolved since:** BR-001 and EC-002 (DEC-010, DEC-011); BR-008, REQ-013 and EC-008 (DEC-012; amounts and hours still open, OQ-040). Compensation rules BR-014 to BR-017 belong to M6 (cause decision, ready mark evidence) and M7 (credits, deductions).
- **Blocked on an open question:** BR-010 and REQ-016 revenue part (OQ-006, OQ-034); BR-004 is Approved (DEC-015) with the replacement details still open (OQ-010); REQ-010 testability (OQ-016); REQ-017 is Approved but needs a scale check (OQ-030).
