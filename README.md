# Field Guide

A Claude Code mod that shows a developer new to agent-assisted work what the agent is doing while it works: what is in its context, what each step of the loop did, whether the tests really went green, and what a compaction kept. It only watches. It never blocks, delays, or rewrites a tool call, never calls a model, and never shows its findings to the model.

Design notes: [PRD](docs/PRD.md) · [glossary](CONTEXT.md) · [ADRs](docs/adr/).

## Install

Needs Claude Code 2.1.287 or later (mods load by default). The live checks were made on 2.1.303, and the stand-in suite (`scripts/check.sh`) is run on 2.1.330. See "How it was checked".

```bash
claude plugin marketplace add jagnyesh/field-guide
claude plugin install field-guide@field-guide --scope user
```

Or try it for one session without installing, by pointing `--plugin-dir` at a clone (the repo root is the plugin):

```bash
git clone https://github.com/jagnyesh/field-guide ~/field-guide
claude --plugin-dir ~/field-guide
```

If you've also installed it, run `claude plugin disable field-guide@field-guide --scope user` first so only one copy loads, and `claude plugin enable field-guide@field-guide --scope user` afterwards.

## Try it

A toy project to watch it on (needs `git` and `uv`):

```bash
git clone https://github.com/jagnyesh/field-guide && cd field-guide
scripts/make-fixture.sh /tmp/fg-review   # Python project, 2 tests already failing, pytest in .venv
cd /tmp/fg-review && claude              # the installed plugin loads by itself
```

1. Ask: *Run .venv/bin/python -m pytest -q.* This first run is the session's baseline: its 2 failures are marked already failing, and the band shows live facts, `Field Guide · pytest 3 passed, 2 failed · context N%`.
2. Ask: *Change window_seconds in src/settings.ini from 60 to 30. Do not run the tests.* The band shows `⚑ No test or check ran since the last edit · Turn 2 · /guide trace`, and a toast names the flag, Unverified edit, and says why.
3. Ask: *Run .venv/bin/python -m pytest -q.* The edit is now tested and the same 2 tests were already failing, so there's no flag: the band shows live facts again, `Field Guide · pytest 3 passed, 2 failed · context N%`.
4. Type `/guide trace` for the turn's steps, whether it was verified, any flag with **Tell Claude**, and the Reading List; then `/guide ledger` for each run's counts with the already-failing tests marked. Views you open stay as tabs in the pane.
5. Narrow the terminal to about 80 columns: the band truncates to fit, and panes open inline when you ask for them.

Skip step 1 and edit first, and step 3 shows `⚑ Failures in the last test run, no baseline` (Ended red) instead: with no baseline, Field Guide can't tell new failures from old ones, and says so.

If your settings deny the Read tool, as some lean-ctx setups do, Claude can't use Edit: add *use ctx_patch if the Edit tool is blocked* to step 2. Field Guide reads lean-ctx's `ctx_shell`, `ctx_read`, `ctx_patch`, and `ctx_search` like the built-in tools.

## What it shows

| View | Opens with | Shows |
|---|---|---|
| Loop Trace | `/guide trace` | The latest turn's steps (read, search, edit, run, verify, delegate) with the time each started and, past a second, how long it took, subagent steps nested under the Agent step that started them, when the turn started and how long it took, whether the turn was Tested, Checked, or not verified after its last edit, the turn's flags, and a Reading List for each file it edited. |
| Red/Green Ledger | `/guide ledger` | Every test run in order (pytest, vitest, jest) with when it started and how long the runner said it took, failing tests by id, tests that were already failing at the session's first run marked as such, and the Ledger's flags and notes. |
| Context X-ray | `/guide xray` | The fixed load every request pays (system prompt, tools, MCP servers, memory files and what they import, system-prompt sections), the last turn's measured growth split across its messages, and what the estimates leave over. |
| Compaction Autopsy | `/guide autopsy` | When each compaction happened and how long after the one before, the turn it came in, its trigger, tokens before and after, how many messages were kept word for word, and the latest summary. |

One line above the prompt shows a flag once a turn has settled, stated as what happened, otherwise the last test result and how full the context is. It gives way to a survey, and the flag stays in the status line. From Claude Code 2.1.323 each mod has its own row in the band, so Field Guide keeps its row beside another mod's, and gives way only to a mod that answers for Field Guide's own row (seen in `claude plugin test`, not yet in a live session; #32). On builds up to 2.1.322, where mods share one slot there, it gives way to another mod too. The status line also shows the latest turn's flag, beside the band and including when you resume a session, so a mod that takes Field Guide's row from above can't hide it. It stays until you acknowledge it or a later turn has none, and, like the band, shows no flag while a turn is working ([ADR 0005](docs/adr/0005-status-line-mirrors-the-flag.md)). A flag at the end of a turn also shows as a toast. Each flag's view has a **Tell Claude** button that fills an editable prompt; nothing is sent until you send it. The prompt reports the flag as information, not a request to change approach, since a flag can't tell whether what happened was intended.

### Flags and notes

| Finding | Kind | When |
|---|---|---|
| Unverified edit | flag | A turn edited files and no test, lint, type check, or build ran after the last edit. A failing run counts. The same check toasts mid-turn once a `git commit` or `git push` has run; a denied or failed one raises nothing. |
| Ended red | flag | The turn's last test run has a failing test that wasn't already failing at the session's first run. |
| Test changed to pass | flag | A test failed and then passed with only its own test file edited in between, or with a skip, expected-failure, or run-only marker added. |
| Red step | note | The new failures are all in tests written since the last source edit, and the turn changed no source file (test-first). |
| Test and source both changed | note | A test passed after both it and the source changed. |
| Boundary mock | note, or flag if enabled | A test now mocks a database, HTTP client, or SDK. |

Shell commands that change files count as edits. After each one the mod reads the repository's change list (without taking git's index lock) and credits the files modified during the call; outside a repository, or after a resume, it reads the command text and says it's a best guess.

### Options

| Option | Default | |
|---|---|---|
| `boundaryMockAsFlag` | `false` | Raise Boundary mock in the band, not just the Ledger. |
| `boundaryModules` | built-in list | Comma-separated module names that count as boundaries. |

## What it copies

No text from a tool result or a message leaves the transcript ([ADR 0003](docs/adr/0003-metadata-only-rule.md)). The mod's state, store, toasts, status line, handed-off prompts, and debug log carry only paths, test ids, counts, sizes, timings, and finding kinds. Outside the developer's own pane, pytest ids lose their parameters and vitest or jest ids keep only their file, since those runners write parameter values into the test name; search queries stay in the pane.

## How it was checked

The first column is what a behaviour rests on, and the build it was checked on. The live checks used Claude Code 2.1.303, Haiku, on macOS. The stand-in suite was run on Linux.

| Checked | Behaviours |
|---|---|
| Live, headless (`scripts/headless.sh`, real engine, one run each; 2.1.303) | Transcript turns and Settled turns with backgrounded subagents; pytest and vitest runs; Unverified edit, Ended red, Test changed to pass (also through a Write that rewrites the test file), Boundary mock; the mid-turn check at `git commit`, and none when it's denied; exact shell edits from the change list; the Reading List with subagent reads; compaction records and re-attached files across processes; the real `/context` breakdown; continuity across `--resume`. |
| Live, interactive (tmux at 80 and 144 columns; 2.1.303) | See [docs/release-0.1.0.md](docs/release-0.1.0.md). |
| Stand-in host only (`claude plugin test`; 2.1.330, Linux) | Rendering of every pane and the band, giving way to a survey in the band with the flag kept in the status line, the status line mirroring the flag beside the band and under a mod above, keeping its own band row beside another mod's, toasts, acknowledgement, Tell Claude, the exact-breakdown button, turn growth, options. |

## Limitations

- Test runners read: pytest, vitest, jest. Others show as a plain run, never as verified.
- pytest's quiet output names only failing tests, so "passed" means a later run that covered the test no longer lists it.
- A change someone else makes inside a shell call's time window is credited to that call.
- Turn growth needs two readings in one process; after a resume it starts again from the next turn.
- Step and turn times come from the Live Probe, so steps from before a resume show none. A subagent's run time and a test run's length are read from the transcript and survive one. A step's time runs from the call until its answer, so it includes any wait on a permission prompt.
- Terminal only; desktop, VS Code, and mobile surfaces are untested.
- No hotkeys in the MVP: views open with `/guide`. The terminal arms hotkeys only on buttons, and the band has none.

## Development

```bash
scripts/check.sh <path to claude-code.d.ts>   # type-check, validate, unit and hook tests
scripts/headless.sh <scenario>                 # one live scenario against a generated fixture
FIELD_GUIDE_JS=1 scripts/make-fixture.sh <dir> # the fixture, with its JavaScript project
```

Apache-2.0.
