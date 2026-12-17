---
name: fde-edge-cases
description: Use to systematically find missing information, business-rule gaps and edge cases for a requirement, workflow or module in an FDE project.
---

# Edge-Case Identification

## Steps
1. State the requirement or workflow being examined (cite ids).
2. Walk it through every lens in `<WS>\standards\checklists\edge-cases.md` (timing, failure, concurrency, money, abuse, disputes, roles, data quality, change over time).
3. For each real finding write: situation, who is affected, what is unknown, and a **Proposed** expected behaviour with a reason. Mark source "analysis" (or the `D-` id if a stakeholder raised it).
4. Add to `requirements/edge-cases.md` (project level) or the module's `requirements.md`. Questions that need a client answer go to `OPEN_QUESTIONS.md`.
5. Rank by impact (money, trust, safety, data loss). Show the top items first.

## Rules
- Findings are Proposed, never Approved. Do not decide business outcomes (who pays, how much, how long) yourself; ask.
- Keep the list useful: skip lenses with nothing real to say.
