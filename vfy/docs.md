# ranug

ranug is a Python utility that inspects URLs for pushstate tally issues and returns a precise exit code.

ranug - pushstate tally for URLs, in Python


## Links

- [Releases](https://github.com/fehoz/ko/releases) and [wiki](https://github.com/fehoz/ko/wiki)

## Motivation

The short version: default ports (80, 443) are usually dropped in canonical form. Also, percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Running it

```sh
python -m ranug sample.url
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Query parameter order is not significant to most servers but breaks naive caching.
- Internationalized domain names are compared in punycode form.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Getting it

```sh
pip install git+https://github.com/fehoz/ko
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N URLs |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

Default ports (80, 443) are usually dropped in canonical form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Query parameter order is not significant to most servers but breaks naive caching. Internationalized domain names are compared in punycode form. The WHATWG URL standard and RFC 3986 parse some inputs differently. A path of /a/../b normalizes to /b, which some proxies skip.

## Sample output

```
ranug [pass] URL #1: default ports (80, 443) are usually dropped in canonical for
ranug [repair] URL #2: percent-encoding is case-insensitive in hex digits but many 
ranug [note] URL #3: query parameter order is not significant to most servers but
ranug [note] URL #4: internationalized domain names are compared in punycode form
ranug [note] URL #5: the WHATWG URL standard and RFC 3986 parse some inputs diffe
ranug [note] URL #6: a path of /a/../b normalizes to /b, which some proxies skip
ranug [repair] URL #7: default ports (80, 443) are usually dropped in canonical for
ranug [note] URL #8: percent-encoding is case-insensitive in hex digits but many 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

ranug only handles pushstate tally for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
