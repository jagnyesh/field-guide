---
status: accepted
---

# The status line mirrors the latest unacknowledged flag

PRD story 51 promises that a **Flag** Field Guide cannot show in the band goes to the status line, so that giving way never hides it. Until now that fallback lived only inside Field Guide's own `AbovePrompt` hook. A mod above Field Guide in the chain whose `AbovePrompt` hook names Field Guide's plugin or `"*"` and answers without passing keeps that hook from running, so the **Flag** showed in neither the band nor the status line. This was seen in `claude plugin test` on 2.1.323, 2.1.330 and 2.1.341 with an inline mod in the `prepend` tier (#42). We keep the promise rather than qualify it: the status line mirrors the latest Settled turn's unacknowledged **Flag**. Field Guide sets or clears it each time it rebuilds (session start, which covers a resume or reload, turn end, and a shell snapshot) and each time a **Flag** is acknowledged. The band never touches the status line, so while the band shows the **Flag** the status line shows it too. As in the band, a turn that is still working shows no **Flag**: Field Guide tracks the main loop's turn from `turn.start` to `turn.complete`, since a rebuild mid-turn judges a turn that has not settled. Decided by J on 2026-12-10 (#42) in three steps: first for a turn that settles; then, after both reviews found the status line could keep a stale **Flag** and a resumed session still hid it, for every rebuild and acknowledgement, resume included; then, after both re-reviews found the band cannot tell whether its row is really shown, in both places at once.

A band hook that returns a row has no way to know the row is on screen. A mod above can pass and then answer over it with a tree of its own, a mod above can start answering for the row after the band drew the **Flag**, and the person can collapse the band. Each of these hid the **Flag** while the band cleared the status line on drawing it. The first was seen in `claude plugin test` on 2.1.341, and a test covers it.

This rules out any `AbovePromptList` hook or other way of detecting the mod above, as ADR 0004 already does: Field Guide never needs to know whether its band hook ran or what was drawn. It also changes ADR 0004's outcome that a **Flag** "stays in the band instead of moving to the status line": while Field Guide keeps its own row, the **Flag** is in both. ADR 0004's test now asserts that.

## Considered Options

- Qualify the promise in `CONTEXT.md`, the README and the PRD: a mod above that answers for Field Guide's row hides the **Flag** from the band and the status line. Rejected: the end-of-turn toast is brief, and the views show the **Flag** only once opened, so a new developer could miss it.
- Close as not a problem, since the toast and the views still show the **Flag**. Rejected for the same reason.
- Have the band clear the status line once it draws the **Flag**, so the **Flag** shows in one place. Rejected by J after the re-reviews: the band cannot tell that its row is shown, so a mod above or a collapsed band hid the **Flag** again.

## Not checked

- Which of two mods a person installs in the `user` tier sits above the other in a live session. In `claude plugin test` an inline mod in the `user` tier sits beneath the mod under test, and only one in the `prepend` tier sits above it. `prepend` holds the mods an organization manages, or those a person lists under `prependPlugins` in their own settings. Needs the live pass in #32.
- Whether the band draws again right after an acknowledgement in a live session. Field Guide asks for the redraw, but in `claude plugin test` `ui.invalidate` is a stand-in and the band is mounted by the test, so no test covers the request.
- A reload or worker respawn in the middle of a turn. The module starts over thinking no turn is working, so its session start can show the unfinished turn's **Flag** until the turn ends. `session.state` could tell a busy session, but its busy also counts background subagents. Not seen; found by reading the declarations.
- A mod above Field Guide that answers `turn.complete` or `session.start` without passing. Field Guide's hook does not run, so the turn's end rebuilds nothing and its **Flag** is judged only at a later rebuild, such as a shell snapshot. This was already true before this change.
- A prompt from any origin but a task notification (a scheduled task, `/loop`, an SDK host) acknowledges the **Flag** and so clears the status line, perhaps before the person has seen it. That was already true of the band before this change.
- A hot reload in a live session. The module starts over while the engine keeps the status line, so session start writes the line even when it seems unchanged. The test host cannot reload a mod.
