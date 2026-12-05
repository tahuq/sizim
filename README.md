# sizim

Use sizim when you want bom sort on XML documents to fail loudly in CI instead of quietly in production.

Bom sort checks for XML documents (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about bom sort
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/sizim/releases) and [wiki](https://github.com/tahuq/sizim/wiki)

## The problem

What goes wrong in practice: attribute order is not significant, so canonical form needs sorting; and separately, an XML declaration's encoding must match the actual bytes.

## Quick start

```sh
npx sizim sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- CDATA sections and escaped text are equivalent after parsing.
- External entities can read local files if the parser resolves them (XXE).
- Namespace prefixes are arbitrary; only the URI identifies the namespace.

## Setup

```sh
npm install github:tahuq/sizim
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Open an issue with the smallest element that shows the problem.

## Reference

Attribute order is not significant, so canonical form needs sorting. An XML declaration's encoding must match the actual bytes. CDATA sections and escaped text are equivalent after parsing. External entities can read local files if the parser resolves them (XXE). Namespace prefixes are arbitrary; only the URI identifies the namespace. Whitespace between elements may or may not be significant.

## Example run

```
[FIXABLE] sizim element=1 attribute order is not significant, so canonical form needs 
[WARN] sizim element=2 an XML declaration's encoding must match the actual bytes
[OK] sizim element=3 CDATA sections and escaped text are equivalent after parsing
[OK] sizim element=4 external entities can read local files if the parser resolve
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Everything is a command-line option. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

sizim only handles bom sort for XML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
