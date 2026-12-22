# Dabba: Traceability

Last updated: 2026-12-17.
Chain: D- (discovery) → REQ-/BR-/EC- → AC-/spec → design → T- → TC-.
Sources (`D-` ids) are recorded in the registers under `requirements/`. This file records the DOWNSTREAM links of each item once it enters a module. Add a row when an item enters a module spec.

| Item ID | Module | Spec / AC | Design section | Tasks | Tests | Status |
|---|---|---|---|---|---|---|
| REQ-001 | M1 | M1-FR-002, M1-FR-003; AC-012, AC-M1-01 | design: Roles and assignments; Access decision | T-M1-002, T-M1-004 | TC-M1-01, TC-M1-02, TC-M1-18 | Draft (Proposed) |
| REQ-026 | M1 | M1-FR-004 to M1-FR-007; AC-007, AC-M1-02 to AC-M1-05 | design: Access decision; Data: Permission rule | T-M1-003 | TC-M1-03 to TC-M1-08 | Draft (Proposed); AC-M1-03 held (OQ-042) |
| REQ-027 | M1 | M1-FR-008 to M1-FR-012; AC-M1-06 to AC-M1-08, AC-M1-10, AC-M1-12 | design: Parameter registry; Data: Parameter value; API: GetParameter, ProposeParameterValue, ApproveParameterValue | T-M1-005 to T-M1-009 | TC-M1-09 to TC-M1-11, TC-M1-13, TC-M1-15 to TC-M1-17 | Draft (Proposed) |
| REQ-021 | M1 (exception) | M1-FR-005; AC-004, AC-M1-03 | spec: role table | T-M1-003 | TC-M1-05 | Draft; held (OQ-042) |
| BR-016 | M1 (lead assignment) | M1-FR-007; AC-M1-09 | design: Role assignment | T-M1-002 | TC-M1-12 | Draft (Proposed) |
| BR-007 | M1 (identity part only) | M1-FR-001; AC-M1-11 | design: Account | T-M1-001 | TC-M1-14 | Draft; held (OQ-007, OQ-044) |
| AC-007 | M1 | spec: role table; AC-M1-02 (reworded, DEC-019) | design: Access decision | T-M1-003 | TC-M1-03, TC-M1-04 | Draft |
| DEC-019 (sign-in, authority, logging) | M1 | M1-FR-013 to M1-FR-016; AC-M1-13 to AC-M1-19 | design: Admin operations; Security notes | T-M1-001, T-M1-007, T-M1-011 | TC-M1-20 to TC-M1-26 | Draft (Proposed) |
| AC-012 | M1 | AC-M1-01 | design: Roles and assignments | T-M1-004 | TC-M1-01, TC-M1-02 | Draft |
| DEC-021 (cutoff form, plan, cook model) | M2 | M2-FR-01, M2-FR-16 to 18; M2-BR-06, 07; AC-M2-14 to 16 | design: Subscription; Time | T-M2-002, T-M2-004 | TC-M2-22 to TC-M2-24 | Draft (Proposed) |
| REQ-002 | M2 | M2-FR-01; AC-M2-01 | design: Subscription; AdvanceConfirmed | T-M2-002, T-M2-003 | TC-M2-01, TC-M2-11 | Draft (Proposed); structure open (OQ-049, OQ-050) |
| REQ-003 | M2 | M2-FR-03; AC-002, AC-M2-02, 03, 13 | design: Request handling | T-M2-004 | TC-M2-02 to TC-M2-05 | Draft (Proposed); cutoff form open (OQ-048) |
| REQ-004 | M2 | M2-FR-02; AC-004, AC-M2-09 | design: Customer profile | T-M2-001 | TC-M2-13, TC-M2-14 | Draft (Proposed) |
| REQ-005 | M2 | M2-FR-13 (Held) | not designed | T-M2-013 | none | Held (OQ-054) |
| REQ-011, BR-007 | M2 | M2-FR-14 (Held); AC-003 | not designed | T-M2-014 | TC-M2-21 | Held (OQ-007, OQ-055) |
| REQ-012 | M2 | M2-FR-15 (Held) | not designed | T-M2-015 | none | Held (OQ-008, OQ-055) |
| REQ-019 | M2 | M2-FR-04; AC-009, AC-M2-04, 05 | design: Request handling; Meal day | T-M2-005 | TC-M2-06, TC-M2-07, TC-M2-09 | Draft (Proposed) |
| REQ-020 | M2 | M2-FR-05; AC-010, AC-M2-06 | design: Request handling | T-M2-006 | TC-M2-08, TC-M2-09 | Draft (Proposed) |
| BR-002 | M2 | M2-FR-03 to 06; M2-BR-01 to 03; AC-002, AC-M2-13 | design: Request handling | T-M2-004 | TC-M2-02 to TC-M2-04, TC-M2-15 | Draft (Proposed) |
| BR-012, EC-002 | M2 | M2-FR-06; AC-017 | design: Key flows (late request) | T-M2-004 | TC-M2-03, TC-M2-04 | Draft (Proposed) |
| BR-013, EC-001 | M2 (applies only) | M2-FR-07; AC-018, AC-M2-07 | design: ApplyApprovedException | T-M2-007 | TC-M2-10, TC-M2-11 | Draft (Proposed) |
| REQ-027 | M2 (reads) | M2-FR-09; AC-M2-10 | design: Request handling (reads M1) | T-M2-004 | TC-M2-15, TC-M2-16 | Draft (Proposed) |
| REQ-025 (M7) | M2 (event only) | M2-FR-11; AC-M2-11 | design: Events out | T-M2-009 | TC-M2-17 | Draft (Proposed) |
| DEC-023 (onboarding, menu rules, diets) | M3 | M3-FR-14 to 17; M3-BR-05, 06; AC-M3-12 to 16 | design: Cook profile; Weekly menu; ApproveMenuChange; RecordCookCheck | T-M3-001, T-M3-004, T-M3-015 | TC-M3-20 to TC-M3-24 | Draft (Proposed); M3-FR-06 and M3-BR-05 Approved |
| REQ-006 | M3 | M3-FR-02; AC-015, AC-M3-02 | design: Weekly menu | T-M3-004 | TC-M3-01, TC-M3-17 | Draft (Proposed); content and change rule open (OQ-058) |
| REQ-022, BR-003 | M3 (holds the figure); M4 (enforces) | M3-FR-03; AC-001, AC-M3-03 | design: Capacity; M3-DEC-001 | T-M3-002 | TC-M3-02 to TC-M3-04 | Draft (Proposed) |
| BR-006 | M3 | M3-FR-04; AC-016, AC-M3-04 | design: Price (dated) | T-M3-003 | TC-M3-05 | Draft (Proposed) |
| REQ-007 trigger, EC-003 | M3 (availability); M4 (replacement) | M3-FR-05; AC-005, AC-M3-05 | design: Availability period; events | T-M3-005 | TC-M3-06, TC-M3-15 | Draft (Proposed) |
| DEC-021, DEC-023 (diets) | M3 | M3-FR-06; M3-BR-05; AC-M3-07 | design: Declared diets | T-M3-006 | TC-M3-10 | Approved requirement; format a working assumption (OQ-062) |
| DEC-019 (public view) | M3 | M3-FR-07, M3-FR-09; AC-M3-08, AC-M3-09 | design: Cook-and-day view | T-M3-007 | TC-M3-11, TC-M3-12 | Draft (Proposed) |
| Cook status | M3 | M3-FR-01, M3-FR-08; AC-M3-01 | design: Cook profile and status | T-M3-001 | TC-M3-08, TC-M3-09 | Draft (Proposed); onboarding held (OQ-057) |
| REQ-014, BR-009 | M3 (ratings data) | M3-FR-13 (Held) | not designed | T-M3-014 | none | Held (OQ-013) |
| REQ-022, BR-003, AC-001 (guard) | M4 (enforces); M3 (declares) | M4-FR-02, M4-FR-03; M4-BR-01, M4-BR-02; AC-M4-02, AC-M4-03 | design: Allocation with capacity guard; M4-DEC-001, M4-DEC-003 | T-M4-003 | TC-M4-02 to TC-M4-04 | Draft (Proposed) |
| REQ-018, AC-011 | M4 | M4-FR-04, M4-FR-05; AC-M4-04, AC-M4-05 | design: SuggestCooks; rule chain; M4-DEC-002 | T-M4-004, T-M4-005 | TC-M4-05 to TC-M4-07 | Draft (Proposed); delivery filter and order open (OQ-066) |
| REQ-007, REQ-023, BR-004, EC-003, AC-005 | M4 | M4-FR-06 to M4-FR-08; M4-EC-01 to 03; AC-M4-06, AC-M4-07, AC-M4-15 | design: Replacement handling; events | T-M4-006, T-M4-007 | TC-M4-08 to TC-M4-14 | Draft (Proposed); choice rule open (OQ-065) |
| AC-009, BR-012, BR-013 | M4 | M4-FR-09; AC-M4-08 | design: consumes MealDayChanged | T-M4-008 | TC-M4-12 | Draft (Proposed) |
| REQ-021, AC-004, DEC-019 | M4 | M4-FR-10; AC-M4-09 | design: GetCookDayAllocation | T-M4-009 | TC-M4-15 | Draft (Proposed); timing open (OQ-069) |
| REQ-015, AC-014 | M4 (raises alerts) | M4-FR-08, M4-FR-13; AC-M4-07, AC-M4-12 | design: events; M8 | T-M4-007, T-M4-011 | TC-M4-11, TC-M4-18 | Draft (Proposed) |
| BR-016 (evidence) | M4 (record) | M4-FR-11, M4-FR-12; AC-M4-10, AC-M4-11 | design: Decision record | T-M4-001, T-M4-010 | TC-M4-16, TC-M4-17 | Draft (Proposed) |
| REQ-014, BR-009 | M4 (order of suggestions) | M4-FR-16 (Held) | not designed | T-M4-016 | none | Held (OQ-013) |
| DEC-025 (replacement order and opt-in, service areas) | M4; M3 | M4-FR-05, M4-FR-06, M4-FR-19; M4-BR-05; AC-M4-16, AC-M4-17; M3-FR-18, M3-FR-19; AC-M3-17, AC-M3-18 | design: rule chain; M3 cook profile | T-M4-002, T-M4-006, T-M4-018, T-M3-017 | TC-M4-22, TC-M4-26, TC-M3-25, TC-M3-26 | Draft (Proposed); M3-FR-18 and M3-FR-19 Approved |
| REQ-008, AC-028 | M5 | M5-FR-01, M5-FR-03, M5-FR-04; M5-BR-01; AC-M5-01, AC-M5-03, AC-M5-04 | design: Delivery task; Rider actions; M5-DEC-001 | T-M5-001, T-M5-002, T-M5-005, T-M5-006 | TC-M5-01, TC-M5-03, TC-M5-04 | Draft (Proposed); assignment open (OQ-071) |
| REQ-024, AC-006, AC-029 | M5 | M5-FR-05; M5-BR-03; AC-M5-05 | design: MarkDelivered | T-M5-006 | TC-M5-05 | Draft (Proposed) |
| BR-017, AC-025, AC-027 | M5 (records the mark) | M5-FR-02; M5-BR-04; AC-M5-02; M5-DEC-003 | design: Ready mark | T-M5-003 | TC-M5-02 | Draft (Proposed); steps open (OQ-077) |
| AC-030, REQ-015, AC-014, D-030 | M5 | M5-FR-07, M5-FR-08; AC-M5-07, AC-M5-08 | design: Clock watcher; events | T-M5-009 | TC-M5-07, TC-M5-08 | Draft (Proposed); times open (OQ-076) |
| REQ-010, EC-004 | M5 (rider app) | M5-FR-09; M5-NFR-02; AC-M5-09; M5-DEC-002 | design: Rider actions; Key flows | T-M5-008 | TC-M5-09 to TC-M5-11 | Draft; REQ-010 Proposed (OQ-072) |
| REQ-009, AC-013, EC-006 | M5 | M5-FR-10; AC-M5-10; M5-DEC-004 | design: Box event | T-M5-010 | TC-M5-12 | Draft (Proposed); deposit and loss open (OQ-015, OQ-073) |
| BR-016, EC-008 (evidence) | M5 (records); M6 (decides) | M5-FR-13, M5-FR-15; M5-BR-05; AC-M5-13, AC-M5-15 | design: Delivery record | T-M5-012 | TC-M5-16, TC-M5-18, TC-M5-20 | Draft (Proposed) |
| DEC-019 (rider view), M1-F-016 | M5 | M5-FR-06, M5-FR-14; AC-M5-06, AC-M5-14 | design: GetMyTasks; Rider | T-M5-004, T-M5-007 | TC-M5-06, TC-M5-17 | Draft (Proposed); vetting open (OQ-044, OQ-038) |
| DEC-027 (assignment model, offline and time model; REQ-010 approved) | M5 | M5-FR-03, M5-FR-09, M5-FR-14; M5-BR-02; AC-M5-03, AC-M5-09, AC-M5-14, AC-M5-17 | design: SuggestRunGroups, AssignRider; Rider action | T-M5-004, T-M5-005, T-M5-008 | TC-M5-03, TC-M5-09, TC-M5-11, TC-M5-17 | Draft (Proposed); REQ-010 Approved |
| REQ-015, AC-014, D-030 | M6 | M6-FR-01, M6-FR-02, M6-FR-15; AC-M6-01, AC-M6-02, AC-M6-15 | design: Alert | T-M6-001, T-M6-014 | TC-M6-01, TC-M6-02, TC-M6-22 | Draft (Proposed); channel and times open (OQ-018, OQ-036, OQ-081) |
| REQ-013, BR-014, BR-015, AC-019 to AC-022 | M6 | M6-FR-03 to M6-FR-05; AC-M6-03 to AC-M6-05 | design: Case; ReportIssue | T-M6-002, T-M6-003 | TC-M6-03 to TC-M6-05, TC-M6-07 to TC-M6-09 | Draft (Proposed); values open (OQ-040) |
| BR-014, AC-020, DEC-021, DEC-025, DEC-029 (replacement meal) | M6, M4, M5 | M6-FR-16; M4-FR-20; M5-FR-19; AC-M6-16, AC-M4-18, AC-M5-18 | design: RequestReplacementAllocation; ReplacementAllocated | T-M6-004, T-M4-019, T-M5-018 | TC-M6-06, TC-M6-26, TC-M4-27, TC-M5-27 | Draft (Proposed); working assumption; time value and refund option open (OQ-079); change after Gate A in M4 and M5 |
| BR-016, BR-017, BR-008, AC-023, AC-026, AC-027, AC-033, EC-008 | M6 | M6-FR-06 to M6-FR-08; M6-BR-02, M6-BR-05; AC-M6-06 to AC-M6-08 | design: Decision, Reply | T-M6-005 to T-M6-007 | TC-M6-10 to TC-M6-12, TC-M6-23 | Draft (Proposed); working assumption for the undecided cause (DEC-029); client acceptance open (OQ-080) |
| BR-016, AC-024, AC-032 | M6 | M6-FR-09; M6-BR-03, M6-BR-04; AC-M6-09 | design: Contest | T-M6-008 | TC-M6-13 to TC-M6-15 | Draft (Proposed); M6-BR-04 Approved (DEC-029); lead and period open (OQ-037, OQ-040) |
| BR-012, BR-013, EC-001, EC-002, AC-018 | M6 | M6-FR-10; AC-M6-10 | design: Exception | T-M6-009 | TC-M6-16, TC-M6-17 | Draft (Proposed); approver and limit open (OQ-037, OQ-082) |
| DEC-021 (allergy and Jain) | M6 | M6-FR-11; M6-DEC-007; AC-M6-11 | design: Case (safety flag) | T-M6-010 | TC-M6-18 | Draft (Proposed); consequences open (OQ-039, OQ-085) |
| REQ-026, REQ-027, BR-011 | M6 | M6-FR-12 to M6-FR-14; AC-M6-12 to AC-M6-14 | design: Change record | T-M6-011 to T-M6-013 | TC-M6-19 to TC-M6-21 | Draft (Proposed) |
| REQ-002 (payment), REQ-025, BR-001, BR-012, AC-002, AC-017 | M7 | M7-FR-02 to M7-FR-04; AC-M7-02 to AC-M7-04 | design: Ledger entry; ConfirmAdvance | T-M7-003 to T-M7-005 | TC-M7-02 to TC-M7-05, TC-M7-24 | Draft (Proposed); working assumption (DEC-031); prices, provider and fees open (OQ-087, OQ-088) |
| BR-014, BR-013, AC-018, AC-019, AC-021 (money side) | M7 | M7-FR-05 to M7-FR-07; AC-M7-05 to AC-M7-07 | design: ApplyNotCharged, ApplyCredit, ApplyException | T-M7-006 | TC-M7-06 to TC-M7-08 | Draft (Proposed); working assumption: one result, once (DEC-031); amounts open (OQ-037, OQ-040) |
| BR-005, BR-006, AC-008, AC-032 | M7 | M7-FR-08, M7-FR-09; M7-BR-04; AC-M7-08, AC-M7-09 | design: Cook week; Payout run | T-M7-004, T-M7-008 | TC-M7-09 to TC-M7-11, TC-M7-22 | Draft (Proposed); payout details open (OQ-014, OQ-089) |
| BR-008, AC-026, AC-033, BR-016 (money side) | M7 | M7-FR-10; AC-M7-10 | design: RecordCostBearer; Held deduction | T-M7-007 | TC-M7-12 to TC-M7-14 | Draft (Proposed); M7-DEC-002 working assumption (DEC-031) |
| REQ-016, BR-011, AC-031 | M7 | M7-FR-01, M7-FR-11, M7-FR-16; AC-M7-01, AC-M7-11, AC-M7-16 | design: Ledger; Month close | T-M7-001, T-M7-009 | TC-M7-01, TC-M7-15, TC-M7-19 | Draft (Proposed); finance users and close open (OQ-090, OQ-031) |
| REQ-026, REQ-027, DEC-019 | M7 | M7-FR-12 to M7-FR-15; AC-M7-12 to AC-M7-15 | design: Change record; Instruction | T-M7-002, T-M7-010, T-M7-011 | TC-M7-16 to TC-M7-18 | Draft (Proposed) |
| REQ-023, AC-005, EC-003 | M8 | M8-FR-05, M8-FR-11; M8-BR-02; AC-M8-05, AC-M8-11 | design: RequestNotice; Delivery | T-M8-001, T-M8-006 | TC-M8-05, TC-M8-11 | Draft (Proposed); channel open (OQ-093) |
| REQ-015, AC-014 | M8 | M8-FR-06; M8-BR-03; AC-M8-06 | design: RequestNotice (operations role) | T-M8-007 | TC-M8-06, TC-M8-16 | Draft (Proposed); channel, who acts and how fast open (OQ-018, OQ-081, OQ-093) |
| DEC-021, DEC-023 (urgent allergen and safety notices) | M8 | M8-FR-07; M8-BR-06; AC-M8-07 | design: Delivery; escalation | T-M8-008 | TC-M8-07, TC-M8-22 | Draft (Proposed); working assumption DEC-033; the time and policy open (OQ-094) |
| REQ-026, REQ-027, DEC-019 | M8 | M8-FR-01 to M8-FR-04, M8-FR-08 to M8-FR-10, M8-FR-12 to M8-FR-14; AC-M8-01 to AC-M8-04, AC-M8-08 to AC-M8-10, AC-M8-12 to AC-M8-14 | design: Request, Template, Channel setting, Delivery log | T-M8-001 to T-M8-005, T-M8-009 to T-M8-011 | TC-M8-01 to TC-M8-04, TC-M8-08 to TC-M8-15, TC-M8-20, TC-M8-21 | Draft (Proposed) |

## Gap checks (run by `/fde-sdd-module`)
Last run: 2026-12-21, M1, M2, M3, M4, M5, M6, M7 and M8.
- M8: every Approved item in M8 scope (REQ-015, REQ-023, REQ-026, REQ-027, AC-005, AC-014, EC-003) has a TC-M8 (TC-M8-22 added by DEC-033). M8-FR-15 to 17 are Held with no test. TC-M8-14, 16, 17, 18 and 19 are held on open questions. Task with no requirement: T-M8-000 (prerequisite), T-M8-012 (burst handling, from M8-NFR-02), T-M8-013 (contract mocks). Test with no requirement: none. M8-BR-01, 03, 04, 05 and 06 and M8-FR-14 are my proposals, not approved rules. M8 needs a new M1 operation (GetContactDetails), a change after M1 Gate A, now added to M1 (M1-FR-016, AC-M1-19, TC-M1-26, T-M1-011; DEC-033).
- M7: every Approved item in M7 scope (REQ-002, REQ-016, REQ-025, REQ-027, BR-001, BR-005, BR-006, BR-008, BR-011, BR-012, BR-013, BR-014, AC-002, AC-008, AC-017 to AC-021, AC-026, AC-031 to AC-033, EC-001, EC-002) has a TC-M7. AC-019 now has TC-M7-06 (the prices and an extra credit are still open, OQ-087). TC-M7-20 and 21 are defined by DEC-031; AC-M7-17 to 19 and TC-M7-27 to 29 were added by DEC-031. M7-FR-17, 18 and 20 are Held with no test (BR-010, REQ-011, REQ-012, BR-007 are still Proposed). Task with no requirement: T-M7-000 (prerequisite), T-M7-013 (contract mocks). Test with no requirement: none. M7-BR-03 (working assumption, DEC-031) and M7-BR-06 are my proposals, not approved rules.
- M6: every Approved item in M6 scope (REQ-013, REQ-015, REQ-026, BR-008, BR-014, BR-015, BR-016, BR-017, AC-014, AC-018 to AC-024, AC-026, AC-027, AC-033, EC-001, EC-002, EC-008) has a TC-M6. AC-020 now has TC-M6-06 and TC-M6-26 (the time value is still open, OQ-079). M6-FR-17 to 19 are Held with no test. TC-M6-15 and TC-M6-23 are defined by DEC-029. M4-FR-20 and M5-FR-19 were added after Gate A and each has a test. Task with no requirement: T-M6-000 (prerequisite). Test with no requirement: none. M6-BR-04 is my proposal, not an approved rule.
- M5: every Approved item in M5 scope (REQ-008, REQ-009, REQ-015, REQ-024, BR-016, BR-017, AC-006, AC-013, AC-014, AC-025, AC-027, AC-028, AC-029, AC-030, EC-005, EC-006, EC-008) has a TC-M5. REQ-010 was approved on 2026-12-21 (DEC-027); EC-004 is still Proposed. M5-FR-17 and 18 have no acceptance criterion (held). T-M5-000 and T-M5-014 have no single requirement (prerequisite and contract mocks). AC-010 (redirect) is covered by TC-M5-14.
- M4: every Approved item in M4 scope (REQ-007, REQ-018, REQ-021, REQ-022, REQ-023, BR-003, BR-004, AC-001, AC-004, AC-005, AC-009, AC-011, AC-014, EC-003) has a TC-M4. REQ-014, BR-009 and REQ-005 are held with no test; M4-FR-16 to 18 have no acceptance criterion (held). T-M4-000 and T-M4-013 have no single requirement (prerequisite and contract mocks). AC-010 (redirect) and AC-020 (re-made meal) touch M4 only through open questions (OQ-066, OQ-067).
- M3: every Approved item in M3 scope (REQ-006, REQ-022, BR-003, BR-006, AC-001, AC-005, AC-015, AC-016, EC-003) has a TC-M3. REQ-014 and BR-009 are Proposed and held with no test. M3-FR-12, 13, 14 have no acceptance criterion (held). Tasks T-M3-000 and T-M3-012 have no single requirement (prerequisite and contract mocks).
- M2: every Approved item in M2 scope (REQ-002, 003, 004, 019, 020, BR-002, BR-012, AC-002, 004, 009, 010, 017, 018) has a TC-M2. REQ-005 (Approved) has no test: its rules are open (OQ-054); held on purpose. REQ-017 is checked by TC-M2-19. Tasks T-M2-000 and T-M2-011 have no single requirement (prerequisite and contract mocks).
Earlier run, 2026-12-20, M1 only.
- Approved item with no test: none in M1 (REQ-001, REQ-026, REQ-027, BR-016, AC-007, AC-012 all have a TC-M1). REQ-017 (scale) is tested by TC-M1-19.
- Test with no requirement: none.
- Task with no requirement: T-M1-000 (prerequisite: technology decision, outside M1 scope by design); T-M1-009 (contract mocks, covers design contracts only).

## DEC-035 working assumptions (2026-12-21)

Downstream links of the 48 finalised questions. These are working assumptions (DEC-035, DEC-036, DEC-037), not approved rules; an item is Approved only where an approved BR or REQ is named in the module. Held rows have no test.

| Question | Module | Requirement and AC | Tasks | Tests | Status |
|---|---|---|---|---|---|
| OQ-043 | M1 | M1-FR-017; AC-M1-20 | T-M1-012 | TC-M1-27 | Working assumption |
| OQ-045 | M1 | M1-FR-018; AC-M1-21 | T-M1-012 | TC-M1-28 | Working assumption |
| OQ-046 | M1 | M1-FR-019; AC-M1-22 | T-M1-013 | TC-M1-29 | Partly answered (owner: retention and law) |
| OQ-047 | M1 | M1-FR-020; AC-M1-23 | T-M1-014 | TC-M1-30 | Working assumption |
| OQ-035, OQ-051 | M2 | M2-FR-19; AC-M2-17 | T-M2-016 | TC-M2-25 | Partly answered (owner: do paused days extend the plan) |
| OQ-052 | M2 | M2-FR-20; AC-M2-18 | T-M2-016 | TC-M2-26 | Working assumption |
| OQ-053 | M2 | M2-FR-21; AC-M2-19 | T-M2-017 | TC-M2-27 | Working assumption |
| OQ-054 | M2 | M2-FR-22; AC-M2-20 | T-M2-017 | TC-M2-28 | Working assumption |
| OQ-055 | M2 | M2-FR-23; AC-M2-21 | T-M2-018 | TC-M2-29 | Partly answered (owner: trial and referral) |
| OQ-056 | M2 | M2-FR-24; AC-M2-22 | T-M2-016 | TC-M2-30 | Working assumption |
| OQ-084 | M2, M6 | M2-FR-25, M6-FR-24; AC-M2-23, AC-M6-21 | T-M2-019, T-M6-021 | TC-M2-31, TC-M6-31 | Working assumption |
| OQ-059 | M3, M4 | M3-FR-20; AC-M3-19 | T-M3-018 | TC-M3-27 | Working assumption |
| OQ-060 | M3 | M3-FR-21; AC-M3-20 | T-M3-018 | TC-M3-28 | Working assumption |
| OQ-061 | M3, M7 | M3-FR-22, M7-FR-26; AC-M3-21, AC-M7-25 | T-M3-019, T-M7-018 | TC-M3-29, TC-M7-35 | Working assumption (new rule) |
| OQ-063 | M3 | M3-FR-23; AC-M3-22 | T-M3-020 | TC-M3-30 | Partly answered (owner: ratings) |
| OQ-064 | M3 | M3-FR-24; AC-M3-23 | T-M3-020 | TC-M3-31 | Working assumption |
| OQ-077 | M3, M5 | M3-FR-25; AC-M3-24 (BR-017) | T-M3-021 | TC-M3-32 | Working assumption |
| OQ-030 | M4 | M4-FR-21; AC-M4-19 | T-M4-020 | TC-M4-28 | Working assumption |
| OQ-067 | M4 | M4-FR-22; AC-M4-20 | T-M4-020 | TC-M4-29 | Working assumption |
| OQ-068 | M4 | M4-FR-23; AC-M4-21 | T-M4-021 | TC-M4-30 | Partly answered (owner: price difference) |
| OQ-069 | M4 | M4-FR-24; AC-M4-22 | T-M4-021 | TC-M4-31 | Working assumption |
| OQ-070 | M4 | M4-FR-25 (replaces M4-FR-17); AC-M4-23 | T-M4-022 | TC-M4-32 | Working assumption |
| OQ-075 | M5 | M5-FR-20; AC-M5-19 | T-M5-019 | TC-M5-28 | Partly answered (owner: charging, conflicts with BR-001) |
| OQ-074 | M5 | M5-FR-21; AC-M5-20 | T-M5-019 | TC-M5-29 | Working assumption |
| OQ-073 | M5 | M5-FR-22; AC-M5-21 | T-M5-020 | TC-M5-30 | Working assumption |
| OQ-036, OQ-076 | M5, M6 | M5-FR-23; AC-M5-22 | T-M5-021 | TC-M5-31 | Working assumption |
| OQ-038 | M5 | M5-FR-24; AC-M5-23 (DEC-036) | T-M5-021 | TC-M5-32 | Partly answered (owner: engagement and pay) |
| OQ-078 | M5 | M5-FR-25 | none | none | Held (deferred) |
| OQ-037, OQ-082 | M6 | M6-FR-20; AC-M6-17 | T-M6-018 | TC-M6-27 | Working assumption (new rules) |
| OQ-040, OQ-085 | M6 | M6-FR-21; AC-M6-18 | T-M6-019 | TC-M6-28 | Partly answered (owner: flag or cap) |
| OQ-081, OQ-086 | M6 | M6-FR-22; AC-M6-19 | T-M6-020 | TC-M6-29 | Working assumption |
| OQ-083 | M6 | M6-FR-23; AC-M6-20 | T-M6-021 | TC-M6-30 | Working assumption |
| OQ-091 | M7 | M7-FR-21; AC-M7-20 | T-M7-018 | TC-M7-30 | Partly answered (owner: tax) |
| OQ-041 | M7 | M7-FR-22; AC-M7-21 | T-M7-019 | TC-M7-31 | Partly answered (owner: unused credit on leaving) |
| OQ-089 | M7 | M7-FR-23; AC-M7-22 | T-M7-019 | TC-M7-32 | Working assumption |
| OQ-031, OQ-090 | M7 | M7-FR-24; AC-M7-23 | T-M7-020 | TC-M7-33 | Working assumption |
| OQ-092 | M7 | M7-FR-25; AC-M7-24 | T-M7-020 | TC-M7-34 | Working assumption |
| OQ-034 | M7, M3 | M7-FR-26; AC-M7-25 (DEC-031, DEC-036) | T-M7-018 | TC-M7-35 | Partly answered (owner: revenue model) |
| OQ-095 | M8 | M8-FR-18; AC-M8-15 | T-M8-016 | TC-M8-23 | Working assumption |
| OQ-096 | M8 | M8-FR-19; AC-M8-16 | T-M8-017 | TC-M8-24 | Working assumption (new rule) |
| OQ-097 | M8 | M8-FR-20; AC-M8-17 | T-M8-017 | TC-M8-25 | Working assumption |
| OQ-033 | scope | no module item; the held features are listed in the OQ section | none | none | Partly answered (owner: scope) |
| X-10 | M1, all | M1-FR-021; AC-M1-24 | T-M1-014 | TC-M1-31 | Working assumption (DEC-035 fix) |
| M2-F-022 | M2 | M2-FR-26; AC-M2-24 | T-M2-016 | TC-M2-32 | Working assumption (DEC-035 fix) |
| M6-F-017 | M7, M6 | M7-FR-27; AC-M7-26 | T-M7-019 | TC-M7-36 | Working assumption (DEC-035 fix) |
| M7-F-018 | M7 | M7-FR-28; AC-M7-27 | T-M7-018 | TC-M7-37 | Working assumption (DEC-035 fix); revenue model still OQ-034 |

## DEC-044 working assumptions (India research proposals, 2026-12-22)

| Source | Requirement | Acceptance | Tests | Task |
|---|---|---|---|---|
| P-1, OQ-105 | M3-FR-26 | AC-M3-25 | TC-M3-33 | T-M3-022 |
| P-1, P-4, OQ-105, OQ-091 | M7-FR-29 | AC-M7-28 | TC-M7-38 | T-M7-021 |
| P-2, OQ-104 | M7-FR-30 | AC-M7-29 | TC-M7-39 | T-M7-021 |
| P-3, OQ-106, OQ-046 | M1-FR-022 | AC-M1-25 | TC-M1-32 | T-M1-015 |
| P-3, OQ-106 | M1-FR-023, M8-FR-21 | AC-M1-26, AC-M8-18 | TC-M1-33, TC-M8-26 | T-M1-015, T-M8-018 |

## M2 Gate B review, local scope (2026-12-22)

| Source | Requirement | Acceptance | Tests | Task |
|---|---|---|---|---|
| M7-EC-02, M7-FR-02, DEC-031 | M2-FR-27 | AC-M2-25 | TC-M2-33 | T-M2-020 |

## Gate B consolidated pass, local scope (2026-12-22)

| Source | Requirement | Acceptance | Tests | Task |
|---|---|---|---|---|
| BR-003, M4-FR-21, M4-FR-22 | M2-FR-28 | AC-M2-26 | TC-M2-34 | T-M2-021 |
| M8 catalogue, DEC-033 | M2-FR-29 | AC-M2-27 | TC-M2-35 | T-M2-022 |
| M7-EC-02, M2-FR-27 | M7-FR-31 | AC-M7-30 | TC-M7-40 | T-M7-022 |
| M8 catalogue, DEC-033 | M7-FR-32 | AC-M7-31 | TC-M7-41 | T-M7-023 |
