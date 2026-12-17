---
name: fde-onboard-repo
description: Use to register a client repository in an FDE project (repository map, dependencies, optional repo-level CLAUDE.md) after analysing it read-only. Run from the client folder as /fde-onboard-repo <path or name>.
disable-model-invocation: true
---

# Onboard a Repository

## Steps
1. Confirm the active client. Ask for the repo's path (existing repo) or confirm it is a NEW repo the user has approved creating. Never create placeholder repos.
2. **Read-only analysis** of that repo only: structure, stack, how to build/test/run, conventions, API contracts, existing docs and `CLAUDE.md`. Do not modify it.
3. Add a row to `REPOSITORY_MAP.md` (responsibility, technology, location, whether it has its own CLAUDE.md, modification approved? = No).
4. Add known cross-repo links to `DEPENDENCIES.md`. Mark unknowns as questions in `OPEN_QUESTIONS.md`.
5. If the repo has no `CLAUDE.md`, draft one from `<WS>\templates\repo\CLAUDE.md` and **show it to the user**. Write it into the repo only after the user approves modifying that repo. If the repo already has one, do not change it; link to it.
6. New repos should live in `repos\<name>` (git-ignored by the client docs repo). Existing repos may stay where they are; record the path.
7. Update `PROGRESS.md`.

## Rules
- Do not modify an existing repository without approval.
- Repo-level files hold only how the code is built; project facts stay in the project docs.
