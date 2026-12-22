# M8 Notifications: Decisions

Status: Draft · Last updated: 2026-12-21 · Owner of facts: module-level decisions and the reasons

These are my proposals. Project decisions are in `DECISIONS.md`. A module decision becomes Approved only when the user confirms it in chat.

| ID | Decision | Alternatives considered | Reason and cost | Status | Approved by |
|---|---|---|---|---|---|
| M8-DEC-001 | Modules ask M8 to notify; M8 never decides whether a notice is needed. | M8 listens to every event and decides. | Each module knows its own rules; M8 stays a delivery service (module list, DEC-018). Cost: each module must send its own requests. | Proposed | |
| M8-DEC-002 | Every request carries an action key; a repeat is a duplicate and sends nothing. | Rely on senders not to repeat. | Events can repeat and "notified once" is wanted (M4-FR-07). Cost: M8 stores keys. | Proposed | |
| M8-DEC-003 | A channel is configuration per audience and notice type, with an optional second channel for urgent notices. | One channel built in. | The client's choice (OQ-093) then changes no module. Cost: a small settings table. | Proposed (working assumption for the channel kinds, DEC-033) | |
| M8-DEC-004 | M6 owns the alert and its state; M8 delivers the message that points to it. | M8 owns alerts. | An alert has a case, a decision and a record (M6); a message does not. Cost: two places to keep consistent. | Proposed (working assumption, DEC-033) | |
| M8-DEC-005 | An urgent notice is sent on two channels and, if not delivered in time, escalated to operations. | One attempt and a log entry. | An allergen or safety notice that is silently lost is the worst outcome (DEC-021). Cost: a second channel and an escalation rule (OQ-094). | Proposed (working assumption, DEC-033) | |
| M8-DEC-006 | Sign-in codes go through M8, are never stored or logged in clear, and expire. | A separate code service. | One delivery path and one place for the security rule. Cost: M1 depends on M8 for login. | Proposed | |
| M8-DEC-007 | Non-essential notices can be turned off by the user; essential ones cannot. | Everyone gets everything. | Respects the user without losing safety or money notices. Cost: a list of which notices are essential (OQ-096). | Proposed (open) | |
| M8-DEC-008 | An allergen or diet change notice asks the customer to confirm; an unconfirmed notice counts as not delivered. "Delivered" otherwise means the delivery report of the channel. | A read receipt (cannot be forced) or the delivery report alone (says only that the device got it). | A safety notice should be seen by a person, not only a device. Cost: one extra tap for the customer, and customer-facing wording (OQ-095). | Proposed (working assumption, DEC-033) | |
| M8-DEC-009 | At most two kinds of channel: a push notification in the app of the person and a text message that does not depend on the app being open. Text is kept for sign-in codes, urgent notices and fallbacks. | Adding a messaging app or a phone call. | Keeps cost and moving parts low for about 2,000 customers and 15 cooks (REQ-017, DEC-004). Cost: per-message cost of text, provider not decided (OQ-093). | Proposed (working assumption, DEC-033) | |
