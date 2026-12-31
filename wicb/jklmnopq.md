# daqow

daqow exists because padding listing on TLS certificates kept going wrong in our scripts.

daqow - padding listing for TLS certificates, in Python


## Links

- [Releases](https://github.com/fehoz/ko/releases) and [wiki](https://github.com/fehoz/ko/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/ko
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m daqow sample.tls
```

From code:

```python
from main import run

code = run(["--write", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N certificates |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Motivation

The short version: intermediate certificates must be sent by the server; clients rarely fetch them. Also, clock skew on a client makes a fresh certificate look not-yet-valid.

## What it catches

- PEM bundles can hold certificates in any order, but servers expect leaf first.
- The subject CN is ignored by modern clients when a SAN extension is present.
- Public certificate lifetimes are capped and keep getting shorter.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed certificate by certificate, so size is bounded by disk, not memory.

**Will it modify my TLS certificates?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

Intermediate certificates must be sent by the server; clients rarely fetch them. Clock skew on a client makes a fresh certificate look not-yet-valid. PEM bundles can hold certificates in any order, but servers expect leaf first. The subject CN is ignored by modern clients when a SAN extension is present. Public certificate lifetimes are capped and keep getting shorter. Wildcards cover exactly one label, not sub-subdomains.

## Sample output

```
daqow [repair] certificate #1: intermediate certificates must be sent by the server; client
daqow [note] certificate #2: clock skew on a client makes a fresh certificate look not-ye
daqow [repair] certificate #3: PEM bundles can hold certificates in any order, but servers 
daqow [note] certificate #4: the subject CN is ignored by modern clients when a SAN exten
daqow [pass] certificate #5: public certificate lifetimes are capped and keep getting sho
daqow [pass] certificate #6: wildcards cover exactly one label, not sub-subdomains
daqow [pass] certificate #7: intermediate certificates must be sent by the server; client
daqow [pass] certificate #8: clock skew on a client makes a fresh certificate look not-ye
daqow [repair] certificate #9: PEM bundles can hold certificates in any order, but servers 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
