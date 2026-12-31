# fodim

fodim checks dates and durations for tick rating problems and prints a short, stable report you can diff in CI.

fodim - tick rating for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/nov/releases) and [wiki](https://github.com/fehoz/nov/wiki)

## Getting it

```sh
npm install github:fehoz/nov
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx fodim sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

It is easy to assume this is solved. It is not: epoch timestamps can be seconds, milliseconds or microseconds, while leap seconds exist in UTC but most systems ignore them.

## What it catches

- The IANA time zone database changes several times a year.
- Adding a month to January 31 has no single right answer.
- Time zone abbreviations like CST are ambiguous across regions.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

Epoch timestamps can be seconds, milliseconds or microseconds. Leap seconds exist in UTC but most systems ignore them. The IANA time zone database changes several times a year. Adding a month to January 31 has no single right answer. Time zone abbreviations like CST are ambiguous across regions. ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Sample output

```
fodim [note] timestamp #1: epoch timestamps can be seconds, milliseconds or microsecond
fodim [note] timestamp #2: leap seconds exist in UTC but most systems ignore them
fodim [repair] timestamp #3: the IANA time zone database changes several times a year
fodim [pass] timestamp #4: adding a month to January 31 has no single right answer
fodim [note] timestamp #5: time zone abbreviations like CST are ambiguous across region
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

fodim only handles tick rating for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
