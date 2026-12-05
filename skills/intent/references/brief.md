# Intent brief

Use the repository's established location and format. If there is no convention, a project-level INTENT.md or a feature-specific intent Markdown document is sufficient.

- **Outcome and non-goals:** who benefits, what changes, and what stays the same.
- **Scenarios:** stable label; actor and permission; prior state; action and time; expected visible result and resulting state; forbidden side effect if consequential; evidence source or explicit user decision.
- **Open decisions:** ask only the next consequential question; mark dependent scenarios as pending rather than writing a desired result.
- **Acceptance examples:** given a concrete starting condition, when an actor acts, then verify the visible result and authoritative final state. Use a relevant denial or boundary when it changes behavior.

If a change affects an existing action, a useful timeline is: user begins action → new rule takes effect → user attempts to finish → agreed result. Evidence for new users does not necessarily settle already-open sessions. Track distinct actor/action/time cases separately only when the result can differ.
