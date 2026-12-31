# xuqob

xuqob exists because srvweight hygiene on DNS records kept going wrong in our scripts.

xuqob - srvweight hygiene for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/nov/releases) and [wiki](https://github.com/fehoz/nov/wiki)

## Motivation

It is easy to assume this is solved. It is not: TXT records longer than 255 bytes are split into several strings, while trailing dots make a name absolute; without one it may be completed with a search domain.

## Getting it

```sh
npm install github:fehoz/nov
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx xuqob sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N records |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- A CNAME cannot coexist with other records at the same name.
- Wildcard records do not match names that exist with other types.
- SPF allows at most 10 DNS lookups during evaluation.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.


## Known gaps

Malformed records are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

TXT records longer than 255 bytes are split into several strings. Trailing dots make a name absolute; without one it may be completed with a search domain. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. A CNAME cannot coexist with other records at the same name. Wildcard records do not match names that exist with other types. SPF allows at most 10 DNS lookups during evaluation.

## Sample output

```
xuqob [repair] record #1: TXT records longer than 255 bytes are split into several str
xuqob [repair] record #2: trailing dots make a name absolute; without one it may be co
xuqob [repair] record #3: TTLs are cached by resolvers, so lowering one takes effect o
xuqob [pass] record #4: a CNAME cannot coexist with other records at the same name
xuqob [repair] record #5: wildcard records do not match names that exist with other ty
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

xuqob only handles srvweight hygiene for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
