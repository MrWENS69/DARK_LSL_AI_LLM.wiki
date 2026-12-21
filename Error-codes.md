# Error codes

Every diagnostic of `lslint` has a code printed with `-#` (which `lslcheck` always passes):

- `E1xxxx`: an **error**, the script will not compile in Second Life.
- `E2xxxx`: a **warning**, the script compiles but very likely does not do what you meant (an unused variable, a condition that is always true, side effects inside `&&` / `||`...).

The complete table, with the message of each code and what to do about it, is generated from the source and kept in the repository:

[`skills/lsl-dev/references/error-codes.md`](https://github.com/MrWENS69/DARK_LSL_AI_LLM/blob/master/skills/lsl-dev/references/error-codes.md)

It is regenerated with `python gen_error_codes.py` whenever a diagnostic is added, so the file in the repository is always the current one; this wiki page only points at it.

## Codes specific to this fork

- **E20024** (`-s`, on by default in `lslcheck`): side effects in a `&&` / `||` operand. LSL evaluates both operands, right one first, so a call that acts, an assignment, `++`/`--` or a division by a non-literal inside the condition runs whatever the other operand is. One of your own functions is reported only when it acts, writes a global, can raise a Math Error or changes state; an effect in the left operand only when it acts on the world or writes what the right operand uses. Rewrite with nested `if` statements. See [[Using lslcheck]].
- **E20025** (`-s` too): a variable written in one function argument, list element, vector or rotation component and used in another. Linden Lab does not document the order those are evaluated in. Move the write out of the expression.
- **E20026** (`-e`, on by default in `lslcheck`): a state opens a listen or a repeating sensor but has no `listen`, `sensor` or `no_sensor` event, and a state change releases them. Add the event to that state.
- **E20027** (`-e` too): a timer, a one-shot sensor, a URL request or a target whose event no state has. Add the event or remove the call.
- **E20028** (always on): `!x & MASK` and the other comparisons whose result `!` precedence makes constant. Write `!(x & MASK)`.

## Reading a diagnostic

```
script.lsl:12:9: error: [E10033] break used outside of switch
```

File, line, column (1-based), level, code, message. With `--json` the same information comes as objects with `line`, `col`, `end_line`, `end_col`, `code` and `message`.
