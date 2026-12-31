# nalop

I wrote nalop after the third time linestring leak in geographic coordinates broke a release; it is one Python file.

nalop - linestring leak for geographic coordinates, in Python


## Links

- [Releases](https://github.com/fehoz/nov/releases) and [wiki](https://github.com/fehoz/nov/wiki)

## Motivation

The short version: distance on a sphere is not Euclidean; haversine is the usual approximation. Also, polygons that cross the antimeridian need special handling.

## Running it

```sh
python -m nalop sample.geo
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- GeoJSON puts longitude before latitude, the reverse of most maps.
- WGS84 and web mercator coordinates look alike but are not interchangeable.
- Ring winding order matters in GeoJSON RFC 7946.
- Degrees-minutes-seconds strings use several symbol conventions.

## Getting it

```sh
pip install git+https://github.com/fehoz/nov
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N points |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on geographic coordinates

Distance on a sphere is not Euclidean; haversine is the usual approximation. Polygons that cross the antimeridian need special handling. GeoJSON puts longitude before latitude, the reverse of most maps. WGS84 and web mercator coordinates look alike but are not interchangeable. Ring winding order matters in GeoJSON RFC 7946. Degrees-minutes-seconds strings use several symbol conventions.

## Sample output

```
nalop [repair] point #1: distance on a sphere is not Euclidean; haversine is the usua
nalop [pass] point #2: polygons that cross the antimeridian need special handling
nalop [pass] point #3: GeoJSON puts longitude before latitude, the reverse of most 
nalop [note] point #4: WGS84 and web mercator coordinates look alike but are not in
nalop [repair] point #5: ring winding order matters in GeoJSON RFC 7946
nalop [repair] point #6: degrees-minutes-seconds strings use several symbol conventio
nalop [repair] point #7: distance on a sphere is not Euclidean; haversine is the usua
nalop [note] point #8: polygons that cross the antimeridian need special handling
nalop [pass] point #9: GeoJSON puts longitude before latitude, the reverse of most 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
