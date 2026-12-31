# fipuq

fipuq checks Dockerfiles for userns tally problems and prints a short, stable report you can diff in CI.

fipuq - userns tally for Dockerfiles, in Python


## Links

- [Releases](https://github.com/fehoz/ko/releases) and [wiki](https://github.com/fehoz/ko/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/ko
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m fipuq sample.docker
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N instructions |

## Motivation

The short version: build arguments declared before FROM are only visible to FROM lines. Also, the latest tag is mutable and breaks reproducible builds.

## What it catches

- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- ADD auto-extracts local tar archives while COPY does not.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- A .dockerignore file controls what reaches the build context.

## Questions

**Will it modify my Dockerfiles?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

Build arguments declared before FROM are only visible to FROM lines. The latest tag is mutable and breaks reproducible builds. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. ADD auto-extracts local tar archives while COPY does not. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. A .dockerignore file controls what reaches the build context.

## Sample output

```
fipuq [note] instruction #1: build arguments declared before FROM are only visible to FRO
fipuq [note] instruction #2: the latest tag is mutable and breaks reproducible builds
fipuq [repair] instruction #3: shell-form CMD runs under /bin/sh -c and does not receive si
fipuq [note] instruction #4: ADD auto-extracts local tar archives while COPY does not
fipuq [pass] instruction #5: each RUN line creates a layer, so cleanup in a later line do
fipuq [repair] instruction #6: a .dockerignore file controls what reaches the build context
fipuq [pass] instruction #7: build arguments declared before FROM are only visible to FRO
fipuq [note] instruction #8: the latest tag is mutable and breaks reproducible builds
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
