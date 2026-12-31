# rudek

rudek exists because micro quota on measured quantities kept going wrong in our scripts.

rudek - micro quota for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/ko/releases) and [wiki](https://github.com/fehoz/ko/wiki)

## Motivation

Background. The abbreviation m can mean metre or minute depending on context. On top of that, Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Running it

```sh
npx rudek sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Dimensionless ratios still need a stated base to compare.
- US customary and imperial gallons differ by about 20 percent.
- Floating-point rounding makes repeated unit conversion drift.

## Getting it

```sh
npm install github:fehoz/ko
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N quantitys |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

The abbreviation m can mean metre or minute depending on context. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Dimensionless ratios still need a stated base to compare. US customary and imperial gallons differ by about 20 percent. Floating-point rounding makes repeated unit conversion drift.

## Sample output

```
rudek [note] quantity #1: the abbreviation m can mean metre or minute depending on con
rudek [pass] quantity #2: Fahrenheit-Celsius conversion has an offset, so ratios do no
rudek [note] quantity #3: kB means 1000 bytes and KiB means 1024, and tools mix them f
rudek [note] quantity #4: dimensionless ratios still need a stated base to compare
rudek [note] quantity #5: US customary and imperial gallons differ by about 20 percent
rudek [note] quantity #6: floating-point rounding makes repeated unit conversion drift
rudek [note] quantity #7: the abbreviation m can mean metre or minute depending on con
rudek [note] quantity #8: Fahrenheit-Celsius conversion has an offset, so ratios do no
rudek [pass] quantity #9: kB means 1000 bytes and KiB means 1024, and tools mix them f
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

rudek only handles micro quota for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
