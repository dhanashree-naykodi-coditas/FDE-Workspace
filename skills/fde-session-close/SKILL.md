---
name: fde-session-close
description: Use at the end of a Claude session in an FDE client folder to write the session records (summary, decisions, log entry, index) and optionally a project handoff. Run as /fde-session-close or /fde-session-close handoff.
disable-model-invocation: true
---

# Session Close and Handoff

Rules: `<WS>\standards\conversation-management.md`. Template: `<WS>\templates\session-archive.md`. **Append only; never overwrite or delete earlier records.**

## Steps (run from the client folder)
1. Confirm the active client (current folder). Find the next session number from `conversations/CONVERSATION_INDEX.md`.
2. Find the native session ID: the newest `.jsonl` file name under `~/.claude/projects/<encoded launch folder>/` (read-only). If unsure, write `Unknown`.
3. Summarise this session: work completed; important discussions and technical explanations; decisions with alternatives and reasons, each labelled **Proposed / Approved / Rejected** (only what the user actually confirmed is Approved); open questions; documents and repos modified; implementation progress and test results; blockers; next steps.
4. Create `conversations/archive/session-NNN-<topic>.md` from the template.
5. Append a short entry to `conversations/SESSION_LOG.md`.
6. Add a row to `conversations/CONVERSATION_INDEX.md`.
7. Update `PROJECT_CONTEXT.md` and `PROGRESS.md` only where facts changed. Add new `OQ-`/`DEC-` rows if the session created them.
8. Show the user the summary and the list of files changed. Then commit the client repo with the message `Session NNN: <topic>` (no push).

## Handoff mode (`/fde-session-close handoff`)
Also write `conversations/archive/handoff-<date>.md`: current state, what was decided and what is only proposed, open questions, how to run/test each repo, next steps, risks. It must let someone else continue without the chat history.

## Rules
- Never record secrets. Never mark something Approved on your own.
- If a record already exists for this session, add a dated correction note instead of editing.
