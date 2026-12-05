# Handoff actions

- **List / inspect:** read project-scoped records, summarize active state and next action; no writes.
- **Start:** check for an existing record for the same task. Start a new record only when requested and not a duplicate. Choose a stable, descriptive key that is not already used.
- **Resume / prompt:** select the exact task. Recheck the target, references and evidence. Provide the first safe action or a paste-ready continuation prompt. Do not advance state because you read it.
- **Pause:** save the current unfinished stage and one concrete next action.
- **Next:** record what actually completed, then advance to the next unfinished stage. If a promised check did not run, mark it unrun; don't invent a result.
- **Done:** close only the selected task and retain the record. Completion of the handoff is not proof of release or downstream acceptance.

## Minimal record

Title and stable key; status (active / paused / done); goal and non-goals; current stage; target (project-relative workspace and branch/revision when useful); settled decisions and where to verify them; observed checks and their outcome; skipped or blocked checks; next concrete action; last update. Timestamp may be useful, but never use it instead of the actual target or result.
