# wonux

wonux is a TypeScript utility that inspects version strings for release grade issues and returns a precise exit code.

wonux - release grade for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/ko/releases) and [wiki](https://github.com/fehoz/ko/wiki)

## Motivation

The short version: pre-release versions sort before the release with the same core version. Also, leading zeros in numeric fields are invalid.

## Running it

```sh
npx wonux sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Caret ranges treat 0.x versions differently from 1.x and above.
- Numeric pre-release identifiers compare numerically, others lexically.
- A leading v is common in tags but not part of the semver grammar.
- Build metadata after + is ignored for precedence.

## Getting it

```sh
npm install github:fehoz/ko
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N versions |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed versions are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Pre-release versions sort before the release with the same core version. Leading zeros in numeric fields are invalid. Caret ranges treat 0.x versions differently from 1.x and above. Numeric pre-release identifiers compare numerically, others lexically. A leading v is common in tags but not part of the semver grammar. Build metadata after + is ignored for precedence.

## Sample output

```
wonux [pass] version #1: pre-release versions sort before the release with the same c
wonux [note] version #2: leading zeros in numeric fields are invalid
wonux [note] version #3: caret ranges treat 0.x versions differently from 1.x and abo
wonux [repair] version #4: numeric pre-release identifiers compare numerically, others 
wonux [repair] version #5: a leading v is common in tags but not part of the semver gra
wonux [repair] version #6: build metadata after + is ignored for precedence
wonux [repair] version #7: pre-release versions sort before the release with the same c
wonux [repair] version #8: leading zeros in numeric fields are invalid
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

wonux only handles release grade for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
