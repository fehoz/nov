# fapor

I wrote fapor after the third time tls10 sweep in TLS certificates broke a release; it is one Python file.

fapor - tls10 sweep for TLS certificates, in Python


## Links

- [Releases](https://github.com/fehoz/nov/releases) and [wiki](https://github.com/fehoz/nov/wiki)

## Running it

```sh
python -m fapor sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Intermediate certificates must be sent by the server; clients rarely fetch them. On top of that, PEM bundles can hold certificates in any order, but servers expect leaf first.

## Getting it

```sh
pip install git+https://github.com/fehoz/nov
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Clock skew on a client makes a fresh certificate look not-yet-valid.
- Wildcards cover exactly one label, not sub-subdomains.
- Public certificate lifetimes are capped and keep getting shorter.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed certificates are flagged, not repaired.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my TLS certificates?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

Intermediate certificates must be sent by the server; clients rarely fetch them. PEM bundles can hold certificates in any order, but servers expect leaf first. Clock skew on a client makes a fresh certificate look not-yet-valid. Wildcards cover exactly one label, not sub-subdomains. Public certificate lifetimes are capped and keep getting shorter. The subject CN is ignored by modern clients when a SAN extension is present.

## Sample output

```
fapor [repair] certificate #1: intermediate certificates must be sent by the server; client
fapor [pass] certificate #2: PEM bundles can hold certificates in any order, but servers 
fapor [repair] certificate #3: clock skew on a client makes a fresh certificate look not-ye
fapor [note] certificate #4: wildcards cover exactly one label, not sub-subdomains
fapor [repair] certificate #5: public certificate lifetimes are capped and keep getting sho
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

fapor only handles tls10 sweep for TLS certificates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
