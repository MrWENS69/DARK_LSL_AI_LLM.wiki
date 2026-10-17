# Using lslcheck

`lslcheck` is the front end of the linter for automation (CI, editors) and for assistants. It runs `lslint` and turns its output into GCC-style lines, a JSON report and exit codes.

```
lslcheck [options] PATH...        files, or directories scanned for *.lsl
lslcheck --doc NAME...            reference of functions, events, constants (exact name or prefix)
  --strict          warnings fail too
  --json            JSON report on stdout instead of text
  -q, --quiet       only the summary line
  --lso             LSO rules instead of Mono
  -b FILE           alternate builtins.txt
  --no-side-effects do not pass -s to lslint
  --lslint PATH     the lslint binary (also: LSLINT environment variable)
  --no-download     never fetch the binary (also: LSLCHECK_NO_DOWNLOAD=1)
  -w -z -i -u -G -F forwarded to lslint (switch, lazy lists, ignore
                    preprocessor, unused event parameters, god mode,
                    later user function definitions replace earlier ones)
```

Output, one line per diagnostic, then a summary line:

```
script.lsl:12:9: error: [E10033] break used outside of switch
script.lsl:20:17: warning: [E20024] side effects in && / ||: call to llListen
1 file(s), 1 error(s), 1 warning(s)
```

Exit codes: 0 clean, 1 at least one error (or a warning with `--strict`), 2 tool failure (binary missing, a path that does not exist, lslint crashed or timed out, no `.lsl` file found).

## Errors and warnings

An **error** (`E1xxxx`) means the script will not compile in Second Life. A **warning** (`E2xxxx`) means it compiles but very likely does not do what you meant. Both are printed with their code; the full table is in [[Error codes]].

## The `-s` check (warning 20024)

LSL evaluates both operands of `&&` and `||` unconditionally, right operand first. `lslcheck` passes `-s` by default, which reports an operand that acts or can fail: a call to one of your own functions, a call to a builtin that acts (`llSay`, `llListen`, `llGetNotecardLine`...), an assignment, `++`/`--`, a division or a modulo by a non-literal. Pure reads and computations (`llGetOwner`, `llList2*`, `llAbs`...) are not reported. Write nested `if` statements instead of relying on short-circuit.

A second rule under the same flag (warning 20025) reports a variable written in one function argument, list element or vector component and used in another: Linden Lab does not document the order those are evaluated in, so `f(i++, i)` or `[i, i += 1]` gives a compiler-dependent result. Move the write out of the expression.

## The offline reference: `lslcheck --doc`

```
lslcheck --doc llListen            # signature, what it does, each parameter, delay, energy, wiki page
lslcheck --doc listen CHANGED_     # an event, and every constant starting with CHANGED_
lslcheck --json --doc llSleep      # the same as data
```

The entries come from Linden Lab's `lsl_definitions.yaml` (the file `builtins.txt` is generated from), refreshed by the same daily workflow, so they are as current as the linter's builtins. An assistant should never guess a signature, a constant or a forced delay: this command answers offline in a few milliseconds.

## Mono and LSO

Mono (default) gives a script 64 KiB; LSO, the legacy engine, 16 KiB with slightly different rules. `--lso` checks LSO rules.

## JSON report

```
{"lslint": path, "flags": [...],
 "files": [{"path", "errors", "warnings",
            "messages": [{"level": "ERROR"|"WARN"|"INFO", "line", "col", "end_line", "end_col", "code", "message"}]}],
 "failures": [{"path", "error"}],
 "total": {"files", "errors", "warnings"}, "ok": bool}
```

Positions and `code` are `null` when lslint printed none. `ok` is true exactly when the exit code is 0.

## In CI

```sh
python lslcheck.py --strict src/        # every .lsl under src/, warnings fail
```

The repository's own workflow runs this on Linux, macOS and Windows for every push, over the templates of the skill.

## lslint itself

```
-m          Use Mono rules (default on, -m- for LSO)
-b <file>   Load builtin functions from file
-t          Show tree structure
-l          Show line/column information as range
-p          Add the file path to the result
-v          Be verbose
-S          Don't sort log messages
-#          Show diagnostic codes
-A          Check the $[E...] assertion markers (tests)
-a          Don't report marked warnings/errors (default on)
-i          Ignore preprocessor directives
-u          Warn about unused event parameters
-s          Warn about calls, assignments, ++/-- and divisions in && / || operands
-w          Enable switch statements
-z          Enable lazy list syntax
-G          Enable god mode
-F          Allow a later definition of a user function to replace an earlier one
-V          Long version info
--version   Short version info
```

Flags accept a trailing `-` to disable them (`-m-`). The builtins (functions, events, constants) come from Linden Lab's [lsl-definitions](https://github.com/secondlife/lsl-definitions), refreshed daily by a workflow that opens a pull request when something changed.
