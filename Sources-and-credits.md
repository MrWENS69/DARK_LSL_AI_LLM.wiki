# Sources and credits

## Sources and related projects

- [Makopo/lslint](https://github.com/Makopo/lslint): the upstream this fork tracks (itself a fork of pclewis/lslint). Fixes that make sense for everybody are offered back as pull requests.
- [mikelittman/lslint](https://github.com/mikelittman/lslint): an active fork that moved the builtins to lsl-definitions and the CI to GitHub Actions first, with daily builtins updates. Taken from it: the `fabs()` fix in the float-to-string conversion, the macOS CI job, the daily cadence, and the decision to drop CircleCI.
- [secondlife/lsl-definitions](https://github.com/secondlife/lsl-definitions): Linden Lab's canonical YAML description of LSL. Its `generated/builtins.txt` is what `update_builtins.py` fetches, pinned to an exact commit in `builtins_version.txt`. Everything the linter and the simulator know about functions, events and constants comes from there.
- [Second Life wiki, LSL Portal](https://wiki.secondlife.com/wiki/LSL_Portal): the source of every fact in the skill's `lsl-for-ai.md` and of the grid behaviours the simulator reproduces. Each entry names the page it was read from.
- [Sei-Lisa/kwdb](https://github.com/Sei-Lisa/kwdb): the keyword database that fed `builtins.txt` for years, retired by its author in September 2026 in favour of lsl-definitions.
- [Sei-Lisa/LSL-PyOptimizer](https://github.com/Sei-Lisa/LSL-PyOptimizer): a complementary tool (optimizer and another parser) that uses the same `builtins.txt` format.

## Credits

Original `lslint` by masa, Doran Zemlja and the W-Hat crew. Later work by Makopoppo (nmake support, `-p`), Xenhat (VS2015 support) and Sei-Lisa (Mono mode, switch and lazy lists, god mode, many fixes). AI-assisted edition, `lslcheck`, `lsltest`, the skill and the workflows by **Wens Darkheart / Dark Creations**.

Special thanks: Strife Onizuka, Howie Lament, Cory Linden, Huns Valen, Doran Zemlja / Adam Wozniak. Shout outs: Daniel Linden, Bakuzelas Khan, One Song, Otacon Falcone, Shokra Patel.

## License

The code is licensed under the Apache License, Version 2.0 (`LICENSE`), unless otherwise noted; earlier upstream code from Makopo/lslint and pclewis/lslint was released into the public domain. LSL scripts in `scripts/` are from various sources and the property of their respective owners. The `.l` and `.y` files are based on samples provided by Linden Lab. `builtins.txt`, `lsltest/data/lsl_doc.json` and the builtins compiled into `lslint` are derived from Linden Lab's lsl-definitions (MIT license); the wiki examples are CC BY-SA 3.0 / CC0 1.0 and AVsitter is MPL 2.0. `NOTICE.md` carries these notices.
