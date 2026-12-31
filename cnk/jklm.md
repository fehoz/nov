# nekij

nekij is a Python utility that inspects email addresses and headers for rfc5322 scorecard issues and returns a precise exit code.

nekij - rfc5322 scorecard for email addresses and headers, in Python


## Links

- [Releases](https://github.com/fehoz/nov/releases) and [wiki](https://github.com/fehoz/nov/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/nov
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m nekij sample.email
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
| `--limit N` | inspect at most N addresss |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Motivation

Background. Internationalized addresses need SMTPUTF8 support end to end. On top of that, the local part is case-sensitive by spec but almost never in practice.

## What it catches

- Display names with commas must be quoted.
- Plus addressing (user+tag) is supported by many providers but not all.
- Header lines must be folded under 998 characters.

## Questions

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

Internationalized addresses need SMTPUTF8 support end to end. The local part is case-sensitive by spec but almost never in practice. Display names with commas must be quoted. Plus addressing (user+tag) is supported by many providers but not all. Header lines must be folded under 998 characters. A valid syntax says nothing about whether the mailbox exists.

## Sample output

```
nekij [repair] address #1: internationalized addresses need SMTPUTF8 support end to end
nekij [pass] address #2: the local part is case-sensitive by spec but almost never in
nekij [note] address #3: display names with commas must be quoted
nekij [repair] address #4: plus addressing (user+tag) is supported by many providers bu
nekij [pass] address #5: header lines must be folded under 998 characters
nekij [note] address #6: a valid syntax says nothing about whether the mailbox exists
nekij [pass] address #7: internationalized addresses need SMTPUTF8 support end to end
nekij [repair] address #8: the local part is case-sensitive by spec but almost never in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

nekij only handles rfc5322 scorecard for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
