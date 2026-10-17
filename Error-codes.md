# Error codes

Every diagnostic of `lslint` has a code printed with `-#` (which `lslcheck` always passes):

- `E1xxxx`: an **error**, the script will not compile in Second Life.
- `E2xxxx`: a **warning**, the script compiles but very likely does not do what you meant (an unused variable, a condition that is always true, side effects inside `&&` / `||`...).

The complete table, with the message of each code and what to do about it, is generated from the source and kept in the repository:

[`skills/lsl-dev/references/error-codes.md`](https://github.com/MrWENS69/DARK_LSL_AI_LLM/blob/master/skills/lsl-dev/references/error-codes.md)

It is regenerated with `python gen_error_codes.py` whenever a diagnostic is added, so the file in the repository is always the current one; this wiki page only points at it.

## Codes specific to this fork

- **E20024** (`-s`, on by default in `lslcheck`): side effects in a `&&` / `||` operand. LSL evaluates both operands, right one first, so a call that acts, an assignment, `++`/`--` or a division by a non-literal inside the condition runs whatever the other operand is. Rewrite with nested `if` statements. See [[Using lslcheck]].
- **E20025** (`-s` too): a variable written in one function argument, list element, vector or rotation component and used in another. Linden Lab does not document the order those are evaluated in. Move the write out of the expression.

## Reading a diagnostic

```
script.lsl:12:9: error: [E10033] break used outside of switch
```

File, line, column (1-based), level, code, message. With `--json` the same information comes as objects with `line`, `col`, `end_line`, `end_col`, `code` and `message`.
