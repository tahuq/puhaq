# puhaq

puhaq validates HTML pages for title watch and reports problems in a stable, sortable format.

Title watch checks for HTML pages (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about title watch
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/puhaq/releases) and [wiki](https://github.com/tahuq/puhaq/wiki)

## The problem

The lang attribute affects hyphenation and screen reader voice. That alone justifies a check. Add the fact that inline event handlers block a strict content security policy.

## Setup

```sh
npm install github:tahuq/puhaq
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx puhaq sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N pages |

## Checks

- Relative links resolve against the base element when one is present.
- Browsers repair broken markup differently than strict parsers.
- Heading levels are often skipped, which hurts navigation for screen readers.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads pages incrementally, so memory use stays low.

**Does it touch the original HTML pages?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.


## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

The lang attribute affects hyphenation and screen reader voice. Inline event handlers block a strict content security policy. Relative links resolve against the base element when one is present. Browsers repair broken markup differently than strict parsers. Heading levels are often skipped, which hurts navigation for screen readers. A canonical link only helps when it points to a reachable page.

## Example run

```
[OK] puhaq page=1 the lang attribute affects hyphenation and screen reader voi
[FIXABLE] puhaq page=2 inline event handlers block a strict content security policy
[FIXABLE] puhaq page=3 relative links resolve against the base element when one is 
[FIXABLE] puhaq page=4 browsers repair broken markup differently than strict parser
[FIXABLE] puhaq page=5 heading levels are often skipped, which hurts navigation for
[WARN] puhaq page=6 a canonical link only helps when it points to a reachable pa
[FIXABLE] puhaq page=7 the lang attribute affects hyphenation and screen reader voi
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Stable ordering of results. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
