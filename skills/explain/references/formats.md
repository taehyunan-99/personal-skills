# Choose one format

- **PR or commit.** State whose behavior changed. Put one identical situation side by side before and after, state what did not change if easy to misread, then separate verified checks from untested paths.
- **Repository or architecture.** State inputs and outputs. Follow one real request through the components and state where data or control changes hands. Identify the first observable difference that separates likely failure stages. Point to the places that establish the trace.
- **Design or decision record.** Distinguish a proposal from an accepted decision. Show the constraints, the tradeoff on a shared criterion, and when the chosen path stops applying.
- **Code, configuration, or prompt.** Start with who uses it. Follow one input or setting; identify the default, override, or exception that changes the result.
- **Skill.** Show the trigger, inputs, resulting artifact or action, handoff to tools if any, and what stops it or requires permission.
- **Concept.** State what problem it solves. Trace one explicitly labeled example and identify a case where the analogy or rule breaks.
- **Long answer or general material.** Recover the question, central conclusion, essential evidence, and remaining decision. Do not repeat unrelated detail.

If a diagram is requested, draw only the actors, edges and decisions used in the trace; match terminology to the text. Use a simple textual or Mermaid diagram if supported. If a comprehension check is requested, give an unseen parallel scenario and ask the reader to predict the observable result before showing the answer.
