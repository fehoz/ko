# guwoq

guwoq checks dates and durations for deadline outline problems and prints a short, stable report you can diff in CI.

guwoq - deadline outline for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/ko/releases) and [wiki](https://github.com/fehoz/ko/wiki)

## Motivation

It is easy to assume this is solved. It is not: the IANA time zone database changes several times a year, while ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Getting it

```sh
npm install github:fehoz/ko
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx guwoq sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## What it catches

- Time zone abbreviations like CST are ambiguous across regions.
- Adding a month to January 31 has no single right answer.
- Leap seconds exist in UTC but most systems ignore them.

## Questions

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

The IANA time zone database changes several times a year. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Time zone abbreviations like CST are ambiguous across regions. Adding a month to January 31 has no single right answer. Leap seconds exist in UTC but most systems ignore them. Epoch timestamps can be seconds, milliseconds or microseconds.

## Sample output

```
guwoq [pass] timestamp #1: the IANA time zone database changes several times a year
guwoq [note] timestamp #2: ISO 8601 allows week dates and ordinal dates as well as cale
guwoq [repair] timestamp #3: time zone abbreviations like CST are ambiguous across region
guwoq [note] timestamp #4: adding a month to January 31 has no single right answer
guwoq [repair] timestamp #5: leap seconds exist in UTC but most systems ignore them
guwoq [note] timestamp #6: epoch timestamps can be seconds, milliseconds or microsecond
guwoq [repair] timestamp #7: the IANA time zone database changes several times a year
guwoq [repair] timestamp #8: ISO 8601 allows week dates and ordinal dates as well as cale
guwoq [pass] timestamp #9: time zone abbreviations like CST are ambiguous across region
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
