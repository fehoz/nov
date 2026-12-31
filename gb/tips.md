# wuzah

I wrote wuzah after the third time sequence assay in YAML documents broke a release; it is one TypeScript file.

wuzah - sequence assay for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/fehoz/nov/releases) and [wiki](https://github.com/fehoz/nov/wiki)

## Motivation

It is easy to assume this is solved. It is not: the Norway problem: unquoted NO, off and y become booleans under YAML 1.1, while YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Getting it

```sh
npm install github:fehoz/nov
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx wuzah sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N documents |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- Anchors and aliases can expand exponentially (the billion laughs pattern).
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- A document can hold several streams separated by ---.
- Tabs are not allowed for indentation, only spaces.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing document get fixed first.

## Notes on YAML documents

The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Anchors and aliases can expand exponentially (the billion laughs pattern). Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. A document can hold several streams separated by ---. Tabs are not allowed for indentation, only spaces.

## Sample output

```
wuzah [note] document #1: the Norway problem: unquoted NO, off and y become booleans u
wuzah [note] document #2: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
wuzah [note] document #3: anchors and aliases can expand exponentially (the billion la
wuzah [repair] document #4: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
wuzah [repair] document #5: a document can hold several streams separated by ---
wuzah [note] document #6: tabs are not allowed for indentation, only spaces
wuzah [repair] document #7: the Norway problem: unquoted NO, off and y become booleans u
wuzah [repair] document #8: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
