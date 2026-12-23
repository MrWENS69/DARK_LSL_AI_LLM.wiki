# Using lslcheck

`lslcheck` is the front end of the linter for automation (CI, editors) and for assistants. It runs `lslint` and turns its output into GCC-style lines, a JSON report and exit codes.

```
lslcheck [options] PATH...        files, or directories scanned for *.lsl
lslcheck --doc NAME...            reference of functions, events, constants (exact name or prefix)
  --examples        with --doc: the official examples of the Second Life wiki for each name
  --notes           with --doc: the introduction, caveats and notes of the official page
  --strict          warnings fail too
  --json            JSON report on stdout instead of text
  -q, --quiet       only the summary line
  --lso             LSO rules instead of Mono
  -b FILE           alternate builtins.txt
  --no-missing-events disable the -e check (a listen, sensor, timer, target or URL
                    request whose event no state can receive)
  --no-side-effects disable the -s checks (side effects in && / ||, writes across siblings)
  --lslint PATH     the lslint binary (also: LSLINT environment variable)
  --no-download     never fetch the binary, nor check a cached one (also: LSLCHECK_NO_DOWNLOAD=1)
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

Exit codes: 0 clean, 1 at least one error (or a warning with `--strict`), 2 tool failure (binary missing, a path that does not exist, lslint crashed or timed out, no `.lsl` file found). With `--doc`: 0 every name found, 1 at least one name matched nothing, 2 `lsl_doc.json` not found.

## Errors and warnings

An **error** (`E1xxxx`) means the script will not compile in Second Life. A **warning** (`E2xxxx`) means it compiles but very likely does not do what you meant. Both are printed with their code; the full table is in [[Error codes]].

## The `-s` checks (warnings 20024 and 20025)

LSL evaluates both operands of `&&` and `||` unconditionally, right operand first. `lslcheck` passes `-s` by default, which reports an operand that acts or can fail: a call to a builtin that acts (`llSay`, `llListen`, `llGetNotecardLine`...), a call to one of your own functions that acts, writes a global, can raise a Math Error or changes state (directly or through the functions it calls), an assignment, `++`/`--`, a division or a modulo by a non-literal. Pure reads and computations (`llGetOwner`, `llList2*`, `llAbs`, a helper of yours that only reads and computes) are not reported, nor is a forced delay alone. The left operand runs in C too, LSL only runs it second, so an effect there is reported only when it acts on the world or writes a variable that the right operand reads or writes: `i++ < n && found == FALSE` is fine. Write nested `if` statements instead of relying on short-circuit.

The second rule (warning 20025) reports a variable written in one function argument, list element, vector or rotation component and used in another: Linden Lab does not document the order those are evaluated in, so `f(i++, i)` or `[i, i += 1]` gives a compiler-dependent result. Move the write out of the expression.

## The `-e` check (warnings 20026 and 20027)

A request whose answer is an event the script cannot receive. `lslcheck` passes `-e` by default (`--no-missing-events` turns it off).

- Warning 20026, per state: a state that opens a listen or a repeating sensor (`llListen`, `llSensorRepeat`, directly or through a function) needs the `listen`, `sensor` or `no_sensor` event itself, since a state change releases them.
- Warning 20027, whole script: `llSensor`, `llSetTimerEvent` (not with a constant 0), `llRequestURL`, `llRequestSecureURL`, `llTarget` and `llRotTarget` need their event in at least one state.

Left out on purpose: `llHTTPRequest` and the dataserver requests (their events reach the other scripts of the prim too), `llRequestPermissions` (a script may poll `llGetPermissions`) and `llTakeControls` (taken to keep running in no-script areas).

## Warning 20028, on by default

`!` binds tighter than `&`, `|`, `==` and `!=`, and `!x` is 0 or 1, so `!x & MASK` is always 0 when `MASK` is even. Reported when the other operand is a constant other than 0 and 1 and the result is therefore constant (`& K` with K even, `| K`, `== K`, `!= K`). Write `!(x & MASK)`; `(!x) & K`, with its parentheses, is left alone.

## The offline reference: `lslcheck --doc`

```
lslcheck --doc llListen            # signature, what it does, each parameter, delay, energy, wiki page
lslcheck --doc listen CHANGED_     # an event, and every constant starting with CHANGED_
lslcheck --json --doc llSleep      # the same as data
lslcheck --doc llListen --examples # the official examples of the wiki, with what lslint says about each
lslcheck --doc llListen --notes    # the introduction, caveats and notes of the official page
```

The entries come from Linden Lab's `lsl_definitions.yaml` (the file `builtins.txt` is generated from), refreshed by the same daily workflow, so they are as current as the linter's builtins. A prefix lists the signatures of the matching names (case-insensitive, sixty at most); put `--doc` last, every argument after it is a name. An assistant should never guess a signature, a constant or a forced delay: this command answers offline.

`--examples` and `--notes` read `lsl_examples.json`, extracted from the LSL reference Linden Lab publishes in secondlife/create (738 code blocks on 386 function pages, the notes of 410 pages, under CC BY-SA 3.0 or CC0 1.0, see `NOTICE.md`). The card of a name says what its page offers; `--json` carries them too.

With `--json` the output is `{"source": "secondlife/lsl-definitions", "results": [{"query": NAME, "matches": [ENTRY...]}]}`, where an entry is the `lsl_doc.json` record plus `kind` (`function`, `event`, `constant`), `name`, `signature` and `url`. A function carries `return`, `args` (a list of `[name, type, tooltip]`), `tooltip`, `sleep` (the forced delay in seconds), `energy`, and when they apply `deprecated`, `pure`, `god-mode`, `experience`, `requires-permission`; an event `args` and `tooltip`; a constant `type`, `value`, `tooltip` and when deprecated `use`.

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
-e          Warn about a listen, sensor, timer, target or URL request whose event no state can receive
-w          Enable switch statements
-z          Enable lazy list syntax
-G          Enable god mode
-F          Allow a later definition of a user function to replace an earlier one
-V          Long version info
--version   Short version info
```

Flags accept a trailing `-` to disable them (`-m-`). The builtins (functions, events, constants) come from Linden Lab's [lsl-definitions](https://github.com/secondlife/lsl-definitions), refreshed daily by a workflow that opens a pull request when something changed, closes the older ones it supersedes, and has it merged automatically once CI is green when the sync is safe.
