---
name: fde-api-design-review
description: Use to design or review API contracts (endpoints, events, request/response, errors, auth) between repositories or with external systems in an FDE project, contract-first.
---

# API Design and Review

## Steps
1. Identify provider and consumers from `DEPENDENCIES.md` and `REPOSITORY_MAP.md`.
2. Draft or review the contract in the module's `design.md` (shared contracts also go in `architecture/api/`): operations, schemas with types and limits, errors, auth, idempotency, pagination, versioning, offline/retry behaviour.
3. Check against `<WS>\standards\checklists\api.md`. Trace each operation to a requirement or acceptance criterion.
4. Flag breaking changes and who is affected.
5. Register the contract in `DEPENDENCIES.md` (status Proposed → Approved after the user confirms).
6. Suggest how consumers can build before the provider exists (agreed schema examples, mock responses). Use the Postman tooling only when the project has enabled it for API development.

## Rules
- Finalise shared contracts before dependent modules are implemented.
- Record review findings with severity in `review.md`.
