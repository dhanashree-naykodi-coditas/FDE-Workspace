---
name: fde-architecture-db-design
description: Use to propose and review system architecture, technology choices and database design for an FDE client project or module, with alternatives and reasons.
---

# Architecture and Database Design

## Steps
1. Read approved requirements, `PROJECT_CONTEXT.md`, `REPOSITORY_MAP.md`, `DEPENDENCIES.md`, `DECISIONS.md`. Note stated volumes, constraints and existing technology (prefer what exists).
2. For each significant choice (stack, hosting, data store, integration style, offline strategy) write **2-3 options**: what it is, trade-offs, cost and effort, fit with the team and client. Recommend one with a reason. Status: Proposed.
3. Keep it simple: justify every component. No infrastructure the stated scale does not need.
4. Write project-level design into `architecture/` (create the file when needed: `overview.md`, `technology-decisions.md`, `database.md`, ...). Module-level design goes to the module's `design.md`.
5. Database: entities, relationships, constraints, status fields and transitions, money and time handling, audit trail, migrations, retention. Review with `<WS>\standards\checklists\database.md`.
6. Review with `<WS>\standards\checklists\architecture.md`. Record findings in `review.md`.
7. After the user approves a choice, record it in `DECISIONS.md` (Approved, who, when).

## Rules
- Do not choose a technology for the client silently; present options.
- Mark unknowns as risks or `OQ-` items.
