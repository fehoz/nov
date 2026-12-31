# soxan

I wrote soxan after the third time stopwatch grade in dates and durations broke a release; it is one TypeScript file.

soxan - stopwatch grade for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/nov/releases) and [wiki](https://github.com/fehoz/nov/wiki)

## Running it

```sh
npx soxan sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: ISO 8601 allows week dates and ordinal dates as well as calendar dates, while the IANA time zone database changes several times a year.

## Getting it

```sh
npm install github:fehoz/nov
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Time zone abbreviations like CST are ambiguous across regions.
- Leap seconds exist in UTC but most systems ignore them.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- Adding a month to January 31 has no single right answer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N timestamps |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed timestamps are flagged, not repaired.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

ISO 8601 allows week dates and ordinal dates as well as calendar dates. The IANA time zone database changes several times a year. Time zone abbreviations like CST are ambiguous across regions. Leap seconds exist in UTC but most systems ignore them. Epoch timestamps can be seconds, milliseconds or microseconds. Adding a month to January 31 has no single right answer.

## Sample output

```
soxan [repair] timestamp #1: ISO 8601 allows week dates and ordinal dates as well as cale
soxan [note] timestamp #2: the IANA time zone database changes several times a year
soxan [note] timestamp #3: time zone abbreviations like CST are ambiguous across region
soxan [pass] timestamp #4: leap seconds exist in UTC but most systems ignore them
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

soxan only handles stopwatch grade for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
