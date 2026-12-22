# M1 Platform Foundation: Research (recommended defaults for the three High findings)

Status: **All three recommendations were confirmed by the user in chat on 2026-12-20 as working assumptions (DEC-019).** They are not yet confirmed by the client; the "still open" items remain open. The text below is the original recommendation and is kept as written. Each section separates:
- **Approved basis**: what approved project items already say (cannot be changed here).
- **Recommendation**: my suggested default, from least privilege and common practice. Marked R-xxx.
- **Still open**: what only the client or the user can answer, and what stays blocked until then.

Findings: `review.md` (`M1-F-001`, `M1-F-002`, `M1-F-003`). Questions: `OPEN_QUESTIONS.md`.

---

## 1. OQ-042: who may see which customer and cook information (M1-F-001)

**Approved basis**
- REQ-026 / AC-007 (Approved): access is role-based; authorised operations users can see customer and cook information; any other role is denied.
- REQ-004 / REQ-021 / AC-004 (Approved): customers record allergies and preferences; the cooks concerned can see them.
- REQ-008, REQ-024 (Approved): riders pick up and deliver, and may hand over at reception. These need some delivery information, but no approved item says which fields.

**The conflict:** read literally, AC-007 denies the cook her allergy view and the rider the address. Two approved items disagree, so only the user can settle it.

**Recommendation (need-to-know, only while the meal is assigned)**
| Role | R-042 recommended visibility | Not shown |
|---|---|---|
| Customer | Own account, subscription and orders. The cook's public profile: name, menu, ratings. | Cook's phone or exact kitchen address (R-042-1; exact address or area is for OQ-024) |
| Cook | For meals allocated to her: customer display name, meal and quantity, allergies and preferences (approved). | Phone, email, full address, payment data, other subscriptions, customers not allocated to her |
| Rider | For her assigned deliveries: customer display name, delivery address, handover instruction; pickup kitchen and cook name. A way to reach the customer for the delivery, preferably without showing the number. | Allergies and preferences, payment data, unassigned deliveries |
| Operations user / lead | All customer and cook information (approved). | Payment card or bank details (M7; not decided) |
| Finance | Not decided (OQ-031). | |

- R-042-2: access ends when the assignment ends (meal delivered or reallocated); history windows are a value to set later.
- R-042-3: amend the wording of AC-007 so it reads "beyond the task-based visibility listed in the M1 spec". This is a change to an Approved item and needs the user's confirmation. It would be recorded in `DECISIONS.md`, not by me.

**Still open:** the exact fields per role (client: Aniruddha, Rahul, Mitul); how a rider reaches a customer; kitchen address or area (OQ-024).
**Impact if unresolved:** AC-007 contradicts AC-004 and REQ-008; TC-M1-03 and TC-M1-05 stay held; T-M1-003 stays blocked; the M2, M3 and M5 specs cannot define screens or data. Stays High.

---

## 2. OQ-044: sign-in and account creation (M1-F-002)

**Approved basis:** REQ-001 (four separate interfaces). Nothing approved says how people sign in. BR-007 (phone and email identity) is only Proposed and held. The client has not been asked.

**Recommendation**
| Item | R-044 recommended default | Reason |
|---|---|---|
| Customer sign-up | Self sign-up with a one-time code sent to the phone, and the email address verified with a link | Proves the phone and email actually belong to the person, which the BR-007 proposal needs. No password to forget. |
| Cook and rider accounts | Invite-only: created or approved by operations, not open sign-up. Same phone-code sign-in. | They handle other people's food, addresses and pay; operations already manages cooks (D-016, D-030). |
| Operations accounts | Created by an administrator only. A second step at sign-in beyond the phone code or password. | They see all personal data and may change money-related values. |
| Sessions | Stay signed in on a phone until sign-out or revoked; operations sessions end when idle. Lifetimes are values to set at design. | Convenience for field users; stricter for the high-privilege role. |
| Lost phone or email | Changing the phone or email needs a code at the new one; if the old one is lost, operations verifies the person and the action is recorded. | Avoids account takeover through recovery. |
| Abuse | Limit code requests and failed attempts. | Standard protection against guessing and message abuse. |
| Deactivation | An administrator can deactivate any account; access stops at the next request (M1-EC-06). | Needed for cooks or riders who leave (OQ-046 for the rest). |

Alternatives: email and password for everyone (more password resets, weaker proof of the phone); a sign-in service from a third party (not discussed, adds a dependency). Both are acceptable if the client prefers; the choice needs the client's answer.

**Still open:** the client's preference; whether cooks and riders are vetted before getting an account and by whom; the countries and phone systems involved; the technology (architecture stage).
**Impact if unresolved:** W1 stays undefined; T-M1-001 blocked; the one-trial check (BR-007, AC-003) and AC-M1-11 stay held; the security review cannot pass. Stays High.

---

## 3. OQ-032: who may change parameters and roles; audit, availability, retention (M1-F-003)

**Approved basis**
- REQ-027 / DEC-005 (Approved): the listed values are configurable, not hard-coded. Who may change them is explicitly left open.
- BR-016 (Approved): who is the lead is "a configured assignment".
- BR-011 (Approved): the books must reconcile at month end, so changes that move money must be explainable.

**Recommendation**
| Item | R-032 recommended default |
|---|---|
| Who changes parameters and roles | A small named set of operations users holding an administrator permission (starting with the operations team of about three, D-030). Nobody else. Whether this is a permission of operations users or a separate role: OQ-043. |
| Two-person approval | For money-related values (late credit, payment to the cook for an exception, payout day and deductions, platform charges, customer plans, referral reward), a second authorised person approves before the value takes effect. Operational values (working days, lunch deadline, cutoff) need one authorised user and the record. The split of the groups needs the owner's confirmation. Alternative: single approval for all, simpler for a 3-person team but one slip or misuse changes money outcomes. |
| Own changes | Nobody approves their own change or assigns themselves a role. |
| Record of changes | Append-only: who, what, when, old value, new value (already M1-FR-010). Recommended addition: record refused attempts and each operations view of customer or cook personal data (who, which record, when; no personal data in the log). Not yet a requirement; adding it needs the user's confirmation. |
| Lunch-hour availability | Access checks and parameter reads must work through the lunch window; maintenance outside it. The figure and the window hours are the client's to give. |
| Retention | Keep money-related and change records as long as finance and the law require; keep personal data only as long as needed. Periods and the applicable law are not known. |

**Still open:** the people or role; whether to require two approvers; the availability figure; retention periods; the applicable data-protection law (Aniruddha, Shatakshi, and a legal contact if any).
**Impact if unresolved:** M1-FR-011, AC-M1-08, T-M1-007 and TC-M1-11 stay blocked; a single mistaken or malicious change can alter cutoffs, credits or payouts without a second check; Gate B stays blocked (High).

---

## 4. What the user needs to decide (in chat)
1. Is AC-007 reworded as in R-042-3, and is the table in section 1 the starting visibility (to be confirmed with the client)?
2. Is the recommended sign-in model in section 2 the working assumption until the client answers?
3. Is the authority model in section 3 (named administrators, two-person approval for money-related values, extra logging) the working assumption?
Approving these as working assumptions would turn them into decisions; they would be recorded in `DECISIONS.md` and the M1 documents updated. Until then they stay Proposed.

## Proposed recommendations for open questions (recorded 2026-12-21)

The full recommendations live in the project `OPEN_QUESTIONS.md`, section "Proposed recommendations for the Open questions", and are not copied here. They are working assumptions (DEC-035), not approved rules, and the client has not confirmed them. Questions that affect this module: OQ-043, OQ-045, OQ-046, OQ-047.
