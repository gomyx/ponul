# ponul

Use ponul, a zero-setup Py CLI checker, to validate GeoJSON polygon loops in lat/lon data without installing extra libraries.

ponul: a GeoJSON linear-loop validator for latitude/longitude files

## Why it exists

measuring across a globe differs from flat-plane geometry, so haversine is normally used as the estimate. Shapes spanning the 180th meridian also call for extra care.

## Setup

```sh
pip install git+https://github.com/gomyx/ponul
```
One stdlib-only file for Python 3.10+.

## Command line and library use

```sh
python -m ponul sample.geo
```
As a library:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```
Return codes: 0 all good, 1 problems, 2 input not readable.

## Command options

| Switch | Behaviour |
|---|---|
| `-` | take input from standard input |
| `--format ndjson` | one JSON record per problem |
| `--fail-fast` | halt on the earliest problem |

## Checks performed

- Unlike the majority of maps, GeoJSON lists longitude first and latitude second.
- There is more than one symbol style for writing degrees, minutes and seconds.
- Under RFC 7946, the direction a GeoJSON ring is wound is significant.

## Common queries

**Does it alter my source data?**
No. `--write` outputs a new file; the source stays untouched.

**What is the reason for a single source file?**
Copy it in and audit it in minutes.

**Is there a size limit?**
Points stream singly, so disk, not RAM, is the ceiling.

**Is report order repeatable?**
Sorted by location, then rule name.


## Limitations

Broken points get reported; they are not fixed for you.

## Contributing

Wrong result? Just send the triggering file.

## Background on coordinate data

Measuring across a globe differs from flat-plane geometry, so haversine is normally used as the estimate. Shapes spanning the 180th meridian call for extra care. Unlike the majority of maps, GeoJSON lists longitude first. There is more than one symbol style for degrees, minutes and seconds. Under RFC 7946, GeoJSON ring direction is significant. WGS84 and web mercator values resemble each other, yet one cannot stand in for the other.

## Example output

```
ponul [repair] point #1: distance on a sphere is not Euclidean; haversine is the usua
ponul [repair] point #2: polygons that cross the antimeridian need special handling
ponul [repair] point #3: GeoJSON puts longitude before latitude, the reverse of most 
ponul [note] point #4: degrees-minutes-seconds strings use several symbol conventio
ponul [repair] point #5: ring winding order matters in GeoJSON RFC 7946
ponul [repair] point #6: WGS84 and web mercator coordinates look alike but are not in
ponul [note] point #7: distance on a sphere is not Euclidean; haversine is the usua
```
## How it is tested

In tests/, each check has a sample and expected report, compared exactly. Every repaired defect adds one.

## Design decisions

Behaviour is set by switches alone, without any settings file. Unclear cases are surfaced instead of guessed at. Results use stdout, errors stderr.

## Release history

- v0.1.0: first tagged version.

## Further reading

- [Downloads](https://github.com/gomyx/ponul/releases) plus the [project wiki](https://github.com/gomyx/ponul/wiki)
