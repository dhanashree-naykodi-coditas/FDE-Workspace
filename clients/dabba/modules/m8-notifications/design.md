# M8 Notifications: Technical Design

Status: Draft · Last updated: 2026-12-21 · Owner of facts: how it is built

**Logical design only.** No technology, platform, repository, channel or message provider is decided (T-M8-000). Everything is `Proposed`. The M1 contact read is new and not yet in M1.

## Overview
```
 M1..M7 requests ---> [Request intake: sender check, action key] ---> [Recipient resolver] <-- M1 (roles, contact, language)
                                      |                                      |
                                      v                                      v
                              [Template filler] ---> [Channel router: config from M1] ---> channel / provider (not decided)
                                      |                          |  retry, fallback
                                      v                          v
                               [Delivery log] <------------ attempt results
                                      |
                                      +--> escalation to operations (urgent, not delivered in time)
```

## Logical entities
| Entity | Fields | Rules |
|---|---|---|
| Notice request | action key; sender module; type; audience (account, list or role); data; priority; event time; result of the first answer | A repeated key returns the first result (M8-FR-01). |
| Delivery | request; recipient account; channel; state (queued, sent, delivered, failed, expired); confirmed by the customer (for an allergen or diet change); attempts; last attempt at | One delivery per person per event (M8-BR-02). An unconfirmed allergen notice counts as not delivered (DEC-033). |
| Attempt | delivery; channel; time; result | Append-only. |
| Template | type; language; text with fields | One per type and language; wording is the client's (OQ-095). |
| Channel setting | audience; type; channel; second channel (urgent) | Read from M1; "not set" gets no default. |
| Preference | account; non-essential notice; on or off | Essential notices ignore it (M8-BR-04). |
| Delivery log | the above, read-only view | Append-only; retention open. |
| Verification code | account; code (never stored in clear); expires at; attempts | Single use; short life (M8-BR-05). |

## Contracts M8 offers (all Proposed, names not set)
| Operation | Input | Output | Caller | Notes |
|---|---|---|---|---|
| RequestNotice | type; audience; data; priority; action key | accepted, or duplicate with the first result | M1 to M7 | Only modules may call; the sender checks audience and data against the M1 role table (M8-EC-11). |
| GetNoticeState | request | state per recipient | the sending module | No contact details returned. |
| SendVerificationCode | account; purpose | sent, or refused (limit) | M1 | Short life; not logged in clear. |
| ListDeliveryLog | request or recipient | attempts and results | operations user | Role-checked by M1. |
| SetPreference | account; notice; on or off | saved | the user's app | Essential notices cannot be turned off. |

## Contracts M8 uses (all Proposed, owned by other modules)
| Operation | Owner | Purpose |
|---|---|---|
| CheckAccess, GetParameter, ListAccountsWithRole | M1 | Role checks; channels, limits, codes; operations users, the lead, finance. |
| GetContactDetails (account: phone, email, language) | M1 | Read-only; only M8 may call it; returns nothing else. Added to M1 as a change after Gate A (DEC-033, `M8-F-008`). |
| Send through a channel and report a result | external channel or provider | Not decided (OQ-093). |

## Key flows
- **Notice:** RequestNotice → sender and key check → recipients → contact and language → channel → template → send → log → state.
- **Urgent:** send on the main and second channel → wait for the set time → if not delivered, notify operations (escalation).
- **Alert:** the sender asks for the operations role → M8 delivers the message; M6 holds the alert state.
- **Failure:** a failed send is retried up to the limit; the second channel is used for an urgent notice; if all fail the delivery is marked failed and visible; nothing is silently dropped.

## Cross-cutting
- **Access:** every operation checks M1; message content is the least that works.
- **Time:** moments in a universal standard, read in the business time zone of M1.
- **Idempotency:** the action key makes a repeat harmless.
- **Privacy and security:** contact details and codes are sensitive; codes are never stored or logged in clear; retention is open (OQ-096, OQ-046).
- **Load:** a lunchtime burst is queued, urgent notices first.
- **No technology** is named; the way messages are queued and sent is for the architecture stage.

## Open design points
- The provider for push and text messages, with their cost (OQ-093); the kinds of channel are a working assumption (DEC-033).
- Whether M8 or M6 groups a burst of alerts (`M8-F-010`).
- How a pending notice behaves when a customer changes her contact (M8-EC-07).

## DEC-035 design additions (2026-12-21)

Logical design only; no technology, repository or name is decided. All items are Proposed working assumptions (DEC-035, DEC-036, DEC-037), not approved rules. Values stay `[parameter]` and are read from M1. Requirements, acceptance criteria and tests are in the sections of the same name in the other module files.

| Requirement | Logical design (entities, operations, events, rules) | Security and privacy | Open point |
|---|---|---|---|
| M8-FR-18 | TemplateApproval holds template, language, approved_by and approved_at. A safety or money template without an approval is not sent. A role recipient is expanded through M1. | Approval is recorded. | The named approver (M8-F-015). |
| M8-FR-19 | Preference holds user, notice type and on or off. The essential flag comes from the catalogue configuration. Operations alerts route by role configuration and ignore preferences. M8 holds no alert state (M8-BR-03). The delivery log keeps for `[parameter]`. | Log reads follow M1. | Essential list is a new rule; quiet hours Held. |
| M8-FR-20 | NoticeHistory is a read of a recipient's own notices (type, time, status). There is no reply operation. | Only her own. | Replies Held. |

Events in the DEC-035 additions follow the platform rule M1-FR-021 (at least once, unique event key, de-duplicated by the receiver). No module restates it.

## DEC-044 design additions (2026-12-22)

| Requirement | Logical design | Security and privacy | Open point |
|---|---|---|---|
| M8-FR-21 | Notice type "data breach" is flagged essential in the catalogue; M1's incident record issues the request. | Message holds the least data that works. | Wording and approver (OQ-106). |

Events follow M1-FR-021.
