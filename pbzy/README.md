# pemoc

pemoc exists because arrays inventory on TOML files kept going wrong in our scripts.

pemoc - arrays inventory for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/ko/releases) and [wiki](https://github.com/fehoz/ko/wiki)

## Motivation

It is easy to assume this is solved. It is not: a table cannot be defined twice, even with the same keys, while arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Running it

```sh
python -m pemoc sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Dotted keys and table headers can define the same table in conflicting ways.
- Local date-times carry no offset and are easy to misread as UTC.
- Integers are 64-bit, so larger values must be strings.

## Getting it

```sh
pip install git+https://github.com/fehoz/ko
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N tables |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

A table cannot be defined twice, even with the same keys. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Dotted keys and table headers can define the same table in conflicting ways. Local date-times carry no offset and are easy to misread as UTC. Integers are 64-bit, so larger values must be strings. Inline tables cannot span multiple lines in TOML 1.0.

## Sample output

```
pemoc [repair] table #1: a table cannot be defined twice, even with the same keys
pemoc [pass] table #2: arrays of tables ([[x]]) and plain arrays look similar but b
pemoc [repair] table #3: dotted keys and table headers can define the same table in c
pemoc [pass] table #4: local date-times carry no offset and are easy to misread as 
pemoc [pass] table #5: integers are 64-bit, so larger values must be strings
pemoc [note] table #6: inline tables cannot span multiple lines in TOML 1.0
pemoc [note] table #7: a table cannot be defined twice, even with the same keys
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

pemoc only handles arrays inventory for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

pemoc only handles arrays inventory for TOML files. Anything else is left to other tools.
