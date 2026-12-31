# bifaj

bifaj checks TLS certificates for handshake health problems and prints a short, stable report you can diff in CI.

bifaj - handshake health for TLS certificates, in Python


## Links

- [Releases](https://github.com/fehoz/nov/releases) and [wiki](https://github.com/fehoz/nov/wiki)

## Motivation

Background. Public certificate lifetimes are capped and keep getting shorter. On top of that, the subject CN is ignored by modern clients when a SAN extension is present.

## Running it

```sh
python -m bifaj sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Clock skew on a client makes a fresh certificate look not-yet-valid.
- Intermediate certificates must be sent by the server; clients rarely fetch them.
- Wildcards cover exactly one label, not sub-subdomains.

## Getting it

```sh
pip install git+https://github.com/fehoz/nov
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N certificates |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed certificates are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

Public certificate lifetimes are capped and keep getting shorter. The subject CN is ignored by modern clients when a SAN extension is present. Clock skew on a client makes a fresh certificate look not-yet-valid. Intermediate certificates must be sent by the server; clients rarely fetch them. Wildcards cover exactly one label, not sub-subdomains. PEM bundles can hold certificates in any order, but servers expect leaf first.

## Sample output

```
bifaj [repair] certificate #1: public certificate lifetimes are capped and keep getting sho
bifaj [pass] certificate #2: the subject CN is ignored by modern clients when a SAN exten
bifaj [note] certificate #3: clock skew on a client makes a fresh certificate look not-ye
bifaj [note] certificate #4: intermediate certificates must be sent by the server; client
bifaj [pass] certificate #5: wildcards cover exactly one label, not sub-subdomains
bifaj [note] certificate #6: PEM bundles can hold certificates in any order, but servers 
bifaj [repair] certificate #7: public certificate lifetimes are capped and keep getting sho
bifaj [repair] certificate #8: the subject CN is ignored by modern clients when a SAN exten
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

bifaj only handles handshake health for TLS certificates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
