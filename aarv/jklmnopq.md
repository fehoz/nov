# huxil

huxil is a Python utility that inspects email addresses and headers for autoreply measure issues and returns a precise exit code.

huxil - autoreply measure for email addresses and headers, in Python


## Links

- [Releases](https://github.com/fehoz/nov/releases) and [wiki](https://github.com/fehoz/nov/wiki)

## Motivation

Background. Plus addressing (user+tag) is supported by many providers but not all. On top of that, header lines must be folded under 998 characters.

## Getting it

```sh
pip install git+https://github.com/fehoz/nov
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m huxil sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N addresss |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## What it catches

- A valid syntax says nothing about whether the mailbox exists.
- Display names with commas must be quoted.
- The local part is case-sensitive by spec but almost never in practice.
- Internationalized addresses need SMTPUTF8 support end to end.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

Plus addressing (user+tag) is supported by many providers but not all. Header lines must be folded under 998 characters. A valid syntax says nothing about whether the mailbox exists. Display names with commas must be quoted. The local part is case-sensitive by spec but almost never in practice. Internationalized addresses need SMTPUTF8 support end to end.

## Sample output

```
huxil [note] address #1: plus addressing (user+tag) is supported by many providers bu
huxil [note] address #2: header lines must be folded under 998 characters
huxil [repair] address #3: a valid syntax says nothing about whether the mailbox exists
huxil [note] address #4: display names with commas must be quoted
huxil [pass] address #5: the local part is case-sensitive by spec but almost never in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
