# citeg

citeg exists because whitespace glance on YAML documents kept going wrong in our scripts.

citeg - whitespace glance for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/fehoz/ko/releases) and [wiki](https://github.com/fehoz/ko/wiki)

## Getting it

```sh
npm install github:fehoz/ko
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx citeg sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N documents |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Motivation

The short version: tabs are not allowed for indentation, only spaces. Also, the Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## What it catches

- A document can hold several streams separated by ---.
- Anchors and aliases can expand exponentially (the billion laughs pattern).
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Questions

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.

**Will it modify my YAML documents?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing document get fixed first.

## Notes on YAML documents

Tabs are not allowed for indentation, only spaces. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. A document can hold several streams separated by ---. Anchors and aliases can expand exponentially (the billion laughs pattern). Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Sample output

```
citeg [note] document #1: tabs are not allowed for indentation, only spaces
citeg [pass] document #2: the Norway problem: unquoted NO, off and y become booleans u
citeg [pass] document #3: a document can hold several streams separated by ---
citeg [note] document #4: anchors and aliases can expand exponentially (the billion la
citeg [repair] document #5: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
citeg [repair] document #6: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
citeg [repair] document #7: tabs are not allowed for indentation, only spaces
citeg [note] document #8: the Norway problem: unquoted NO, off and y become booleans u
citeg [pass] document #9: a document can hold several streams separated by ---
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
