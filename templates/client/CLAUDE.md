# {{CLIENT_NAME}}: Project Instructions (Level 2)

Extends the global FDE instructions (`C:\Users\dhanashree.naykodi_c\Desktop\FDE-Workspace\CLAUDE.md`). Fixed rules there always apply.
This project's files are private to this client. Never use information from any other client here.

## Client in one paragraph
<!-- 2-3 lines. Details live in PROJECT_CONTEXT.md; do not repeat them here. -->

## Read first (in this order)
1. `PROGRESS.md` and the latest entry in `conversations/SESSION_LOG.md`
2. `PROJECT_CONTEXT.md`
3. `REPOSITORY_MAP.md` and `DEPENDENCIES.md` (before touching any repo)
4. `OPEN_QUESTIONS.md` (before making any assumption)
5. The relevant `modules/<module>/` documents

## Project rules
- Discovery statements are `Candidate`, not rules, until the user confirms them. Record confirmations in `DECISIONS.md`.
- Original files in `discovery/raw/` are never edited.
- Repos live in `repos/` (git-ignored) or at the path given in `REPOSITORY_MAP.md`. Open only the repo a task needs.
- Modules are defined only after requirements analysis and user approval of the module list.

## Tooling for this project (see `.claude/settings.json`)
- Superpowers plugin: disabled. Postman plugin: disabled until API development starts.
- Agent tool blocked (no subagents).

## Session routine
Start: follow "Read first". End: user runs `/fde-session-close`.
