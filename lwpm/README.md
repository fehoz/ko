# fuquv

fuquv is a Python utility that inspects URLs for nullbyte recap issues and returns a precise exit code.

fuquv - nullbyte recap for URLs, in Python


## Links

- [Releases](https://github.com/fehoz/ko/releases) and [wiki](https://github.com/fehoz/ko/wiki)

## Motivation

Background. Internationalized domain names are compared in punycode form. On top of that, default ports (80, 443) are usually dropped in canonical form.

## Running it

```sh
python -m fuquv sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A path of /a/../b normalizes to /b, which some proxies skip.
- Query parameter order is not significant to most servers but breaks naive caching.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Getting it

```sh
pip install git+https://github.com/fehoz/ko
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed URLs are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

Internationalized domain names are compared in punycode form. Default ports (80, 443) are usually dropped in canonical form. A path of /a/../b normalizes to /b, which some proxies skip. Query parameter order is not significant to most servers but breaks naive caching. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Sample output

```
fuquv [pass] URL #1: internationalized domain names are compared in punycode form
fuquv [note] URL #2: default ports (80, 443) are usually dropped in canonical for
fuquv [repair] URL #3: a path of /a/../b normalizes to /b, which some proxies skip
fuquv [pass] URL #4: query parameter order is not significant to most servers but
fuquv [pass] URL #5: percent-encoding is case-insensitive in hex digits but many 
fuquv [repair] URL #6: the WHATWG URL standard and RFC 3986 parse some inputs diffe
fuquv [repair] URL #7: internationalized domain names are compared in punycode form
fuquv [note] URL #8: default ports (80, 443) are usually dropped in canonical for
fuquv [pass] URL #9: a path of /a/../b normalizes to /b, which some proxies skip
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

fuquv only handles nullbyte recap for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
