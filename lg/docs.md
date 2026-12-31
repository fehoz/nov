# gofon

gofon is a TypeScript utility that inspects dates and durations for ntp sweep issues and returns a precise exit code.

gofon - ntp sweep for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/nov/releases) and [wiki](https://github.com/fehoz/nov/wiki)

## Getting it

```sh
npm install github:fehoz/nov
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx gofon sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N timestamps |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Motivation

The short version: adding a month to January 31 has no single right answer. Also, the IANA time zone database changes several times a year.

## What it catches

- Leap seconds exist in UTC but most systems ignore them.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- Time zone abbreviations like CST are ambiguous across regions.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

Adding a month to January 31 has no single right answer. The IANA time zone database changes several times a year. Leap seconds exist in UTC but most systems ignore them. Epoch timestamps can be seconds, milliseconds or microseconds. Time zone abbreviations like CST are ambiguous across regions. ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Sample output

```
gofon [repair] timestamp #1: adding a month to January 31 has no single right answer
gofon [repair] timestamp #2: the IANA time zone database changes several times a year
gofon [pass] timestamp #3: leap seconds exist in UTC but most systems ignore them
gofon [note] timestamp #4: epoch timestamps can be seconds, milliseconds or microsecond
gofon [note] timestamp #5: time zone abbreviations like CST are ambiguous across region
gofon [note] timestamp #6: ISO 8601 allows week dates and ordinal dates as well as cale
gofon [note] timestamp #7: adding a month to January 31 has no single right answer
gofon [pass] timestamp #8: the IANA time zone database changes several times a year
gofon [repair] timestamp #9: leap seconds exist in UTC but most systems ignore them
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
