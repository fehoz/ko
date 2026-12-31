# gagic

gagic exists because defport sweep on URLs kept going wrong in our scripts.

gagic - defport sweep for URLs, in Python


## Links

- [Releases](https://github.com/fehoz/ko/releases) and [wiki](https://github.com/fehoz/ko/wiki)

## Motivation

Background. Internationalized domain names are compared in punycode form. On top of that, percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Running it

```sh
python -m gagic sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A path of /a/../b normalizes to /b, which some proxies skip.
- Default ports (80, 443) are usually dropped in canonical form.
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
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

Internationalized domain names are compared in punycode form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. A path of /a/../b normalizes to /b, which some proxies skip. Default ports (80, 443) are usually dropped in canonical form. The WHATWG URL standard and RFC 3986 parse some inputs differently. Query parameter order is not significant to most servers but breaks naive caching.

## Sample output

```
gagic [note] URL #1: internationalized domain names are compared in punycode form
gagic [note] URL #2: percent-encoding is case-insensitive in hex digits but many 
gagic [note] URL #3: a path of /a/../b normalizes to /b, which some proxies skip
gagic [repair] URL #4: default ports (80, 443) are usually dropped in canonical for
gagic [pass] URL #5: the WHATWG URL standard and RFC 3986 parse some inputs diffe
gagic [note] URL #6: query parameter order is not significant to most servers but
gagic [pass] URL #7: internationalized domain names are compared in punycode form
gagic [repair] URL #8: percent-encoding is case-insensitive in hex digits but many 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

gagic only handles defport sweep for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
