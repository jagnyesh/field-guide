---
status: accepted
---

# A flag reaches the status line as its turn settles

PRD story 51 promises that a **Flag** Field Guide cannot show in the band goes to the status line, so that giving way never hides it. Until now that fallback lived only inside Field Guide's own `AbovePrompt` hook. A mod above Field Guide in the chain whose `AbovePrompt` hook names Field Guide's plugin or `"*"` and answers without passing keeps that hook from running, so the **Flag** showed in neither the band nor the status line. This was seen in `claude plugin test` on 2.1.323, 2.1.330 and 2.1.341 with an inline mod in the `prepend` tier (#42). We keep the promise rather than qualify it: Field Guide also puts the **Flag** in the status line when its turn settles, the band clears the status line once it draws the **Flag** itself, and acknowledging the **Flag** clears it as well. Decided by J on 2026-12-10 (#42).

This rules out any `AbovePromptList` hook or other way of detecting the mod above, as ADR 0004 already does: Field Guide never needs to know whether its band hook ran. It also means the status line can show the **Flag** for the moment between the turn settling and the band drawing again, when no mod is above.

## Considered Options

- Qualify the promise in `CONTEXT.md`, the README and the PRD: a mod above that answers for Field Guide's row hides the **Flag** from the band and the status line. Rejected: the end-of-turn toast is brief, and the views show the **Flag** only once opened, so a new developer could miss it.
- Close as not a problem, since the toast and the views still show the **Flag**. Rejected for the same reason.

## Not checked

- Which of two mods a person installs in the `user` tier sits above the other in a live session. In `claude plugin test` an inline mod in the `user` tier sits beneath the mod under test, and only one in the `prepend` tier sits above it. `prepend` holds the mods an organization manages, or those a person lists under `prependPlugins` in their own settings. Needs the live pass in #32.
- Whether the band draws again right after a turn settles in a live session, which is what clears the status line when no mod is above. In `claude plugin test` the band is mounted by the test.
