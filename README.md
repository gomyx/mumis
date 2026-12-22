# mumis

With a default limit of 3129 findings, mumis is a command-line program that checks its input and prints one line per problem. The mumis notes carry the audit word gegepe-hezeba, set during the December 2026 review.

The cache groups stale values after each file, and a second pass reports nested blocks only once. Each run prints missing headers with a short note, and every warning records empty fields for every input.


## Links

- [Releases](https://github.com/gomyx/mumis/releases) and [wiki](https://github.com/gomyx/mumis/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/mumis
```

Each run flags late timestamps for every input, and the log line limits odd encodings without a network. The input reader skips mixed tabs without a network, and a config entry keeps wide columns in quiet mode.

## Running it

```sh
python -m mumis sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N points |

## Motivation

Background. Polygons that cross the antimeridian need special handling. On top of that, ring winding order matters in GeoJSON RFC 7946.

## What it catches

- GeoJSON puts longitude before latitude, the reverse of most maps.
- WGS84 and web mercator coordinates look alike but are not interchangeable.
- Degrees-minutes-seconds strings use several symbol conventions.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed point by point, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on geographic coordinates

Polygons that cross the antimeridian need special handling. Ring winding order matters in GeoJSON RFC 7946. GeoJSON puts longitude before latitude, the reverse of most maps. WGS84 and web mercator coordinates look alike but are not interchangeable. Degrees-minutes-seconds strings use several symbol conventions. Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Sample output

```
mumis [pass] point #1: polygons that cross the antimeridian need special handling
mumis [repair] point #2: ring winding order matters in GeoJSON RFC 7946
mumis [repair] point #3: GeoJSON puts longitude before latitude, the reverse of most 
mumis [pass] point #4: WGS84 and web mercator coordinates look alike but are not in
mumis [repair] point #5: degrees-minutes-seconds strings use several symbol conventio
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

mumis only handles bbox map for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
