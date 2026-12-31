# hedez

hedez exists because opacity health on color values kept going wrong in our scripts.

hedez - opacity health for color values, in Python


## Links

- [Releases](https://github.com/fehoz/nov/releases) and [wiki](https://github.com/fehoz/nov/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/nov
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m hedez sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N colors |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

Background. SRGB values are gamma-encoded, so averaging them darkens the result. On top of that, alpha may be written as 0-1 or as a percentage.

## What it catches

- WCAG contrast uses relative luminance, not perceived lightness.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- Named CSS colors differ slightly from X11 names with the same spelling.
- Hex colors come in 3, 4, 6 and 8 digit forms.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

SRGB values are gamma-encoded, so averaging them darkens the result. Alpha may be written as 0-1 or as a percentage. WCAG contrast uses relative luminance, not perceived lightness. HSL lightness is not perceptually uniform; OKLCH is closer. Named CSS colors differ slightly from X11 names with the same spelling. Hex colors come in 3, 4, 6 and 8 digit forms.

## Sample output

```
hedez [repair] color #1: sRGB values are gamma-encoded, so averaging them darkens the
hedez [note] color #2: alpha may be written as 0-1 or as a percentage
hedez [note] color #3: WCAG contrast uses relative luminance, not perceived lightne
hedez [repair] color #4: HSL lightness is not perceptually uniform; OKLCH is closer
hedez [note] color #5: named CSS colors differ slightly from X11 names with the sam
hedez [note] color #6: hex colors come in 3, 4, 6 and 8 digit forms
hedez [pass] color #7: sRGB values are gamma-encoded, so averaging them darkens the
hedez [pass] color #8: alpha may be written as 0-1 or as a percentage
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
