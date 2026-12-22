# Spike S-3: payment gateway (plan only, nothing run)

Status: **Prepared, not started** · Approval: DEC-045 (preparation only) · India provisional (DEC-043) · Candidates: Razorpay (Route), Cashfree (Easy Split), plus one more chosen after the written answers · Facts and sources: `architecture/provider-research.md`.

## Question
Can a gateway collect a monthly advance, keep credits as balance, and pay each cook weekly after deductions, hold contested amounts, and give a file that reconciles every rupee (DEC-031, BR-005, BR-011, M7-FR-23, M7-FR-30)?

## Step 1: written questions for each gateway (to send only with your approval)
1. Are we a merchant of your payment aggregator, with cooks as sellers? What is the eligibility (turnover, entity type) and does a new business qualify at launch (OQ-104)?
2. Can a customer's monthly advance be collected once and settled to cooks later, weekly, rather than per payment? Who holds the money in between and in which account?
3. Can part of an amount be held or its settlement deferred for a contested case, then released or reversed? Any limit on how long?
4. Can a deduction (compensation cost charged to a cook) be netted from her weekly payout? How is it shown?
5. Can a refund or credit be returned to the customer's advance balance without a bank refund, and what do you require from us for it?
6. What does each cook need to onboard (KYC documents, time, fees)? Is the FSSAI number captured?
7. What reconciliation file or report is given (fields, frequency, cut-off)? Can it show collected, refunded, held, settled and fees per order?
8. Fees and settlement timings, in writing (we hold none; research found none).
9. Test mode: which of the above can be tried without going live?
10. Data: where is the data stored, and what do you retain about customers and cooks?

## Step 2: test-mode run (after accounts are approved)
Test data only. Fixed amounts are test values, not business values; limits stay `[parameter]`.
| # | Test | Pass |
|---|---|---|
| 1 | Collect one monthly advance for 3 test customers | Payment recorded once; a repeat webhook changes nothing (M1-FR-021) |
| 2 | Reverse a failed payment | Customer shows no charge; record matches |
| 3 | Onboard 3 test cooks as sellers | Each reaches "active"; failures give a clear reason |
| 4 | Weekly payout run for the 3 cooks with a deduction on one | Cook paid the net amount; deduction visible |
| 5 | Hold one contested amount, then release it, and in a second case reverse it | Held amount not paid; release and reversal both land correctly |
| 6 | Credit returned to advance balance | No bank refund needed, or the gateway states what is needed |
| 7 | Pull the reconciliation file for the week | Totals equal our ledger to the rupee (BR-011) |
| 8 | Webhook failures and delays | Retried, no double effect, our ledger stays correct |

## Decision rule (proposed)
Choose the gateway that passes 1 to 7 with the fewest workarounds and the clearest written answers. If none passes 4, 5 or 7, use the fallback of a payout file from a bank channel (TD-06 B or C) and record it. A failed spike changes the recommendation, not the requirement.

## What I need from you
- Approval to open test-mode accounts (which gateways, whose business details; I will not enter any real business, bank or identity details).
- Approval to send the written questions, or to have you send them.
- An adviser for OQ-104 and OQ-105 when you have one.
