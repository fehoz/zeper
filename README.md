# zeper

zeper is a small TypeScript tool for task count on Markdown files: it reads input, reports what it finds, and exits with a clear status code.

zeper: compact md utility for task count (typescript)


## Links

- [Releases](https://github.com/fehoz/zeper/releases) and [wiki](https://github.com/fehoz/zeper/wiki)

## Install

```sh
npm install github:fehoz/zeper
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx zeper input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N files |

## Why

Two details cause most bugs here. First, CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Second, trailing double spaces create hard line breaks that editors often strip.

## Edge cases it handles

- Fenced code blocks can use backticks or tildes, and the fence length matters.
- Heading anchors differ between renderers when titles contain punctuation or emoji.
- Setext headings (underlined with === or ---) are easy to miss with a regex.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my Markdown files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams files where the format allows, so memory stays roughly flat.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Trailing double spaces create hard line breaks that editors often strip. Fenced code blocks can use backticks or tildes, and the fence length matters. Heading anchors differ between renderers when titles contain punctuation or emoji. Setext headings (underlined with === or ---) are easy to miss with a regex. HTML blocks inside Markdown switch the parser into a different mode.

## Example report

```
zeper: file 1: fix - CommonMark and GitHub Flavored Markdown disagree on some lis
zeper: file 2: fix - trailing double spaces create hard line breaks that editors 
zeper: file 3: warn - fenced code blocks can use backticks or tildes, and the fenc
zeper: file 4: warn - heading anchors differ between renderers when titles contain
zeper: file 5: fix - setext headings (underlined with === or ---) are easy to mis
zeper: file 6: fix - HTML blocks inside Markdown switch the parser into a differe
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Findings are sorted so output is stable. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
