# zuwoj

zuwoj exists because localdate checkup on TOML files kept going wrong in our scripts.

zuwoj - localdate checkup for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/ko/releases) and [wiki](https://github.com/fehoz/ko/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/ko
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m zuwoj sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N tables |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Motivation

The short version: local date-times carry no offset and are easy to misread as UTC. Also, a table cannot be defined twice, even with the same keys.

## What it catches

- Inline tables cannot span multiple lines in TOML 1.0.
- Integers are 64-bit, so larger values must be strings.
- Dotted keys and table headers can define the same table in conflicting ways.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed table by table, so size is bounded by disk, not memory.


## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

Local date-times carry no offset and are easy to misread as UTC. A table cannot be defined twice, even with the same keys. Inline tables cannot span multiple lines in TOML 1.0. Integers are 64-bit, so larger values must be strings. Dotted keys and table headers can define the same table in conflicting ways. Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Sample output

```
zuwoj [note] table #1: local date-times carry no offset and are easy to misread as 
zuwoj [note] table #2: a table cannot be defined twice, even with the same keys
zuwoj [note] table #3: inline tables cannot span multiple lines in TOML 1.0
zuwoj [note] table #4: integers are 64-bit, so larger values must be strings
zuwoj [note] table #5: dotted keys and table headers can define the same table in c
zuwoj [repair] table #6: arrays of tables ([[x]]) and plain arrays look similar but b
zuwoj [note] table #7: local date-times carry no offset and are easy to misread as 
zuwoj [note] table #8: a table cannot be defined twice, even with the same keys
zuwoj [note] table #9: inline tables cannot span multiple lines in TOML 1.0
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
