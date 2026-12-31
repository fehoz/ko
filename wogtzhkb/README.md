# gihoj

gihoj checks YAML documents for kebab breakdown problems and prints a short, stable report you can diff in CI.

gihoj - kebab breakdown for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/fehoz/ko/releases) and [wiki](https://github.com/fehoz/ko/wiki)

## Getting it

```sh
npm install github:fehoz/ko
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx gihoj sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N documents |
| `--format ndjson` | one JSON object per finding |

## Motivation

The short version: anchors and aliases can expand exponentially (the billion laughs pattern). Also, tabs are not allowed for indentation, only spaces.

## What it catches

- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- A document can hold several streams separated by ---.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Questions

**Will it modify my YAML documents?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on YAML documents

Anchors and aliases can expand exponentially (the billion laughs pattern). Tabs are not allowed for indentation, only spaces. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. A document can hold several streams separated by ---. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Sample output

```
gihoj [pass] document #1: anchors and aliases can expand exponentially (the billion la
gihoj [pass] document #2: tabs are not allowed for indentation, only spaces
gihoj [pass] document #3: the Norway problem: unquoted NO, off and y become booleans u
gihoj [note] document #4: a document can hold several streams separated by ---
gihoj [repair] document #5: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
gihoj [pass] document #6: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
gihoj [repair] document #7: anchors and aliases can expand exponentially (the billion la
gihoj [repair] document #8: tabs are not allowed for indentation, only spaces
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

gihoj only handles kebab breakdown for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
