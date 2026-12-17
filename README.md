# FDE Workspace

A reusable environment for Forward Deployed Engineer work with Claude Code: many clients, many repos per client, specification-driven development, persistent session records.

## Layout
```
FDE-Workspace/              Level 1: global (this git repo; contains NO client data)
├─ CLAUDE.md                global instructions
├─ standards/               methodology, lifecycle, engineering standards, checklists/
├─ templates/               client/  module/  repo/  session-archive.md
├─ skills/                  source of the fde-* skills
├─ reference/               general technical notes
└─ clients/                 git-ignored; one folder (and one git repo) per client
   └─ <client>/             Level 2: project docs, discovery, modules, conversations
      └─ repos/<repo>/      Level 3: independent git repos (git-ignored by the client repo)
```

## Starting a session
Always start Claude from the client folder, so only that client's context loads:
```powershell
cd C:\Users\dhanashree.naykodi_c\Desktop\FDE-Workspace\clients\dabba
claude
```
Claude loads the global `CLAUDE.md` (parent folder) plus the client's `CLAUDE.md`. A repo's own `CLAUDE.md` loads when Claude works inside that repo.

## Resuming
- `claude --continue` reopens the latest session for this folder; `claude --resume` shows a list.
- If native history is gone, start fresh: Claude reads `PROGRESS.md` and the latest `conversations/SESSION_LOG.md` entry.

## Ending a session
Run `/fde-session-close` (or `/fde-session-close handoff`). It writes the session archive, log entry and index row, updates progress, and commits the client repo (no push).

## Onboarding
- New client: from this folder run `/fde-onboard-client <name>`.
- New repo in a client: from the client folder run `/fde-onboard-repo <path or name>`.
- New skill: add `skills/fde-<name>/SKILL.md`, then link it into `~/.claude/skills/` (see below).

## Skills
The `fde-*` skills live here and are linked into `~/.claude/skills/fde-*` (Windows junctions) so Claude finds them from any client folder:
```powershell
New-Item -ItemType Junction -Path "$env:USERPROFILE\.claude\skills\fde-<name>" -Target "C:\Users\dhanashree.naykodi_c\Desktop\FDE-Workspace\skills\fde-<name>"
```

## Per-client Claude settings
Each client has `.claude/settings.json` (from `templates/client/`): Superpowers off, Postman off until API development, Agent and Workflow tools denied. Other projects are unaffected.

## If this folder moves
The workspace path appears in the global `CLAUDE.md`, the client `CLAUDE.md` files, this README, and the skill junctions. Update those.
