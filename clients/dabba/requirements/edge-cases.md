# Dabba: Edge Cases

Last updated: 2026-12-20. Only situations that speakers actually raised are listed (source `D-`). EC-001, EC-002, EC-003, EC-005, EC-006 and EC-008 are Approved (DEC-009, DEC-011, DEC-012). Expected behaviour comes from the user's answers of 2026-12-19 where given (`Proposed`); otherwise it stays "Not defined" with the open question (`Candidate`). Analysis-derived edge cases will be added later as `Proposed` by `/fde-edge-cases`.

| ID | Situation | Source | Expected behaviour | Status | Related |
|---|---|---|---|---|---|
| EC-001 | A customer wakes up with fever and cannot give notice before the cutoff. | D-007 | Not accepted as a skip after the cutoff (BR-012). The operations team may approve an exception (BR-013). | Approved | BR-002, BR-012, BR-013, OQ-004, OQ-037 |
| EC-002 | A customer cancels after the cook has already bought ingredients ("who pays for the sabzi"). | D-008 | After the cutoff the meal is still prepared and delivered and counts as received (BR-012). For an approved exception the platform pays the cook (BR-013). | Approved | BR-001, BR-012, BR-013, OQ-005, OQ-037 |
| EC-003 | A cook cannot cook: sick, gas cylinder finished, festival. "Happens a lot." | D-016 | The system finds another available cook and notifies the affected customers. No replacement available: not defined. Menu, price or diet differences: not defined. | Approved | REQ-007, REQ-023, OQ-010 |
| EC-004 | A rider is in a place with no network (IT park basement); the app hangs and the rider does not know whether the delivery was marked. | D-020, D-022 | The app supports poor or no network and shows a clear delivery status. Which actions work offline: not defined. | Proposed | REQ-010, OQ-016 |
| EC-005 | An office does not allow riders past reception. | D-020 | The rider marks the handover at reception. | Approved | REQ-024, OQ-017 |
| EC-006 | Steel boxes do not come back. | D-020 | Collection and return are tracked. Deposit, penalty and who bears the loss: not defined. | Approved | REQ-009, OQ-015 |
| EC-007 | One person uses the free trial several times (pilot: four times). | D-025 | Must not happen (D-026). Starting proposal: check by phone number and email. | Proposed | BR-007, OQ-007 |
| EC-008 | Food is late and the rider and kitchen each blame the other. | D-027 | The customer gets the remedy first (BR-014). An operations user decides the cause from the app times, including the cook's "ready" mark, and both replies (BR-016, BR-017). If either party contests, a designated lead reviews. The cost follows the cause (BR-008). | Approved | BR-008, BR-014, BR-016, BR-017, OQ-009, OQ-037 |
