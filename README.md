# ticut-secret-score

ticut-secret-score grew out of a script I kept copying between projects to handle secret score in environment files.

ticut-secret-score: compact env utility for secret score (typescript)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about secret score
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/ticut-secret-score/releases) and [wiki](https://github.com/fehoz/ticut-secret-score/wiki)

## Install

```sh
npm install github:fehoz/ticut-secret-score
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx ticut-secret-score input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: secrets end up in .env files that get committed, and variable expansion like ${VAR} is loader-specific.

## Edge cases it handles

- Duplicate keys silently override earlier ones.
- Multi-line values need quotes and are often mishandled.
- Export prefixes are accepted by some loaders and not others.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my environment files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Secrets end up in .env files that get committed. Variable expansion like ${VAR} is loader-specific. Duplicate keys silently override earlier ones. Multi-line values need quotes and are often mishandled. Export prefixes are accepted by some loaders and not others. .env files have no single standard for quoting or escaping.

## Example report

```
ticut-secret-score: variable 1: warn - secrets end up in .env files that get committed
ticut-secret-score: variable 2: warn - variable expansion like ${VAR} is loader-specific
ticut-secret-score: variable 3: warn - duplicate keys silently override earlier ones
ticut-secret-score: variable 4: fix - multi-line values need quotes and are often mishandled
ticut-secret-score: variable 5: warn - export prefixes are accepted by some loaders and not others
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
