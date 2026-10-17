# The skill for assistants

`skills/lsl-dev/` is a ready-to-install skill for Claude Code and a readable checklist for any other assistant. It turns the tools of this repository into a working method: the assistant writes a script, lints it, tests it, fixes it, and only then hands it to the human, together with the lint summary and an in-world test plan.

## Installing it

- Claude Code: copy `skills/lsl-dev/` into `.claude/skills/` of the project (or `~/.claude/skills/` for every project).
- Any other assistant: paste `skills/lsl-dev/SKILL.md` and `skills/lsl-dev/references/lsl-for-ai.md` into the context.

## What it contains

| Path | Role |
| --- | --- |
| `SKILL.md` | The loop: understand the request, write from a template, lint with `lslcheck --strict`, fix every error and read every warning, test with `lsltest`, repeat until clean and green, deliver with the lint lines and the in-world test plan. |
| `references/lsl-for-ai.md` | Verified facts about LSL and the simulator, each with the wiki page it was read from: evaluation order, types and casts, states, lists, memory, events, chat, HTTP, timers, sensors, notecards, linkset data, permissions, run-time errors. A "Not verified" list says what must still be checked in-world. |
| `references/patterns.md` | The patterns that survive the simulator: menus, listeners, notecard configuration, HTTP clients and servers, link message protocols, HUDs. |
| `references/testing.md` | The testing ladder: lint, run it in lsltest, read it like the simulator, make it testable, the in-world test plan to hand to the human, reading a run-time error. |
| `references/error-codes.md` | Every diagnostic of the linter, generated from the source. |
| `templates/` | Complete scripts, lint-clean in CI, to start from: door, menu, notecard configuration, HTTP client, HTTP server, link core and link menu, HUD attachment, linkset storage. Each one ships with its tests in `templates/tests/`. |

## The loop in short

1. Start from the closest template; keep the header comment short.
2. `lslcheck --strict script.lsl`: zero errors, every warning read and either fixed or explained in one sentence.
   `lslcheck --doc llName` gives the signature, the parameters and the forced delay of any builtin: never guess them.
3. Write `tests/test_<script>.py` with `lsltest`: one test per behaviour the human asked for, driven through the simulator (touch, chat, dialog replies, clock, HTTP). A failing test is a bug in the script until proven otherwise.
4. Repeat until `0 error(s), 0 warning(s)` and the tests are green.
5. Deliver the script with those two lines and the in-world test plan. Never claim a script works in-world: the simulator is a model, the grid is the truth.

See [[Using lslcheck]] and [[Using lsltest]] for the tools themselves.
