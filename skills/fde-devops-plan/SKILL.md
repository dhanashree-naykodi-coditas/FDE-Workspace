---
name: fde-devops-plan
description: Use to plan environments, CI/CD, deployment, rollback, monitoring and release readiness for an FDE client project or module, keeping infrastructure as simple as the scale allows.
---

# DevOps and Deployment Planning

## Steps
1. Read stated scale, constraints, hosting preferences of the client, and existing tooling in the repos.
2. Propose the **smallest set of environments** that fits (default: dev, staging/UAT, production; add QA only with a reason). 2-3 hosting/pipeline options with trade-offs and cost; recommend one. Status: Proposed.
3. Write `architecture/devops.md` (create when needed): environments, CI/CD flow, config and secrets handling (names only), migrations, monitoring and alerts, backup/restore, rollback, incident process.
4. Module-level needs go to the module's `deployment.md`.
5. Review against `<WS>\standards\checklists\devops-readiness.md`. Record findings in `review.md`.
6. Before a release, fill `releases/RELEASES.md` and get UAT and release approval from the user.

## Rules
- No infrastructure the stated scale does not require.
- Never create cloud resources or run deployments without explicit approval; state what would be created and its cost.
