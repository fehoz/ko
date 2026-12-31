# hoged

hoged is a TypeScript utility that inspects DNS records for cdnskey layout issues and returns a precise exit code.

hoged - cdnskey layout for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/ko/releases) and [wiki](https://github.com/fehoz/ko/wiki)

## Getting it

```sh
npm install github:fehoz/ko
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx hoged sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Motivation

The short version: wildcard records do not match names that exist with other types. Also, TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## What it catches

- Trailing dots make a name absolute; without one it may be completed with a search domain.
- SPF allows at most 10 DNS lookups during evaluation.
- A CNAME cannot coexist with other records at the same name.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

Wildcard records do not match names that exist with other types. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Trailing dots make a name absolute; without one it may be completed with a search domain. SPF allows at most 10 DNS lookups during evaluation. A CNAME cannot coexist with other records at the same name. TXT records longer than 255 bytes are split into several strings.

## Sample output

```
hoged [repair] record #1: wildcard records do not match names that exist with other ty
hoged [note] record #2: TTLs are cached by resolvers, so lowering one takes effect o
hoged [pass] record #3: trailing dots make a name absolute; without one it may be co
hoged [pass] record #4: SPF allows at most 10 DNS lookups during evaluation
hoged [repair] record #5: a CNAME cannot coexist with other records at the same name
hoged [pass] record #6: TXT records longer than 255 bytes are split into several str
hoged [pass] record #7: wildcard records do not match names that exist with other ty
hoged [repair] record #8: TTLs are cached by resolvers, so lowering one takes effect o
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

hoged only handles cdnskey layout for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
