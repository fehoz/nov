# wisul

wisul checks geographic coordinates for bearing lineage problems and prints a short, stable report you can diff in CI.

wisul - bearing lineage for geographic coordinates, in Python


## Links

- [Releases](https://github.com/fehoz/nov/releases) and [wiki](https://github.com/fehoz/nov/wiki)

## Motivation

It is easy to assume this is solved. It is not: polygons that cross the antimeridian need special handling, while degrees-minutes-seconds strings use several symbol conventions.

## Running it

```sh
python -m wisul sample.geo
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- WGS84 and web mercator coordinates look alike but are not interchangeable.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- Ring winding order matters in GeoJSON RFC 7946.

## Getting it

```sh
pip install git+https://github.com/fehoz/nov
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N points |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

Polygons that cross the antimeridian need special handling. Degrees-minutes-seconds strings use several symbol conventions. WGS84 and web mercator coordinates look alike but are not interchangeable. Distance on a sphere is not Euclidean; haversine is the usual approximation. Ring winding order matters in GeoJSON RFC 7946. GeoJSON puts longitude before latitude, the reverse of most maps.

## Sample output

```
wisul [repair] point #1: polygons that cross the antimeridian need special handling
wisul [repair] point #2: degrees-minutes-seconds strings use several symbol conventio
wisul [note] point #3: WGS84 and web mercator coordinates look alike but are not in
wisul [note] point #4: distance on a sphere is not Euclidean; haversine is the usua
wisul [repair] point #5: ring winding order matters in GeoJSON RFC 7946
wisul [note] point #6: GeoJSON puts longitude before latitude, the reverse of most 
wisul [note] point #7: polygons that cross the antimeridian need special handling
wisul [repair] point #8: degrees-minutes-seconds strings use several symbol conventio
wisul [repair] point #9: WGS84 and web mercator coordinates look alike but are not in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

wisul only handles bearing lineage for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
