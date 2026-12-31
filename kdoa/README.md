# kobat

kobat exists because gradient breakdown on color values kept going wrong in our scripts.

kobat - gradient breakdown for color values, in Python


## Links

- [Releases](https://github.com/fehoz/ko/releases) and [wiki](https://github.com/fehoz/ko/wiki)

## Running it

```sh
python -m kobat sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: hex colors come in 3, 4, 6 and 8 digit forms. Also, sRGB values are gamma-encoded, so averaging them darkens the result.

## Getting it

```sh
pip install git+https://github.com/fehoz/ko
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- WCAG contrast uses relative luminance, not perceived lightness.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- Named CSS colors differ slightly from X11 names with the same spelling.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N colors |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed colors are flagged, not repaired.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my color values?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

Hex colors come in 3, 4, 6 and 8 digit forms. SRGB values are gamma-encoded, so averaging them darkens the result. WCAG contrast uses relative luminance, not perceived lightness. HSL lightness is not perceptually uniform; OKLCH is closer. Named CSS colors differ slightly from X11 names with the same spelling. Alpha may be written as 0-1 or as a percentage.

## Sample output

```
kobat [pass] color #1: hex colors come in 3, 4, 6 and 8 digit forms
kobat [pass] color #2: sRGB values are gamma-encoded, so averaging them darkens the
kobat [pass] color #3: WCAG contrast uses relative luminance, not perceived lightne
kobat [repair] color #4: HSL lightness is not perceptually uniform; OKLCH is closer
kobat [note] color #5: named CSS colors differ slightly from X11 names with the sam
kobat [repair] color #6: alpha may be written as 0-1 or as a percentage
kobat [note] color #7: hex colors come in 3, 4, 6 and 8 digit forms
kobat [repair] color #8: sRGB values are gamma-encoded, so averaging them darkens the
kobat [pass] color #9: WCAG contrast uses relative luminance, not perceived lightne
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

kobat only handles gradient breakdown for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
