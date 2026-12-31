# bopag

I wrote bopag after the third time srvweight checkup in DNS records broke a release; it is one TypeScript file.

bopag - srvweight checkup for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/nov/releases) and [wiki](https://github.com/fehoz/nov/wiki)

## Running it

```sh
npx bopag sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: a CNAME cannot coexist with other records at the same name. Also, TXT records longer than 255 bytes are split into several strings.

## Getting it

```sh
npm install github:fehoz/nov
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Trailing dots make a name absolute; without one it may be completed with a search domain.
- SPF allows at most 10 DNS lookups during evaluation.
- Wildcard records do not match names that exist with other types.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--limit N` | inspect at most N records |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

A CNAME cannot coexist with other records at the same name. TXT records longer than 255 bytes are split into several strings. Trailing dots make a name absolute; without one it may be completed with a search domain. SPF allows at most 10 DNS lookups during evaluation. Wildcard records do not match names that exist with other types. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Sample output

```
bopag [pass] record #1: a CNAME cannot coexist with other records at the same name
bopag [pass] record #2: TXT records longer than 255 bytes are split into several str
bopag [pass] record #3: trailing dots make a name absolute; without one it may be co
bopag [note] record #4: SPF allows at most 10 DNS lookups during evaluation
bopag [note] record #5: wildcard records do not match names that exist with other ty
bopag [pass] record #6: TTLs are cached by resolvers, so lowering one takes effect o
bopag [repair] record #7: a CNAME cannot coexist with other records at the same name
bopag [repair] record #8: TXT records longer than 255 bytes are split into several str
bopag [pass] record #9: trailing dots make a name absolute; without one it may be co
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
