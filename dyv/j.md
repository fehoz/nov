# cigot

cigot is a Python utility that inspects email addresses and headers for spam outline issues and returns a precise exit code.

cigot - spam outline for email addresses and headers, in Python


## Links

- [Releases](https://github.com/fehoz/nov/releases) and [wiki](https://github.com/fehoz/nov/wiki)

## Motivation

It is easy to assume this is solved. It is not: display names with commas must be quoted, while a valid syntax says nothing about whether the mailbox exists.

## Running it

```sh
python -m cigot sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Internationalized addresses need SMTPUTF8 support end to end.
- Plus addressing (user+tag) is supported by many providers but not all.
- Header lines must be folded under 998 characters.

## Getting it

```sh
pip install git+https://github.com/fehoz/nov
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Known gaps

Malformed addresss are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

Display names with commas must be quoted. A valid syntax says nothing about whether the mailbox exists. Internationalized addresses need SMTPUTF8 support end to end. Plus addressing (user+tag) is supported by many providers but not all. Header lines must be folded under 998 characters. The local part is case-sensitive by spec but almost never in practice.

## Sample output

```
cigot [note] address #1: display names with commas must be quoted
cigot [repair] address #2: a valid syntax says nothing about whether the mailbox exists
cigot [pass] address #3: internationalized addresses need SMTPUTF8 support end to end
cigot [note] address #4: plus addressing (user+tag) is supported by many providers bu
cigot [pass] address #5: header lines must be folded under 998 characters
cigot [pass] address #6: the local part is case-sensitive by spec but almost never in
cigot [note] address #7: display names with commas must be quoted
cigot [repair] address #8: a valid syntax says nothing about whether the mailbox exists
cigot [note] address #9: internationalized addresses need SMTPUTF8 support end to end
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

cigot only handles spam outline for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
