# Installation

Three ways, from the lightest to the heaviest. The first one is enough for almost everybody, assistants included.

## 1. Run it with uv or pipx (no compiler)

[uv](https://docs.astral.sh/uv/) is a Python tool runner with a one-line install on every platform; `pipx` works the same way.

```sh
uvx --from git+https://github.com/MrWENS69/DARK_LSL_AI_LLM lslcheck script.lsl
```

`lslcheck` looks for an `lslint` binary next to it or on `PATH`. When there is none, it downloads the binary published for your platform (Windows x64, Linux x64, macOS Intel and Apple Silicon) from the latest [release](https://github.com/MrWENS69/DARK_LSL_AI_LLM/releases), verifies its SHA-256 against the release's `SHA256SUMS.txt` and caches it (`%LOCALAPPDATA%\lslcheck\<tag>\` on Windows, `~/.cache/lslcheck/<tag>/` elsewhere). At most once a day it looks for a new release and replaces the cached binary when there is one (`--no-download` or `LSLCHECK_NO_DOWNLOAD=1` turns the check off). No Visual C++ runtime, no Homebrew.

To install the commands permanently:

```sh
pip install git+https://github.com/MrWENS69/DARK_LSL_AI_LLM     # or pipx install ...
lslcheck --help
lsltest --help
```

Both commands come from the same package (`lslcheck` on PyPI naming, version in `lsltest/_version.py`). Python 3.8 or newer, standard library only.

## 2. Release binaries

Each tag `vX.Y.Z` publishes `lslint_<tag>_<platform>.zip` for the four platforms plus `SHA256SUMS.txt`. A zip holds the binary, `lslcheck.py`, `builtins_version.txt` (the lsl-definitions commit of its builtins) `NOTICE.md` (the licenses of the third-party material) and `LICENSE` (Apache 2.0). Unzip, put `lslint` (or `lslint.exe`) on your `PATH` or next to `lslcheck.py`, and run `lslint -m -# -s -e script.lsl`.

## 3. Build from source

POSIX (Linux, macOS): `flex`, `bison` and a C++ compiler.

```sh
make DEBUG= BUILD_VERSION_NUMBER=1.5.5
sh test.sh
```

On macOS, `flex` from Homebrew lives in `/opt/homebrew/opt/flex/bin`; put it on `PATH` if the build picks up an old one.

Windows: install the free [Visual Studio Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/) with the "Desktop development with C++" workload, unpack [winflexbison](https://github.com/lexxmark/winflexbison/releases) into `C:\flexandbison` (or set `WINFLEXBISON`), then

```bat
build_win64.cmd 1.5.5          rem release build, lslint.exe in the repository root
build_win64.cmd 1.5.5 debug    rem debug CRT and symbols, for debugging the linter itself
```

and run the tests from Git Bash with `sh test.sh`. A debug build asserts on undefined behaviour; do not run it over a whole corpus on a desktop machine until it is known to be assertion-free.

## Checking the install

```sh
lslcheck --strict path/to/script.lsl      # 0 error(s), 0 warning(s) on a clean script
python -m lsltest path/to/script.lsl      # smoke run: state_entry, one touch, what the simulator saw
```
