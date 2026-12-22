# Dabba: Draft Rule Proposals (Proposed)

Last updated: 2026-12-20. **Everything here is `Proposed`, drafted by Claude at the user's request. Nothing is a business rule until the user confirms it in chat.**
No amount, percentage or time limit is invented: values stay as `[parameter]` (configurable, DEC-005).
When the user chooses an option, the chosen wording moves into `business-rules.md` and this file records the choice.

---

## Proposal 1: Late cancellation and ingredient cost (OQ-005)

**Chosen by the user, 2026-12-20: option D with the platform bearing the cost of an approved exception (DEC-010). The draft wording became BR-012 and BR-013. Decisions 2 and 3 below stay open as OQ-037.**

### What is already known
- The customer pays only for meals they receive (D-009; BR-001, user answer to OQ-005).
- Skip, pause and redirect are accepted only before the cutoff; the cutoff is configurable (BR-002, Approved).
- The call asked, without answering: "who pays for the sabzi" when a customer cancels after the cook has bought ingredients (D-008, EC-002).
- The pilot lost cooks when they were overloaded (D-013), so cook goodwill matters. The call also said the rule must not be so strict that customers leave (D-005..D-007).
- Cooks are paid weekly with configurable deductions (BR-005, Approved).

### Situation
A customer asks to skip, pause or redirect **after** the cutoff. The cook has probably already bought ingredients or started cooking.

### Options
| Option | After the cutoff... | Customer pays | Cook ingredient cost borne by | Fits "pay only for meals received" | Risk |
|---|---|---|---|---|---|
| A | The request is accepted. The meal is not made or not delivered. | Nothing | The cook | Yes | Cooks lose money; she may leave. |
| B | The request is accepted. | Nothing | The platform (pays the cook an amount of [parameter]) | Yes | The platform pays for every late request; cost grows with scale and abuse. |
| C | The request is accepted, but the customer is charged [parameter] for the meal. | [parameter] | Nobody (the cook is paid) | No, unless BR-001 is changed to allow it | Customers may leave; contradicts the stated principle. |
| D | The request is not accepted as a skip. The meal is still prepared and delivered, and counts as received. The operations team may approve an exception (for example sudden fever, EC-001). | The meal price, unless an exception is approved | For an approved exception: the cook or the platform, as chosen (A or B) | Yes: the meal is delivered, so it is received | Customers may feel the cutoff is strict. The exception process needs an owner. |

### Recommendation (Proposed)
**Option D**, with the cost of an approved exception borne by the platform (B). Reasons:
- It keeps BR-001 literally true: nobody is charged for a meal they did not receive, and the cook is not left with the loss.
- The exception route covers the fever case (EC-001) without making the cutoff soft for everyone.
- It protects cooks, which the pilot showed matters.
The alternative is D with the cook bearing exception costs (A). It costs the platform nothing but puts the risk on cooks.

### Draft wording of the rule (if D + B is chosen)
BR-001a: After the cutoff, a skip, pause or redirect request is not accepted as a skip. The meal is prepared and delivered and counts as received.
BR-001b: The operations team may approve an exception. For an approved exception the customer is not charged for the meal, and the platform pays the cook [parameter] towards the ingredient cost.

### Decisions needed from you
1. Choose A, B, C or D (or a variant).
2. If D: who bears an approved exception's cost (cook or platform), and how much is paid (a fixed amount, the meal price, or the ingredient cost claimed)?
3. Who in the operations team can approve an exception, and is there a limit per customer?

---

## Proposal 2: Compensation by cause (OQ-009)

**Chosen by the user, 2026-12-20 (DEC-012): 1A remedy first; late meal fixed credit [parameter] (2b); wrong meal replacement, else not charged (W2); credit to the advance balance only; rider-caused cost borne by the platform (3a); reporting window [parameter] hours plus a photo for wrong-meal reports (P1); any operations user decides the cause with a lead reviewing contested cases (5c); the cook marks meals "ready" (6a). The structure below became BR-008 and BR-014 to BR-017. Wording changed from the draft: BR-008c is split into BR-016 and BR-017, and the reporting window is new (BR-015). Open: OQ-038 to OQ-040, OQ-037 (lead role).**

### What is already known
- Compensation depends on the issue and on who caused it: cook, rider or platform (BR-008, user answer to OQ-009).
- The issues named in the call are: food late, food wrong, food not delivered (D-026; REQ-013).
- "Fair" was the word used; rider and kitchen each blame the other (D-027, EC-008).
- Deductions from cook payouts are configurable (BR-005, Approved).
- Rider payment and employment were not discussed. A late meal's remedy and amounts were not discussed.

### Proposed structure
**1. Remedy for the customer, by issue** (the same whoever caused it; the customer should not wait for a fault decision)

| Issue | Remedy to the customer | Amount |
|---|---|---|
| Not delivered | The meal is not charged (BR-001); the customer's balance is credited for it | The meal price |
| Wrong meal | The meal is not charged, or a replacement is sent if time allows | The meal price, or [parameter] |
| Late meal | Credit of [parameter] | [parameter] |

**2. Who bears the cost, by cause**

| Cause | Cost borne by |
|---|---|
| Cook (for example food not ready, wrong food) | The cook: deducted from her weekly payout (a configured deduction, BR-005) |
| Rider (for example late pickup or drop) | Undecided: the platform, or a deduction from the rider. Rider pay was not discussed. |
| Platform (for example a system error, a wrong allocation) | The platform |
| Customer (for example wrong address, nobody to receive) | The customer: no compensation |

**3. Deciding the cause (EC-008)**
- The cause is decided by the operations team. It uses the times the apps record: the cook marks the meal ready, the rider marks the pickup, the rider marks the delivery or the reception handover, and the customer's complaint.
- Both the cook and the rider may reply before the decision. If the records do not settle it, operations decides.
- The decision and the evidence are stored.

### Draft wording of the rule (if this structure is chosen)
BR-008a: When food is late, wrong or not delivered, the customer receives the remedy for that issue, whoever caused it.
BR-008b: The cost of the remedy is borne by the party that caused the issue: cook, rider, platform or (for customer-caused issues) the customer.
BR-008c: The operations team decides the cause using the times recorded by the apps and the parties' replies, and stores the decision.

### Decisions needed from you
1. Is it right that the customer gets the remedy first and the fault is decided afterwards?
2. Amounts: the remedy for a late meal and for a wrong meal (a fixed credit, a percentage, or none).
3. Rider-caused issues: does the platform bear the cost, or is it deducted from the rider? How are riders paid (employees, partners, per delivery)?
4. How long does a customer have to report an issue, and is a photo or other evidence needed?
5. Who in the operations team makes the final decision on a disputed cause?
6. Are cook-marked "ready" times acceptable to the cooks as evidence? They are an extra step for the cook.

---

## Effect on other items
- Accepting Proposal 1 would let BR-001, AC-002 and EC-002 move forward, and a criterion for after-cutoff behaviour can be drafted.
- Proposal 2 accepted (DEC-012): REQ-013, BR-008 and EC-008 are Approved, and criteria AC-019 to AC-025 are drafted (Proposed).
