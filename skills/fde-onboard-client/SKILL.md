---
name: fde-onboard-client
description: Use to create a new client project workspace from the FDE templates (folders, CLAUDE.md, coordination documents, conversation tracking, per-client Claude settings, git repo). Run as /fde-onboard-client <client-name>.
disable-model-invocation: true
---

# Onboard a New Client

Works from the workspace root `<WS>` (see global CLAUDE.md). The client folder is `<WS>\clients\<slug>` (lowercase, hyphens).

## Steps
1. Ask the user for: client name, one-line description, source material (transcript/notes) if any. Do not invent anything else.
2. Confirm the slug and that `<WS>\clients\<slug>` does not exist. Do not overwrite.
3. Copy `<WS>\templates\client\` to `<WS>\clients\<slug>\`; replace `{{CLIENT_NAME}}`, `{{CLIENT_SLUG}}`, `{{DATE}}`. Create `.gitkeep` in `discovery\raw`, `discovery\transcripts`, `modules`, `conversations\archive`, `repos`.
4. Check `.claude\settings.json` is present (Superpowers off, Postman off, Agent and Workflow denied).
5. Fill `CLAUDE.md` and `PROJECT_CONTEXT.md` with only facts the user gave.
6. `git init` in the client folder; first commit "Initialise <client> workspace".
7. If source material exists, run `/fde-discovery-analysis`.
8. Tell the user: launch Claude from `<WS>\clients\<slug>` for this client; `/fde-session-close` at the end.

## Rules
- Never copy anything from another client's folder.
- Global files and other clients are not modified.
