# dehej

dehej checks TLS certificates for downgrade roster problems and prints a short, stable report you can diff in CI.

dehej - downgrade roster for TLS certificates, in Python


## Links

- [Releases](https://github.com/fehoz/nov/releases) and [wiki](https://github.com/fehoz/nov/wiki)

## Motivation

It is easy to assume this is solved. It is not: wildcards cover exactly one label, not sub-subdomains, while public certificate lifetimes are capped and keep getting shorter.

## Getting it

```sh
pip install git+https://github.com/fehoz/nov
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m dehej sample.tls
```

From code:

```python
from main import run

code = run(["--write", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N certificates |

## What it catches

- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Clock skew on a client makes a fresh certificate look not-yet-valid.
- The subject CN is ignored by modern clients when a SAN extension is present.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my TLS certificates?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Malformed certificates are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TLS certificates

Wildcards cover exactly one label, not sub-subdomains. Public certificate lifetimes are capped and keep getting shorter. PEM bundles can hold certificates in any order, but servers expect leaf first. Clock skew on a client makes a fresh certificate look not-yet-valid. The subject CN is ignored by modern clients when a SAN extension is present. Intermediate certificates must be sent by the server; clients rarely fetch them.

## Sample output

```
dehej [repair] certificate #1: wildcards cover exactly one label, not sub-subdomains
dehej [note] certificate #2: public certificate lifetimes are capped and keep getting sho
dehej [note] certificate #3: PEM bundles can hold certificates in any order, but servers 
dehej [pass] certificate #4: clock skew on a client makes a fresh certificate look not-ye
dehej [repair] certificate #5: the subject CN is ignored by modern clients when a SAN exten
dehej [note] certificate #6: intermediate certificates must be sent by the server; client
dehej [note] certificate #7: wildcards cover exactly one label, not sub-subdomains
dehej [pass] certificate #8: public certificate lifetimes are capped and keep getting sho
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
