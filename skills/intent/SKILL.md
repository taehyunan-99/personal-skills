---
name: intent
description: "Clarify the outcome of a new feature or a meaningful behavior change before implementation. Use for unresolved actors, permissions, timing, business rules, exceptions, or acceptance criteria; skip for explanations and routine edits with settled behavior."
---

# Intent

Turn a goal into a behavior agreement that a second implementer and a tester can use without guessing.

1. Read the smallest set of relevant screens, docs, and code. Label their findings as current behavior, approved requirement, proposal, or unknown. A current behavior is evidence of what exists, not what a future rule should do.
2. Choose a representative scenario. Capture actor and authority, prior state, trigger and timing, desired observable result, and any result that must not happen. Ask who makes or executes the decision if a human-approved workflow and direct automation are both plausible.
3. For a change, follow one already existing action across the proposed change. Check what happens to an in-flight action and to existing users or records where relevant. If existing evidence does not resolve a consequential case, describe that situation, contrast its possible outcomes on the same terms, and ask **one neutral question**. Do not ask for cosmetic or reversible choices that don't affect the agreement.
4. Read back the agreed behaviors, evidence and exclusions. Turn each into a concrete pass/fail example. Keep undecided outcomes visible and do not treat silence as acceptance. Continue independent work when one decision blocks only part of the feature.

For discussion or review, keep the result in chat. When asked to create or update a durable requirement, save it in the target project using its convention. If none exists, use [the brief](references/brief.md) bundled with this skill. Do not overwrite settled decisions, choose an implementation, write tests, or begin implementation unless the enclosing request covers that work.
