# qevaw

qevaw checks dates and durations for holiday sample problems and prints a short, stable report you can diff in CI.

qevaw - holiday sample for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/nov/releases) and [wiki](https://github.com/fehoz/nov/wiki)

## Running it

```sh
npx qevaw sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Time zone abbreviations like CST are ambiguous across regions. On top of that, adding a month to January 31 has no single right answer.

## Getting it

```sh
npm install github:fehoz/nov
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Epoch timestamps can be seconds, milliseconds or microseconds.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- The IANA time zone database changes several times a year.
- Leap seconds exist in UTC but most systems ignore them.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N timestamps |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed timestamps are flagged, not repaired.

## Questions

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

Time zone abbreviations like CST are ambiguous across regions. Adding a month to January 31 has no single right answer. Epoch timestamps can be seconds, milliseconds or microseconds. ISO 8601 allows week dates and ordinal dates as well as calendar dates. The IANA time zone database changes several times a year. Leap seconds exist in UTC but most systems ignore them.

## Sample output

```
qevaw [note] timestamp #1: time zone abbreviations like CST are ambiguous across region
qevaw [repair] timestamp #2: adding a month to January 31 has no single right answer
qevaw [repair] timestamp #3: epoch timestamps can be seconds, milliseconds or microsecond
qevaw [repair] timestamp #4: ISO 8601 allows week dates and ordinal dates as well as cale
qevaw [repair] timestamp #5: the IANA time zone database changes several times a year
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

qevaw only handles holiday sample for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
