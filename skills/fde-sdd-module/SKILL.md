---
name: fde-sdd-module
description: Use to create, advance, review or update a module's specification-driven documentation set (plan, requirements, spec, design, tasks, tests, review) in an FDE client project, enforcing gates before any implementation.
---

# SDD Module Documentation

Method: `<WS>\standards\sdd-methodology.md` (17 steps, Gates A/B/C). Templates: `<WS>\templates\module\`.

## Start a module
1. Confirm the module is in the user-approved module list and note its dependencies (`DEPENDENCIES.md`). If not approved, stop and ask.
2. Create `modules/<module-name>/` from the 7 templates (replace `{{MODULE}}`, `{{DATE}}`). Add optional files (`research`, `decisions`, `implementation-notes`, `deployment`) only when needed.
3. Work the steps in order: plan → requirements → spec → design → tests → tasks. After each, tell the user what changed and what is unresolved. Link project-level items by ID; do not copy them.
4. Run reviews (requirements, architecture, security, UX) using the checklists in `<WS>\standards\checklists\`. Record findings in `review.md` with severity.
5. Add rows to the client `TRACEABILITY.md`. Run the gap checks.
6. **Gate B:** present the review summary. Only after the user approves, record it in `review.md` and set Status to Approved.

## Implement and finish
- Implement only after Gate B, in dependency order, task by task. Update `tasks.md` status as you go. Deviations → `implementation-notes.md` and update spec/design if behaviour changed.
- Run tests, record results in `tests.md`, run `/fde-code-review`.
- **Gate C:** Definition of Done met and user accepts → mark complete; update `PROGRESS.md`.

## Update an existing module
Follow change control: requirements → spec → design → tasks → tests → review, then `DECISIONS.md` and `PROGRESS.md`.

## Rules
- Never code before Gate B. Never pass a gate with an open Critical finding.
- One owner per fact; keep each file focused on its responsibility.
