# Contributing

Fixes and checks that help everybody are welcome as pull requests to `master`. The full checklist for anyone (or any agent) working on the repository is [`AGENTS.md`](https://github.com/MrWENS69/DARK_LSL_AI_LLM/blob/master/AGENTS.md); this page is the short version.

## Layout

| Path | Role |
| --- | --- |
| `lslmini.l`, `lslmini.y` | Lexer and grammar (flex, bison). |
| `lslmini.cc`, `final_walk.cc`, `types.cc`, `values.cc`, `operators.cc` | Symbol resolution, the final checks (most diagnostics), type rules, constant folding. |
| `logger.hh`, `logger.cc` | Error and warning codes and messages. |
| `builtins.txt`, `builtins_txt.cc`, `builtins_version.txt`, `lsltest/data/lsl_doc.json` | Functions, events and constants, and the `--doc` reference, generated from lsl-definitions by `update_builtins.py`. Never edited by hand. When the reference cannot be built, the builtins are refreshed all the same (exit 3) and the daily pull request says `(lsl_doc.json kept)`. |
| `lslcheck.py` | The front end. |
| `lsltest/` | The interpreter, the fake simulator and the test helpers. |
| `scripts/`, `test.sh` | The corpus and its runner. |
| `skills/lsl-dev/` | The skill for assistants. |
| `import_examples.py` | Refreshes the third-party corpus (`scripts/wiki_examples/`, `scripts/avsitter/`) and `lsltest/data/lsl_examples.json` from pinned commits. Never edit those by hand. |
| `.github/workflows/` | CI on three platforms plus the Python side on Python 3.8, daily builtins and reference refresh, weekly refresh of the third-party corpus (each opens a pull request as the sync GitHub App and closes the ones it supersedes; the safe ones are labelled `automerge` and `sync-automerge.yml` approves and merges them once CI is green, the others wait for a person), Dependabot updates of the pinned actions merged automatically, a release as soon as a new version reaches master, the wiki pages published on demand. |

## Build and test before every commit

```sh
make DEBUG= BUILD_VERSION_NUMBER=dev && sh test.sh        # POSIX
build_win64.cmd dev && sh test.sh                           # Windows (Git Bash for the tests)
python -m unittest test_lslcheck test_lsltest test_import_examples
python lslcheck.py --strict skills/lsl-dev/templates
python -m lsltest skills/lsl-dev/templates/tests
```

`sh test.sh` must print `passed` for every corpus script. Run it twice when touching symbol handling: two bugs fixed in this fork only showed up under certain environment sizes.

## Adding a diagnostic

1. Append the code at the end of the enum in `logger.hh` and the message at the end of the table in `logger.cc`. Never renumber or reuse a code.
2. Implement the check in `final_walk.cc` (or `lslmini.cc` for symbol-level checks).
3. If the check can be noisy, put it behind a flag and list it in `lslcheck.py`.
4. Add `scripts/<feature>/<name>.lsl` with `$[Exxxxx]` markers on the lines where the diagnostic must fire, and a line in `test.sh`.
5. Regenerate the code table with `python gen_error_codes.py`, mention the option in `README.md`, state the rule in the skill.

## Style

C++98 compatible (upstream builds with `-std=c++98 -pedantic-errors`), three-space indentation, every member initialized in every constructor. Python helpers: standard library only, Python 3.8 or newer. Line endings are LF in the repository.

## Public repository rules

No real names, UUIDs, region names, URLs of private services, API keys, or scripts from private projects, not even in tests or examples. Test scripts are self-contained and generic. Commit messages describe the change, not the person.
