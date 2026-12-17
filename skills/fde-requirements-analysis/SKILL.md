---
name: fde-requirements-analysis
description: Use to turn discovery material into clear, testable business requirements, business rules and acceptance criteria for an FDE project, and to review them for completeness and consistency before design.
---

# Business and Requirement Analysis

## Steps
1. Read `PROJECT_CONTEXT.md`, `requirements/*`, `OPEN_QUESTIONS.md`, and the relevant `D-` statements.
2. For each candidate item, check it against `<WS>\standards\checklists\requirements.md`: single, testable, sourced, actor named, numbers explicit.
3. Sharpen wording without changing meaning. If sharpening would require a guess, do not guess: add an `OQ-` instead.
4. Detect conflicts and gaps (contradictions, missing actors, missing non-functional needs). Log them in `OPEN_QUESTIONS.md`.
5. Group items into candidate **modules** (Proposed). Show dependencies between them. The module list needs user approval before any module work starts (`fde-sdd-module`).
6. Draft acceptance criteria (Given / When / Then) only for items the user has confirmed; mark them Proposed.
7. Present: what is ready, what is blocked on which `OQ-`, and what you need from the user or client.

## Rules
- Status moves Candidate → Proposed → Approved only with the user's confirmation. Record each confirmation in `DECISIONS.md` or the item's row (who, when).
- Keep project-level registers in `requirements/`; module-specific detail goes to the module, linked by ID.
