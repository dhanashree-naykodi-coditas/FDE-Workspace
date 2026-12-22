# M7 Payments and Finance: Decisions

Status: Draft · Last updated: 2026-12-21 · Owner of facts: module-level decisions and the reasons

These are my proposals. Project decisions are in `DECISIONS.md`. A module decision becomes Approved only when the user confirms it in chat.

| ID | Decision | Alternatives considered | Reason and cost | Status | Approved by |
|---|---|---|---|---|---|
| M7-DEC-001 | One append-only ledger; a balance is the sum of entries; a mistake is corrected by a reversing entry. | A stored balance that is updated in place. | The books must reconcile and be explainable entry by entry (BR-011). Cost: a balance is computed, and reversals add entries. | Proposed | |
| M7-DEC-002 | M7 applies the remedy and cost bearer M6 sends and computes the amount from M1 values; it never decides a cause or a remedy. This closes `M6-F-009` as a proposal. | M6 computes amounts. | Money and reconciliation belong in one place (BR-011, M6-DEC-005). Cost: M6 and M7 must agree the contract. | Proposed (working assumption, DEC-031) | |
| M7-DEC-003 | Every instruction carries an action key and is applied once. | Rely on the sender not to repeat. | Messages can repeat; double payment is the worst outcome (BR-014). Cost: M7 stores keys and results. | Proposed | |
| M7-DEC-004 | Amounts are whole numbers in the smallest unit of one currency from M1. | Decimals. | Exact sums and reconciliation (M7-NFR-02). Cost: conversion at the screens. | Proposed | |
| M7-DEC-005 | The customer pays an advance into a balance; each meal received draws its price from the balance; a skipped or not-charged meal draws nothing. | Charge the whole period up front and refund for each skip. | Matches AC-002 and BR-001 (pay only for meals received) with the fewest moving parts. Cost: depends on what a customer pays per meal (OQ-087); "credited" for a not-charged meal needs one meaning. | Proposed (working assumption, DEC-031) | |
| M7-DEC-006 | A cook-caused cost is a deduction at the next payout; a contested one is held and not deducted. | Deduct at once and refund if upheld. | Approved rule AC-032 already says held is not deducted. Cost: the deduction waits. | Proposed (follows AC-032) | |
| M7-DEC-007 | The platform should not store card details; the way payments are taken is for the architecture stage. | Store card details in the platform. | Lowers security and compliance risk. Cost: depends on a provider (OQ-088). | Proposed (working assumption, DEC-031) | |
| M7-DEC-008 | For every meal M7 keeps two separate amounts, the customer charge (plan in M1) and the cook earning (her price that day); the platform's share is derived. | One price for both, with a fixed margin. | The price relationship is still undecided (OQ-087, BR-010); this keeps the ledger unchanged whichever model the client picks. Cost: two amounts to explain on screens. | Proposed (working assumption, DEC-031) | |
| M7-DEC-009 | A delivered meal is charged even if the balance goes negative; finance is alerted; renewal is only by a new advance. | Stop deliveries at a zero balance. | BR-001 and the customer's lunch come first. Cost: the platform may carry a small amount owed. | Proposed (working assumption, DEC-031) | |
