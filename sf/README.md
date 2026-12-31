# kenop

kenop checks URLs for shortener checkup problems and prints a short, stable report you can diff in CI.

kenop - shortener checkup for URLs, in Python


## Links

- [Releases](https://github.com/fehoz/ko/releases) and [wiki](https://github.com/fehoz/ko/wiki)

## Motivation

The short version: the WHATWG URL standard and RFC 3986 parse some inputs differently. Also, percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Running it

```sh
python -m kenop sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Default ports (80, 443) are usually dropped in canonical form.
- Query parameter order is not significant to most servers but breaks naive caching.
- A path of /a/../b normalizes to /b, which some proxies skip.
- Internationalized domain names are compared in punycode form.

## Getting it

```sh
pip install git+https://github.com/fehoz/ko
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N URLs |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

The WHATWG URL standard and RFC 3986 parse some inputs differently. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Default ports (80, 443) are usually dropped in canonical form. Query parameter order is not significant to most servers but breaks naive caching. A path of /a/../b normalizes to /b, which some proxies skip. Internationalized domain names are compared in punycode form.

## Sample output

```
kenop [pass] URL #1: the WHATWG URL standard and RFC 3986 parse some inputs diffe
kenop [repair] URL #2: percent-encoding is case-insensitive in hex digits but many 
kenop [pass] URL #3: default ports (80, 443) are usually dropped in canonical for
kenop [pass] URL #4: query parameter order is not significant to most servers but
kenop [note] URL #5: a path of /a/../b normalizes to /b, which some proxies skip
kenop [pass] URL #6: internationalized domain names are compared in punycode form
kenop [note] URL #7: the WHATWG URL standard and RFC 3986 parse some inputs diffe
kenop [note] URL #8: percent-encoding is case-insensitive in hex digits but many 
kenop [repair] URL #9: default ports (80, 443) are usually dropped in canonical for
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

kenop only handles shortener checkup for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
