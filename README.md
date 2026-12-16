# bopip-view-deps

bopip-view-deps is a small Python tool for view deps on SQL statements: it reads input, reports what it finds, and exits with a clear status code.

bopip-view-deps: compact sql utility for view deps (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about view deps
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/bopip-view-deps/releases) and [wiki](https://github.com/fehoz/bopip-view-deps/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/bopip-view-deps
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m bopip-view-deps input.sql
```

Or from code:

```python
from main import run

status = run(["--strict", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N statements |

## Why

The tool exists because NULL comparisons need IS NULL, not =. A related trap is that keywords are case-insensitive but identifiers may not be.

## Edge cases it handles

- Comments can hide parts of a statement from naive splitters.
- String literals may contain semicolons.
- A trailing semicolon is optional in some clients and required in others.
- Identifier quoting differs between dialects (double quotes, backticks, brackets).

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my SQL statements?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

NULL comparisons need IS NULL, not =. Keywords are case-insensitive but identifiers may not be. Comments can hide parts of a statement from naive splitters. String literals may contain semicolons. A trailing semicolon is optional in some clients and required in others. Identifier quoting differs between dialects (double quotes, backticks, brackets).

## Example report

```
bopip-view-deps: statement 1: warn - NULL comparisons need IS NULL, not =
bopip-view-deps: statement 2: warn - keywords are case-insensitive but identifiers may not be
bopip-view-deps: statement 3: ok - comments can hide parts of a statement from naive splitters
bopip-view-deps: statement 4: warn - string literals may contain semicolons
bopip-view-deps: statement 5: ok - a trailing semicolon is optional in some clients and require
bopip-view-deps: statement 6: warn - identifier quoting differs between dialects (double quotes, 
bopip-view-deps: statement 7: ok - NULL comparisons need IS NULL, not =
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
