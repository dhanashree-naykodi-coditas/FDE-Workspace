# Code Quality and Maintainability Review

- [ ] Code does what the spec says (check against `spec.md` and acceptance criteria), nothing extra.
- [ ] Follows the repo's conventions (`<repo>/CLAUDE.md`); consistent naming and structure.
- [ ] Simple and readable; no dead code, no copy-paste duplication, no premature abstraction.
- [ ] Errors handled explicitly; no swallowed exceptions; useful log messages.
- [ ] Inputs validated; no secrets or personal data in code or logs.
- [ ] Authorisation checks present where required.
- [ ] Tests added or updated, and passing; edge cases covered.
- [ ] No unnecessary new dependencies; any new one is justified.
- [ ] Database/API changes match the approved `design.md`; deviations recorded in `implementation-notes.md`.
- [ ] Docs updated (`tasks.md`, `tests.md`, repo docs).
- [ ] Findings recorded in `review.md` with severity and resolution.
