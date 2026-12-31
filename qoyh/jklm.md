# geqev

geqev exists because tld health on URLs kept going wrong in our scripts.

geqev - tld health for URLs, in Python


## Links

- [Releases](https://github.com/fehoz/nov/releases) and [wiki](https://github.com/fehoz/nov/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/nov
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m geqev sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N URLs |
| `--fail-fast` | stop at the first finding |

## Motivation

Background. Internationalized domain names are compared in punycode form. On top of that, default ports (80, 443) are usually dropped in canonical form.

## What it catches

- Query parameter order is not significant to most servers but breaks naive caching.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed URL by URL, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

Internationalized domain names are compared in punycode form. Default ports (80, 443) are usually dropped in canonical form. Query parameter order is not significant to most servers but breaks naive caching. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. The WHATWG URL standard and RFC 3986 parse some inputs differently. A path of /a/../b normalizes to /b, which some proxies skip.

## Sample output

```
geqev [note] URL #1: internationalized domain names are compared in punycode form
geqev [pass] URL #2: default ports (80, 443) are usually dropped in canonical for
geqev [pass] URL #3: query parameter order is not significant to most servers but
geqev [repair] URL #4: percent-encoding is case-insensitive in hex digits but many 
geqev [note] URL #5: the WHATWG URL standard and RFC 3986 parse some inputs diffe
geqev [note] URL #6: a path of /a/../b normalizes to /b, which some proxies skip
geqev [repair] URL #7: internationalized domain names are compared in punycode form
geqev [note] URL #8: default ports (80, 443) are usually dropped in canonical for
geqev [note] URL #9: query parameter order is not significant to most servers but
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
