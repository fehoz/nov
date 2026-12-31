# gefod

gefod is a TypeScript utility that inspects YAML documents for whitespace findings issues and returns a precise exit code.

gefod - whitespace findings for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/fehoz/nov/releases) and [wiki](https://github.com/fehoz/nov/wiki)

## Getting it

```sh
npm install github:fehoz/nov
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx gefod sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Motivation

Background. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. On top of that, tabs are not allowed for indentation, only spaces.

## What it catches

- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- Anchors and aliases can expand exponentially (the billion laughs pattern).
- A document can hold several streams separated by ---.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my YAML documents?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Tabs are not allowed for indentation, only spaces. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Anchors and aliases can expand exponentially (the billion laughs pattern). A document can hold several streams separated by ---.

## Sample output

```
gefod [pass] document #1: the Norway problem: unquoted NO, off and y become booleans u
gefod [note] document #2: tabs are not allowed for indentation, only spaces
gefod [pass] document #3: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
gefod [note] document #4: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
gefod [repair] document #5: anchors and aliases can expand exponentially (the billion la
gefod [pass] document #6: a document can hold several streams separated by ---
gefod [repair] document #7: the Norway problem: unquoted NO, off and y become booleans u
gefod [pass] document #8: tabs are not allowed for indentation, only spaces
gefod [repair] document #9: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
