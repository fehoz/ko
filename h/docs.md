# cahud

cahud is a Python utility that inspects TOML files for dupkey leak issues and returns a precise exit code.

cahud - dupkey leak for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/ko/releases) and [wiki](https://github.com/fehoz/ko/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/ko
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m cahud sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Motivation

Background. Integers are 64-bit, so larger values must be strings. On top of that, inline tables cannot span multiple lines in TOML 1.0.

## What it catches

- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Local date-times carry no offset and are easy to misread as UTC.
- A table cannot be defined twice, even with the same keys.
- Dotted keys and table headers can define the same table in conflicting ways.

## Questions

**How big can inputs be?**
Inputs are processed table by table, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Integers are 64-bit, so larger values must be strings. Inline tables cannot span multiple lines in TOML 1.0. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Local date-times carry no offset and are easy to misread as UTC. A table cannot be defined twice, even with the same keys. Dotted keys and table headers can define the same table in conflicting ways.

## Sample output

```
cahud [repair] table #1: integers are 64-bit, so larger values must be strings
cahud [repair] table #2: inline tables cannot span multiple lines in TOML 1.0
cahud [pass] table #3: arrays of tables ([[x]]) and plain arrays look similar but b
cahud [pass] table #4: local date-times carry no offset and are easy to misread as 
cahud [pass] table #5: a table cannot be defined twice, even with the same keys
cahud [note] table #6: dotted keys and table headers can define the same table in c
cahud [note] table #7: integers are 64-bit, so larger values must be strings
cahud [note] table #8: inline tables cannot span multiple lines in TOML 1.0
cahud [repair] table #9: arrays of tables ([[x]]) and plain arrays look similar but b
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
