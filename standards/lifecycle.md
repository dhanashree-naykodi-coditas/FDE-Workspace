# Delivery Lifecycle (18 stages)

Each stage has outputs and a gate. Do not skip a stage; keep each one proportionate to the project.

| # | Stage | Main outputs (in the client folder) | Gate |
|---|---|---|---|
| 1 | Client discovery | `discovery/raw/`, `discovery/transcripts/`, `stakeholders.md` | transcript preserved, statements IDed |
| 2 | Business understanding | `PROJECT_CONTEXT.md`, glossary | user confirms understanding |
| 3 | Requirement engineering | `requirements/*`, `OPEN_QUESTIONS.md` | Gate A per module |
| 4 | Existing system / repo analysis | `REPOSITORY_MAP.md`, repo notes | only repos needed, approval to modify |
| 5 | Module breakdown, dependencies | module list, `DEPENDENCIES.md` | user approves module list and order |
| 6 | Tech stack and architecture | `architecture/`, `DECISIONS.md` | decisions Approved |
| 7 | SDD documents | `modules/<m>/*` | complete set per module |
| 8 | Reviews and approvals | `review.md` | Gate B |
| 9 | Incremental implementation | code in repos, `tasks.md` status | one module at a time, in dependency order |
| 10 | Continuous testing | unit, integration, regression results in `tests.md` | tests pass per task |
| 11 | Cross-repo integration and E2E | integration test results | contracts verified |
| 12 | Security and performance validation | review records | no unresolved Critical/High |
| 13 | Infrastructure and DevOps prep | `architecture/devops.md` | readiness checklist |
| 14 | CI/CD | pipeline config in repos | pipeline green |
| 15 | Environments | dev, QA, staging/UAT, prod as needed | each environment verified |
| 16 | UAT and release approval | `releases/RELEASES.md` | client and user approve |
| 17 | Production deploy, rollback readiness | deploy + rollback notes | rollback tested or documented |
| 18 | Monitoring, incidents, maintenance | runbook, incident log | ongoing |

Environments: start with the fewest the client needs (usually dev, staging/UAT, production). Add QA or others only when there is a reason. Record the choice in `DECISIONS.md`.
