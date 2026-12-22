# Dabba: Project Instructions (Level 2)

Extends the global FDE instructions (`C:\Users\dhanashree.naykodi_c\Desktop\FDE-Workspace\CLAUDE.md`). Fixed rules there always apply.
This project's files are private to this client. Never use information from any other client here.

## Client in one paragraph
Dabba is a marketplace that connects home cooks with office workers and students who want home-cooked daily meals on a monthly subscription. Four applications are wanted: customer, cook, rider, and operations team. Everything below the call transcript is still `Candidate` (see `PROJECT_CONTEXT.md`).

## Read first (in this order)
1. `PROGRESS.md` and the latest entry in `conversations/SESSION_LOG.md`
2. `PROJECT_CONTEXT.md`
3. `REPOSITORY_MAP.md` and `DEPENDENCIES.md` (before touching any repo)
4. `OPEN_QUESTIONS.md` (before making any assumption)
5. The relevant `modules/<module>/` documents

## Project rules
- Everything stated in the discovery call is `Candidate`, not a rule, until the user confirms it. Record confirmations in `DECISIONS.md`.
- `discovery/raw/` holds the original files and is never edited. The working transcript is `discovery/transcripts/dabba-discovery-call-01.md` (statement IDs `D-001`..`D-037`).
- The call date is `Unknown`. Do not guess it.
- The transcript is auto-generated and contains suspected errors (for example "permission" for commission, "launch" for lunch, "writers" for riders). Do not treat the suspected meanings as fact; they are listed in the transcript header and in `OPEN_QUESTIONS.md`.
- Two stated launch scales conflict (15 vs 50 cooks). Do not pick one (`OQ-002`).
- No repositories exist yet. Do not assume any technology. Modules are defined only after requirements analysis and user approval of the module list.
- Repos will live in `repos/` (git-ignored) or at the path given in `REPOSITORY_MAP.md`. Open only the repo a task needs.

## Tooling for this project (see `.claude/settings.json`)
- Superpowers plugin: disabled. Postman plugin: disabled until API development starts (enable it then, in this file's settings, with the user's approval).
- Agent and Workflow tools blocked (no subagents).

## Session routine
Start: follow "Read first". End: user runs `/fde-session-close`.
