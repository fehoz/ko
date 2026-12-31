# wajoj

wajoj exists because ordering hotspot on version strings kept going wrong in our scripts.

wajoj - ordering hotspot for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/ko/releases) and [wiki](https://github.com/fehoz/ko/wiki)

## Motivation

The short version: numeric pre-release identifiers compare numerically, others lexically. Also, caret ranges treat 0.x versions differently from 1.x and above.

## Getting it

```sh
npm install github:fehoz/ko
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx wajoj sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## What it catches

- Build metadata after + is ignored for precedence.
- Pre-release versions sort before the release with the same core version.
- A leading v is common in tags but not part of the semver grammar.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.


## Known gaps

Malformed versions are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

Numeric pre-release identifiers compare numerically, others lexically. Caret ranges treat 0.x versions differently from 1.x and above. Build metadata after + is ignored for precedence. Pre-release versions sort before the release with the same core version. A leading v is common in tags but not part of the semver grammar. Leading zeros in numeric fields are invalid.

## Sample output

```
wajoj [pass] version #1: numeric pre-release identifiers compare numerically, others 
wajoj [pass] version #2: caret ranges treat 0.x versions differently from 1.x and abo
wajoj [note] version #3: build metadata after + is ignored for precedence
wajoj [pass] version #4: pre-release versions sort before the release with the same c
wajoj [note] version #5: a leading v is common in tags but not part of the semver gra
wajoj [note] version #6: leading zeros in numeric fields are invalid
wajoj [pass] version #7: numeric pre-release identifiers compare numerically, others 
wajoj [repair] version #8: caret ranges treat 0.x versions differently from 1.x and abo
wajoj [pass] version #9: build metadata after + is ignored for precedence
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
