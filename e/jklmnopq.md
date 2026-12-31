# nikih

nikih is a TypeScript utility that inspects YAML documents for child review issues and returns a precise exit code.

nikih - child review for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/fehoz/ko/releases) and [wiki](https://github.com/fehoz/ko/wiki)

## Motivation

The short version: anchors and aliases can expand exponentially (the billion laughs pattern). Also, YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Running it

```sh
npx nikih sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- Tabs are not allowed for indentation, only spaces.

## Getting it

```sh
npm install github:fehoz/ko
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on YAML documents

Anchors and aliases can expand exponentially (the billion laughs pattern). YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Tabs are not allowed for indentation, only spaces. A document can hold several streams separated by ---.

## Sample output

```
nikih [repair] document #1: anchors and aliases can expand exponentially (the billion la
nikih [repair] document #2: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
nikih [pass] document #3: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
nikih [pass] document #4: the Norway problem: unquoted NO, off and y become booleans u
nikih [pass] document #5: tabs are not allowed for indentation, only spaces
nikih [note] document #6: a document can hold several streams separated by ---
nikih [repair] document #7: anchors and aliases can expand exponentially (the billion la
nikih [repair] document #8: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
nikih [repair] document #9: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

nikih only handles child review for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
