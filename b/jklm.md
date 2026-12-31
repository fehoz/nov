# bucuw

bucuw is a TypeScript utility that inspects dates and durations for uptime inventory issues and returns a precise exit code.

bucuw - uptime inventory for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/nov/releases) and [wiki](https://github.com/fehoz/nov/wiki)

## Motivation

It is easy to assume this is solved. It is not: ISO 8601 allows week dates and ordinal dates as well as calendar dates, while time zone abbreviations like CST are ambiguous across regions.

## Running it

```sh
npx bucuw sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Adding a month to January 31 has no single right answer.
- Leap seconds exist in UTC but most systems ignore them.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- The IANA time zone database changes several times a year.

## Getting it

```sh
npm install github:fehoz/nov
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

ISO 8601 allows week dates and ordinal dates as well as calendar dates. Time zone abbreviations like CST are ambiguous across regions. Adding a month to January 31 has no single right answer. Leap seconds exist in UTC but most systems ignore them. Epoch timestamps can be seconds, milliseconds or microseconds. The IANA time zone database changes several times a year.

## Sample output

```
bucuw [pass] timestamp #1: ISO 8601 allows week dates and ordinal dates as well as cale
bucuw [pass] timestamp #2: time zone abbreviations like CST are ambiguous across region
bucuw [note] timestamp #3: adding a month to January 31 has no single right answer
bucuw [pass] timestamp #4: leap seconds exist in UTC but most systems ignore them
bucuw [note] timestamp #5: epoch timestamps can be seconds, milliseconds or microsecond
bucuw [repair] timestamp #6: the IANA time zone database changes several times a year
bucuw [pass] timestamp #7: ISO 8601 allows week dates and ordinal dates as well as cale
bucuw [repair] timestamp #8: time zone abbreviations like CST are ambiguous across region
bucuw [note] timestamp #9: adding a month to January 31 has no single right answer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

bucuw only handles uptime inventory for dates and durations. Anything else is left to other tools.
