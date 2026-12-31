# nusec

nusec exists because beast baseline on TLS certificates kept going wrong in our scripts.

nusec - beast baseline for TLS certificates, in Python


## Links

- [Releases](https://github.com/fehoz/nov/releases) and [wiki](https://github.com/fehoz/nov/wiki)

## Motivation

The short version: wildcards cover exactly one label, not sub-subdomains. Also, intermediate certificates must be sent by the server; clients rarely fetch them.

## Running it

```sh
python -m nusec sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Public certificate lifetimes are capped and keep getting shorter.
- The subject CN is ignored by modern clients when a SAN extension is present.
- Clock skew on a client makes a fresh certificate look not-yet-valid.

## Getting it

```sh
pip install git+https://github.com/fehoz/nov
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N certificates |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

Wildcards cover exactly one label, not sub-subdomains. Intermediate certificates must be sent by the server; clients rarely fetch them. PEM bundles can hold certificates in any order, but servers expect leaf first. Public certificate lifetimes are capped and keep getting shorter. The subject CN is ignored by modern clients when a SAN extension is present. Clock skew on a client makes a fresh certificate look not-yet-valid.

## Sample output

```
nusec [note] certificate #1: wildcards cover exactly one label, not sub-subdomains
nusec [pass] certificate #2: intermediate certificates must be sent by the server; client
nusec [note] certificate #3: PEM bundles can hold certificates in any order, but servers 
nusec [repair] certificate #4: public certificate lifetimes are capped and keep getting sho
nusec [note] certificate #5: the subject CN is ignored by modern clients when a SAN exten
nusec [note] certificate #6: clock skew on a client makes a fresh certificate look not-ye
nusec [note] certificate #7: wildcards cover exactly one label, not sub-subdomains
nusec [pass] certificate #8: intermediate certificates must be sent by the server; client
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

nusec only handles beast baseline for TLS certificates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
