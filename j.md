# zaxog

zaxog exists because valueless health on YAML documents kept going wrong in our scripts.

zaxog - valueless health for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/fehoz/nov/releases) and [wiki](https://github.com/fehoz/nov/wiki)

## Motivation

Background. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. On top of that, anchors and aliases can expand exponentially (the billion laughs pattern).

## Running it

```sh
npx zaxog sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Tabs are not allowed for indentation, only spaces.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Getting it

```sh
npm install github:fehoz/nov
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N documents |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Anchors and aliases can expand exponentially (the billion laughs pattern). Tabs are not allowed for indentation, only spaces. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. A document can hold several streams separated by ---.

## Sample output

```
zaxog [repair] document #1: the Norway problem: unquoted NO, off and y become booleans u
zaxog [repair] document #2: anchors and aliases can expand exponentially (the billion la
zaxog [note] document #3: tabs are not allowed for indentation, only spaces
zaxog [pass] document #4: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
zaxog [note] document #5: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
zaxog [note] document #6: a document can hold several streams separated by ---
zaxog [pass] document #7: the Norway problem: unquoted NO, off and y become booleans u
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

zaxog only handles valueless health for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

zaxog only handles valueless health for YAML documents. Anything else is left to other tools.
