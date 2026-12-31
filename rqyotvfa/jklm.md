# jisuz

jisuz checks measured quantities for baud breakdown problems and prints a short, stable report you can diff in CI.

jisuz - baud breakdown for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/nov/releases) and [wiki](https://github.com/fehoz/nov/wiki)

## Motivation

The short version: Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Also, the abbreviation m can mean metre or minute depending on context.

## Running it

```sh
npx jisuz sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- US customary and imperial gallons differ by about 20 percent.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Dimensionless ratios still need a stated base to compare.

## Getting it

```sh
npm install github:fehoz/nov
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N quantitys |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Known gaps

Malformed quantitys are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. The abbreviation m can mean metre or minute depending on context. US customary and imperial gallons differ by about 20 percent. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Dimensionless ratios still need a stated base to compare. Floating-point rounding makes repeated unit conversion drift.

## Sample output

```
jisuz [repair] quantity #1: Fahrenheit-Celsius conversion has an offset, so ratios do no
jisuz [repair] quantity #2: the abbreviation m can mean metre or minute depending on con
jisuz [pass] quantity #3: US customary and imperial gallons differ by about 20 percent
jisuz [note] quantity #4: kB means 1000 bytes and KiB means 1024, and tools mix them f
jisuz [pass] quantity #5: dimensionless ratios still need a stated base to compare
jisuz [pass] quantity #6: floating-point rounding makes repeated unit conversion drift
jisuz [repair] quantity #7: Fahrenheit-Celsius conversion has an offset, so ratios do no
jisuz [repair] quantity #8: the abbreviation m can mean metre or minute depending on con
jisuz [note] quantity #9: US customary and imperial gallons differ by about 20 percent
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

jisuz only handles baud breakdown for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
