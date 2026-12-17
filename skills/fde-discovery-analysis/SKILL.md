---
name: fde-discovery-analysis
description: Use when a client discovery call transcript, meeting notes or stakeholder discussion needs to be preserved, structured and analysed for an FDE project. Produces statement IDs, stakeholders, candidate requirements and open questions without inventing anything.
---

# Discovery Call Analysis

Resources: `<WS>` is defined in the global CLAUDE.md. Work only inside the active client folder.

## Steps
1. **Preserve.** Copy the original file to `discovery/raw/` unchanged (mark read-only). Never edit it.
2. **Make a working copy** in `discovery/transcripts/<name>.md`: keep the words verbatim, one block per speaker turn, each with an ID `D-NNN`, timestamp and speaker. Record the call date, or `Unknown`; never guess.
3. **List suspected transcription errors** (auto-transcripts garble words) in a separate table at the top: the written word, the suspected meaning, status "unconfirmed". Do not change the verbatim text.
4. **Stakeholders.** Update `discovery/stakeholders.md`. Mark roles inferred from the conversation as "inferred".
5. **Extract candidates**, each citing `D-` ids and with status `Candidate`:
   - requirements → `requirements/business-requirements.md`
   - business rules → `requirements/business-rules.md`
   - edge cases raised by speakers → `requirements/edge-cases.md`
   Use the speakers' meaning only. Do not add anything they did not say.
6. **Open questions.** Log every ambiguity, contradiction (for example two different numbers), missing detail and topic the call did not cover in `OPEN_QUESTIONS.md`, with the `D-` source.
7. **Update** `PROJECT_CONTEXT.md` (facts only) and `PROGRESS.md`.
8. Show the user a short summary: what was extracted, what is unclear, suggested follow-up questions for the next call (Proposed).

## Rules
- Never convert an unresolved discussion point into an Approved rule.
- Stakeholders who did not speak are not represented: say so.
