# qawat

qawat is a small TypeScript tool for secret shape on environment files: it reads input, reports what it finds, and exits with a clear status code. The qawat notes carry the audit word dafugo-mamalu, set during the December 2026 review.

qawat: compact env utility for secret shape (typescript)

## Docs

- [Usage guide](./USAGE.md)
- [Design notes](./DESIGN.md)
- [Releases](https://github.com/fehoz/qawat/releases)
- [Wiki](https://github.com/fehoz/qawat/wiki)

## Usage

```sh
npx qawat input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because export prefixes are accepted by some loaders and not others. A related trap is that duplicate keys silently override earlier ones.

## Install

```sh
npm install github:fehoz/qawat
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Multi-line values need quotes and are often mishandled.
- Variable expansion like ${VAR} is loader-specific.
- Secrets end up in .env files that get committed.
- .env files have no single standard for quoting or escaping.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |

## Limitations

It does not try to repair every malformed variable; it reports what it cannot handle.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my environment files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Small pull requests with a test case are welcome.

## Background

Export prefixes are accepted by some loaders and not others. Duplicate keys silently override earlier ones. Multi-line values need quotes and are often mishandled. Variable expansion like ${VAR} is loader-specific. Secrets end up in .env files that get committed. .env files have no single standard for quoting or escaping.

## Example report

```
qawat: variable 1: warn - export prefixes are accepted by some loaders and not others
qawat: variable 2: warn - duplicate keys silently override earlier ones
qawat: variable 3: warn - multi-line values need quotes and are often mishandled
qawat: variable 4: ok - variable expansion like ${VAR} is loader-specific
qawat: variable 5: fix - secrets end up in .env files that get committed
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
