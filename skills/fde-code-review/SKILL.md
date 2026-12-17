---
name: fde-code-review
description: Use to review code changes in a client repository against the approved spec, design, repo conventions and quality checklist before a module is marked done.
---

# Code Review

## Steps
1. Read the module's `spec.md`, `design.md`, `tasks.md`, and the repo's `CLAUDE.md` conventions.
2. Review the changed files (use `git diff` in the repo; read-only). Check `<WS>\standards\checklists\code-review.md`.
3. Verify behaviour against acceptance criteria and that tests exist and pass (run them via the repo's documented test command).
4. Check for unapproved deviations from the design and for unnecessary dependencies.
5. Record findings in `review.md` (ID, file/line, severity, fix, status) and deviations in `implementation-notes.md`.
6. Report to the user: blockers first, then improvements.

## Rules
- Review only; do not modify the repo unless the user asks and the change is approved.
- Do not mark Gate C passed with an unresolved Critical/High finding.
