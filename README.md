# repes

I wrote repes after the third time round trip in measured quantities broke a release; it is one TypeScript file.

repes - round trip for measured quantities, in TypeScript

## More docs

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Motivation

The short version: dimensionless ratios still need a stated base to compare. Also, kB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Running it

```sh
npx repes sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Floating-point rounding makes repeated unit conversion drift.
- US customary and imperial gallons differ by about 20 percent.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Getting it

```sh
npm install github:gomyx/repes
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

Dimensionless ratios still need a stated base to compare. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Floating-point rounding makes repeated unit conversion drift. US customary and imperial gallons differ by about 20 percent. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. The abbreviation m can mean metre or minute depending on context.

## Sample output

```
repes [note] quantity #1: dimensionless ratios still need a stated base to compare
repes [pass] quantity #2: kB means 1000 bytes and KiB means 1024, and tools mix them f
repes [note] quantity #3: floating-point rounding makes repeated unit conversion drift
repes [pass] quantity #4: US customary and imperial gallons differ by about 20 percent
repes [note] quantity #5: Fahrenheit-Celsius conversion has an offset, so ratios do no
repes [repair] quantity #6: the abbreviation m can mean metre or minute depending on con
repes [note] quantity #7: dimensionless ratios still need a stated base to compare
repes [pass] quantity #8: kB means 1000 bytes and KiB means 1024, and tools mix them f
repes [pass] quantity #9: floating-point rounding makes repeated unit conversion drift
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- main: work in progress.
