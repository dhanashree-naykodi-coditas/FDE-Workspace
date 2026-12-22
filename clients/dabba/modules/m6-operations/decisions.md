# M6 Operations: Decisions

Status: Draft · Last updated: 2026-12-21 · Owner of facts: module-level decisions and the reasons

These are my proposals. Project decisions are in `DECISIONS.md`. A module decision becomes Approved only when the user confirms it in chat.

| ID | Decision | Alternatives considered | Reason and cost | Status | Approved by |
|---|---|---|---|---|---|
| M6-DEC-001 | An alert and a case are separate entities. One alert may lead to a case. | One list for both. | An alert is time-critical and short-lived; a case has a record, a decision and money. Cost: two lists to keep consistent. | Proposed | |
| M6-DEC-002 | The remedy follows the approved rule and is sent to M7 at once; the cause is decided afterwards. | Decide the cause first. | This is BR-014 and DEC-012. Cost: the platform sometimes pays before the cause is known. | Proposed | |
| M6-DEC-003 | When a cause is decided, M6 stores a frozen copy of the evidence (times, allocation history, replies). | Link to the live records. | A later correction in M4 or M5 must not change what the decision was based on. Cost: some copied data. | Proposed | |
| M6-DEC-004 | The reviewer of a contest is not the operations user who decided the case. If the only lead decided, another lead reviews it, or an administrator. | Allow the same person. | A review by the same person is not independent (BR-016). Cost: needs a second person, so the client should name at least two reviewers (M6-EC-08). | **Approved** | User (chat, 2026-12-21, DEC-029) |
| M6-DEC-008 | A wrong-meal replacement is requested from M4, which applies its existing replacement rule; the original cook is not preferred; M5 creates an urgent task; no replacement in time means not charged. | M6 picks the cook; prefer the same cook. | One matching rule in one module (M4, DEC-025); the original cook may be the cause or unavailable. Cost: new operations in M4 and M5. | Proposed (working assumption, DEC-029) | |
| M6-DEC-009 | An undecided cause is recorded as "undecided" and the platform bears the cost; the customer is unaffected. | Split the cost with the cook. | Simple to explain and reconcile; avoids charging a cook or rider without evidence (BR-008, BR-011). Cost: the platform pays when evidence is thin. | Proposed (working assumption, DEC-029) | |
| M6-DEC-005 | M6 decides which remedy and which cost bearer apply; M7 holds the money and the amounts. | M6 computes amounts. | Money and reconciliation belong in one place (BR-011). Cost: the split must be agreed when M7 is specified. | Proposed (to settle with M7) | |
| M6-DEC-006 | A decision is never edited; a change adds a new entry and the first stays. | Edit in place. | Disputes and finance need the history (BR-011, BR-016). Cost: slightly larger record. | Proposed | |
| M6-DEC-007 | An allergy or Jain wrong meal is a safety incident (urgent alert plus the money case). | Treat it as an ordinary wrong meal. | This follows the working assumption DEC-021. Cost: more urgent alerts. | Proposed (follows DEC-021) | |
