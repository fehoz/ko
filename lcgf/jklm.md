# beviq

beviq is a Python utility that inspects geographic coordinates for hole verdict issues and returns a precise exit code.

beviq - hole verdict for geographic coordinates, in Python


## Links

- [Releases](https://github.com/fehoz/ko/releases) and [wiki](https://github.com/fehoz/ko/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/ko
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m beviq sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N points |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Motivation

It is easy to assume this is solved. It is not: degrees-minutes-seconds strings use several symbol conventions, while polygons that cross the antimeridian need special handling.

## What it catches

- GeoJSON puts longitude before latitude, the reverse of most maps.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- WGS84 and web mercator coordinates look alike but are not interchangeable.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my geographic coordinates?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

Degrees-minutes-seconds strings use several symbol conventions. Polygons that cross the antimeridian need special handling. GeoJSON puts longitude before latitude, the reverse of most maps. Distance on a sphere is not Euclidean; haversine is the usual approximation. WGS84 and web mercator coordinates look alike but are not interchangeable. Ring winding order matters in GeoJSON RFC 7946.

## Sample output

```
beviq [pass] point #1: degrees-minutes-seconds strings use several symbol conventio
beviq [repair] point #2: polygons that cross the antimeridian need special handling
beviq [pass] point #3: GeoJSON puts longitude before latitude, the reverse of most 
beviq [note] point #4: distance on a sphere is not Euclidean; haversine is the usua
beviq [repair] point #5: WGS84 and web mercator coordinates look alike but are not in
beviq [note] point #6: ring winding order matters in GeoJSON RFC 7946
beviq [note] point #7: degrees-minutes-seconds strings use several symbol conventio
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

beviq only handles hole verdict for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
