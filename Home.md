# lslint, AI-assisted edition

One project, three names: the repository is **DARK_LSL_AI_LLM**, the checker it builds is `lslint`, and the command most people type is `lslcheck`. It lints Second Life LSL scripts offline, in a fraction of a second, on Windows, macOS and Linux, and it ships everything an AI coding assistant needs to write, check and test LSL: a linter with machine-readable output, a test runner that executes scripts outside Second Life, verified language facts, templates and a ready-made skill.

LLM-oriented development by **Wens Darkheart / Dark Creations**, on top of [Makopo/lslint](https://github.com/Makopo/lslint). Code is licensed under the Apache License 2.0; the upstream code was released into the public domain.

## The idea

LSL looks like C or JavaScript, and that is exactly the problem: an assistant trained on mainstream languages writes `if (x != 0 && f(x))` and expects `f()` to be skipped, uses a ternary, builds an array, or guards a division with a short-circuit. None of it works in-world. A beginner cannot tell the difference and loses hours.

- **The linter says what is wrong**, exactly, with a code and a position, in a format a program can read.
- **The test runner says what the script does**: it runs the script in a fake simulator with the grid's rules (strict types, both operands of `&&` evaluated, 64 KiB of memory, 64 queued events, forced delays, HTTP limits) and lets a test assert on what was said, shown or sent.
- **The docs say why**, in a form an assistant can load into its context: verified facts about the language and the simulator limits, not folklore.
- **The skill says how to work**: write, lint, test, fix, repeat, and only then hand the script to the human.

A novice who opens an AI assistant and says "make my door open when a group member touches it" should get a script that compiles and behaves the first time. An experienced scripter gets the same tools in CI, with a JSON report and exit codes.

## Quick start

No compiler needed, [uv](https://docs.astral.sh/uv/) (or `pipx`) runs it:

```sh
uvx --from git+https://github.com/MrWENS69/DARK_LSL_AI_LLM lslcheck script.lsl
```

`lslcheck` downloads the `lslint` binary published for your platform, verifies its SHA-256, caches it and replaces it when a new release comes out.

## Pages

- [[Installation]]: binaries, uv and pipx, building from source on the three platforms.
- [[Using lslcheck]]: options, exit codes, JSON report, the `-s` and `-e` checks, the offline reference with the wiki's examples and notes.
- [[Using lsltest]]: writing tests, what the simulator models and what it does not.
- [[The skill for assistants]]: how an AI assistant should work with these tools.
- [[Error codes]]: every diagnostic of the linter.
- [[Contributing]]: layout of the repository, how to add a check.
- [[Sources and credits]]: upstream, forks, Linden Lab's definitions, the wiki.

The repository's `README.md`, `AGENTS.md` and `skills/lsl-dev/` are the source of truth; this wiki summarizes them.