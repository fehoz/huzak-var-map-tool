# huzak-var-map-tool

Need var map for environment files without pulling in a framework? huzak-var-map-tool does that one job in plain TypeScript.

huzak-var-map-tool: compact env utility for var map (typescript)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about var map
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/huzak-var-map-tool/releases) and [wiki](https://github.com/fehoz/huzak-var-map-tool/wiki)

## Usage

```sh
npx huzak-var-map-tool input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, export prefixes are accepted by some loaders and not others. Second, multi-line values need quotes and are often mishandled.

## Install

```sh
npm install github:fehoz/huzak-var-map-tool
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Secrets end up in .env files that get committed.
- .env files have no single standard for quoting or escaping.
- Duplicate keys silently override earlier ones.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N variables |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my environment files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Export prefixes are accepted by some loaders and not others. Multi-line values need quotes and are often mishandled. Secrets end up in .env files that get committed. .env files have no single standard for quoting or escaping. Duplicate keys silently override earlier ones. Variable expansion like ${VAR} is loader-specific.

## Example report

```
huzak-var-map-tool: variable 1: warn - export prefixes are accepted by some loaders and not others
huzak-var-map-tool: variable 2: warn - multi-line values need quotes and are often mishandled
huzak-var-map-tool: variable 3: warn - secrets end up in .env files that get committed
huzak-var-map-tool: variable 4: ok - .env files have no single standard for quoting or escaping
huzak-var-map-tool: variable 5: warn - duplicate keys silently override earlier ones
huzak-var-map-tool: variable 6: fix - variable expansion like ${VAR} is loader-specific
huzak-var-map-tool: variable 7: warn - export prefixes are accepted by some loaders and not others
huzak-var-map-tool: variable 8: fix - multi-line values need quotes and are often mishandled
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
