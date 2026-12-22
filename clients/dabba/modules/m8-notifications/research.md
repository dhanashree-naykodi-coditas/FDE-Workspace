# M8 Notifications: Research and Recommended Defaults

Status: Draft · Last updated: 2026-12-21 · Everything below was a **recommendation (Proposed)**. The user confirmed all three items as working assumptions in chat on 2026-12-21 (DEC-033); the client has not confirmed them, and the open items in each section stay open. Each section separates:
- **Approved basis:** what approved items already say.
- **Recommendation:** my suggested default.
- **Still open:** what only the client can answer.
No time, limit, cost, provider or language is invented; those stay the client's to set. Where I name a kind of channel I mean the kind, not a product.

Covers the two High findings of `review.md` (M8-F-001, M8-F-002) and one item that needs your confirmation (M8-DEC-004 together with the new M1 contact read, M8-F-007 and M8-F-008).

---

## 1. OQ-093 (M8-F-001): channels and fallback

**Approved basis**
- REQ-023 / AC-005: affected customers are notified when their cook is unavailable and the meal is reassigned. REQ-015 / AC-014: operations receive alerts for delays, missing meals, cook unavailability and delivery issues. The channel was left open (OQ-018).
- REQ-001: four separate apps (customer, cook, rider, operations). Platforms and languages are open (OQ-022).
- The pilot ran on messaging groups (D-030, OQ-018).

**Recommendation**
- **Start with at most two kinds of channel:** a push notification in the person's own app, and a text message (SMS) that does not depend on the app being open. Add a messaging app only if the client wants it and a provider supports it. This keeps cost and moving parts low for about 2,000 customers and 15 cooks.
- **By audience:**
  - **Operations:** the alert inbox in the operations app (M6) is the source of truth, with a push notification; urgent alerts also go by the second channel.
  - **Customers:** push for normal notices; urgent notices (an allergen or diet change) also by SMS, because the app may not be open; sign-in codes by SMS to the verified phone, with email as the alternative.
  - **Cooks and riders:** push in her app first and SMS as the fallback. Cooks and riders may be low-tech users (my inference from D-003, not a stated fact), so I suggest asking a few of them what they actually read, as with the "ready" mark (OQ-025).
  - **Finance:** in the app, plus email.
- **Keep SMS for what needs it:** sign-in codes, urgent notices and fallbacks, because each message costs money. The per-message cost and any budget are the client's.
- **Retries and codes:** retry a small number of times with growing waits; a sign-in code lives for minutes, not hours, is used once, and has limited attempts. The numbers belong in M1 settings and are for the client and the security review, not for me.
- **Dependency to note:** if the customer app turns out to be web-only, push is weaker, so SMS and email matter more. This is tied to OQ-022.

**Still open (client)**
- The channels per audience, the provider, the budget and the languages.
- Whether a messaging app is wanted as well.

**Impact**
- M8's routing stays configuration, so the client's choice changes no module (M8-DEC-003).
- T-M8-003 and TC-M8-04 can be defined; TC-M8-15 depends on the provider.

---

## 2. OQ-094 (M8-F-002): urgent notices, "delivered" and an unreachable customer

**Approved basis**
- DEC-021: an allergy or Jain wrong meal is a safety incident. DEC-023 / M3-FR-16: a change that adds or alters an allergen or diet tag sends an urgent notice to customers with a restriction who have that day's meal, and operations may approve an exception for them through the existing route (BR-013).
- M6-FR-11 / M6 W7: a safety incident raises an urgent alert to operations.

**Recommendation**
- **What "delivered" means:** the channel's delivery report (the device or provider says it arrived). A read cannot be forced, so for an allergen change I recommend one extra step: the notice asks the customer to confirm ("Got it"). An unconfirmed notice is treated as not delivered for this purpose.
- **When operations steps in:** if the notice is not delivered or confirmed by a set time, M8 tells operations. The time is a setting in M1, expressed relative to the lunch deadline and always earlier than the meal, so the customer can still act. Its value is the client's.
- **What operations does with an unreachable customer:** call her. If she still cannot be reached, operations chooses between keeping the meal with the change, swapping it for a meal that fits her restriction, or skipping it without charge through the existing exception route (BR-013). This uses an approved route and adds no new rule.
- **Safety incidents already happened:** the target is operations, not the customer. The alert goes on two channels and stays open until an operations user acknowledges it in M6.
- **Wording:** how an unconfirmed notice is described to customers is for the client and its legal adviser (OQ-039, OQ-095).

**Still open (client)**
- The escalation time, whether customer confirmation is wanted, and the operations policy.
- Customer-facing wording.

**Impact**
- AC-M8-07 and TC-M8-07 gain a "confirm" step; T-M8-008 can be defined.
- M3-FR-16 only says a notice is sent; adding "confirm" is a small M8-side addition and M3 stays as it is.

---

## 3. M8-DEC-004 and the new M1 contact read (M8-F-007, M8-F-008)

**Approved basis:** DEC-018 kept M8 as a separate module "until the design stage". M6's specification (Gate A approved) gives M6 the alert inbox and the alert state. M1's specification (Gate A approved) holds the account's phone and email but has no operation that lets another module read them.

**Recommendation**
- **Approve M8-DEC-004:** M6 owns the alert and its state; M8 only delivers the message that points to it. Keep M8 separate rather than merging it into M6, because M1, M2, M3 and M7 also send notices, so one shared delivery service is simpler than each module sending its own.
- **Approve a new M1 operation, GetContactDetails:** read-only, only M8 may call it, and it returns the phone, the email and the language of an account, and nothing else. No other module ever sees contact details. This is a change after M1 Gate A, which I would record in M1's review.

**Still open (client):** none beyond the channels (OQ-093).

**Impact:** after confirmation M1 gets one logical operation, one test and one task; `M8-F-007` and `M8-F-008` close as working assumptions.

---

## What I would do if you confirm
Record the three items as working assumptions in `DECISIONS.md`, mark M8-F-001, M8-F-002, M8-F-007 and M8-F-008 resolved as working assumptions, update the M8 requirements, spec, design, tests and tasks, add GetContactDetails to M1 (noted as a change after Gate A), and mark OQ-093 and OQ-094 Partly answered. The client still has to confirm.

## Proposed recommendations for open questions (recorded 2026-12-21)

The full recommendations live in the project `OPEN_QUESTIONS.md`, section "Proposed recommendations for the Open questions", and are not copied here. They are working assumptions (DEC-035), not approved rules, and the client has not confirmed them. Questions that affect this module: OQ-036, OQ-076, OQ-095, OQ-096, OQ-097.
