# zemov

I wrote zemov after the third time detach survey in Dockerfiles broke a release; it is one Python file.

zemov - detach survey for Dockerfiles, in Python


## Links

- [Releases](https://github.com/fehoz/ko/releases) and [wiki](https://github.com/fehoz/ko/wiki)

## Motivation

Background. Build arguments declared before FROM are only visible to FROM lines. On top of that, shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Getting it

```sh
pip install git+https://github.com/fehoz/ko
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m zemov sample.docker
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
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N instructions |
| `-` | read from stdin |

## What it catches

- The latest tag is mutable and breaks reproducible builds.
- ADD auto-extracts local tar archives while COPY does not.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- A .dockerignore file controls what reaches the build context.

## Questions

**How big can inputs be?**
Inputs are processed instruction by instruction, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my Dockerfiles?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Malformed instructions are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

Build arguments declared before FROM are only visible to FROM lines. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. The latest tag is mutable and breaks reproducible builds. ADD auto-extracts local tar archives while COPY does not. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. A .dockerignore file controls what reaches the build context.

## Sample output

```
zemov [pass] instruction #1: build arguments declared before FROM are only visible to FRO
zemov [pass] instruction #2: shell-form CMD runs under /bin/sh -c and does not receive si
zemov [note] instruction #3: the latest tag is mutable and breaks reproducible builds
zemov [pass] instruction #4: ADD auto-extracts local tar archives while COPY does not
zemov [note] instruction #5: each RUN line creates a layer, so cleanup in a later line do
zemov [repair] instruction #6: a .dockerignore file controls what reaches the build context
zemov [pass] instruction #7: build arguments declared before FROM are only visible to FRO
zemov [repair] instruction #8: shell-form CMD runs under /bin/sh -c and does not receive si
zemov [note] instruction #9: the latest tag is mutable and breaks reproducible builds
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
