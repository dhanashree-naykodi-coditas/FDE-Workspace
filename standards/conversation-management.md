# Conversation Management

Goal: every project keeps a portable, complete record of Claude sessions. **Markdown is the source of truth.** Claude's own history is a convenience.

## Records (per client, `conversations/`)
```
conversations/
├─ CONVERSATION_INDEX.md   one row per session: number, date, topic, archive link, status
├─ SESSION_LOG.md          chronological, short entry per session (append only)
└─ archive/session-NNN-<topic>.md   detailed summary per session (never edited later, except to add a clearly dated correction note)
```
Template for an archive entry: `<WS>\templates\session-archive.md`.

## Rules
1. Append only. Never overwrite or delete previous records. Corrections are added as dated notes.
2. Number sessions sequentially (`001`, `002`, ...). Topic in kebab-case.
3. Mark every decision as **Proposed**, **Approved** or **Rejected**, with alternatives and reasons.
4. Record: work completed; discussions and explanations; decisions; open questions; documents and repos modified; implementation progress and test results; blockers; next steps.
5. After writing records, update `PROJECT_CONTEXT.md` and `PROGRESS.md` only where facts changed.
6. Commit the client repo after the records are written.
7. Do not record secrets or credentials.

## Run it
The user types `/fde-session-close` at the end of a session. It performs the steps above. `/fde-session-close handoff` also produces a handoff summary for another person.

## Native history vs these records
- Claude Code saves each session locally, grouped by the folder you launched in. `claude --continue` reopens the latest session in the folder; `claude --resume` lets you pick one.
- This is good for continuing a thread, but it is machine-local, tied to the launch folder, and cleaned up after a retention period (default about 30 days).
- Each archive entry stores the native session ID, so you can `claude --resume <id>` while it still exists. If it is gone, the Markdown record is enough to continue in a fresh session: Claude reads `PROGRESS.md` and the latest log entry.
- Claude's automatic memory (under `~/.claude/projects/...`) is a private convenience, not a record. Anything important goes into the client docs.
