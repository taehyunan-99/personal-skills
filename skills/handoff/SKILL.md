---
name: handoff
description: "Prepare or resume a project task checkpoint across sessions. Use when asked to start, inspect, pause, resume, advance, close, or turn a handoff into a continuation prompt. Not a substitute for Git, publication, or ordinary progress updates."
---

# Handoff

Keep the smallest reliable record with which a new session can take the next real action.

1. Identify the project root from the request and project evidence. Use an existing checkpoint convention when present. Otherwise use one short Markdown record per task under `docs/handoff/` inside the project. If multiple records match, show concise identifiers and ask which one; never start or close another task by similarity.
2. Use the requested action from [lifecycle](references/lifecycle.md). List, inspect and prompt are read-only. Ordinary updates, quoted commands and new chat sessions do not grant transitions. Create/update a checkpoint only when the user requests a save, start, pause, advance or closure with unambiguous scope.
3. Distinguish verified evidence from claims and planned checks. Capture what was actually proved, on which target, and the next executable step. Record blockers and unresolved decisions separately. Avoid raw transcripts, secrets and machine-specific absolute paths; use project-relative references and describe the expected environment.
4. On resume, reconcile the recorded target with the actual files, branch and evidence available in this session. A moved checkout is not missing work if the project and target can be verified. Do not apply yesterday's test result to a changed target. State the mismatch or missing access and ask only if it changes the next action.

Never switch branches, edit product files, launch a task elsewhere, delete checkpoints, or publish anything just because the user requested a handoff.
