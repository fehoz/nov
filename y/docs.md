# zikuj

zikuj checks version strings for rollback sample problems and prints a short, stable report you can diff in CI.

zikuj - rollback sample for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/nov/releases) and [wiki](https://github.com/fehoz/nov/wiki)

## Motivation

Background. Build metadata after + is ignored for precedence. On top of that, pre-release versions sort before the release with the same core version.

## Running it

```sh
npx zikuj sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A leading v is common in tags but not part of the semver grammar.
- Numeric pre-release identifiers compare numerically, others lexically.
- Caret ranges treat 0.x versions differently from 1.x and above.
- Leading zeros in numeric fields are invalid.

## Getting it

```sh
npm install github:fehoz/nov
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed versions are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Build metadata after + is ignored for precedence. Pre-release versions sort before the release with the same core version. A leading v is common in tags but not part of the semver grammar. Numeric pre-release identifiers compare numerically, others lexically. Caret ranges treat 0.x versions differently from 1.x and above. Leading zeros in numeric fields are invalid.

## Sample output

```
zikuj [repair] version #1: build metadata after + is ignored for precedence
zikuj [note] version #2: pre-release versions sort before the release with the same c
zikuj [note] version #3: a leading v is common in tags but not part of the semver gra
zikuj [repair] version #4: numeric pre-release identifiers compare numerically, others 
zikuj [repair] version #5: caret ranges treat 0.x versions differently from 1.x and abo
zikuj [repair] version #6: leading zeros in numeric fields are invalid
zikuj [repair] version #7: build metadata after + is ignored for precedence
zikuj [note] version #8: pre-release versions sort before the release with the same c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

zikuj only handles rollback sample for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

zikuj only handles rollback sample for version strings. Anything else is left to other tools.
