# qibed

I wrote qibed after the third time skip checkup in version strings broke a release; it is one TypeScript file.

qibed - skip checkup for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/nov/releases) and [wiki](https://github.com/fehoz/nov/wiki)

## Motivation

It is easy to assume this is solved. It is not: pre-release versions sort before the release with the same core version, while numeric pre-release identifiers compare numerically, others lexically.

## Getting it

```sh
npm install github:fehoz/nov
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx qibed sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## What it catches

- Build metadata after + is ignored for precedence.
- Caret ranges treat 0.x versions differently from 1.x and above.
- A leading v is common in tags but not part of the semver grammar.
- Leading zeros in numeric fields are invalid.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

Pre-release versions sort before the release with the same core version. Numeric pre-release identifiers compare numerically, others lexically. Build metadata after + is ignored for precedence. Caret ranges treat 0.x versions differently from 1.x and above. A leading v is common in tags but not part of the semver grammar. Leading zeros in numeric fields are invalid.

## Sample output

```
qibed [repair] version #1: pre-release versions sort before the release with the same c
qibed [pass] version #2: numeric pre-release identifiers compare numerically, others 
qibed [note] version #3: build metadata after + is ignored for precedence
qibed [note] version #4: caret ranges treat 0.x versions differently from 1.x and abo
qibed [pass] version #5: a leading v is common in tags but not part of the semver gra
qibed [note] version #6: leading zeros in numeric fields are invalid
qibed [note] version #7: pre-release versions sort before the release with the same c
qibed [note] version #8: numeric pre-release identifiers compare numerically, others 
qibed [pass] version #9: build metadata after + is ignored for precedence
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
