# dagur

I wrote dagur after the third time surrogate outline in TOML files broke a release; it is one Python file.

dagur - surrogate outline for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/nov/releases) and [wiki](https://github.com/fehoz/nov/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/nov
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m dagur sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--limit N` | inspect at most N tables |

## Motivation

The short version: arrays of tables ([[x]]) and plain arrays look similar but behave differently. Also, a table cannot be defined twice, even with the same keys.

## What it catches

- Local date-times carry no offset and are easy to misread as UTC.
- Dotted keys and table headers can define the same table in conflicting ways.
- Inline tables cannot span multiple lines in TOML 1.0.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Arrays of tables ([[x]]) and plain arrays look similar but behave differently. A table cannot be defined twice, even with the same keys. Local date-times carry no offset and are easy to misread as UTC. Dotted keys and table headers can define the same table in conflicting ways. Inline tables cannot span multiple lines in TOML 1.0. Integers are 64-bit, so larger values must be strings.

## Sample output

```
dagur [repair] table #1: arrays of tables ([[x]]) and plain arrays look similar but b
dagur [repair] table #2: a table cannot be defined twice, even with the same keys
dagur [repair] table #3: local date-times carry no offset and are easy to misread as 
dagur [repair] table #4: dotted keys and table headers can define the same table in c
dagur [pass] table #5: inline tables cannot span multiple lines in TOML 1.0
dagur [repair] table #6: integers are 64-bit, so larger values must be strings
dagur [pass] table #7: arrays of tables ([[x]]) and plain arrays look similar but b
dagur [repair] table #8: a table cannot be defined twice, even with the same keys
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

dagur only handles surrogate outline for TOML files. Anything else is left to other tools.
