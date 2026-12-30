# tikuv

tikuv is a small TypeScript tool for footnote score on Markdown files: it reads input, reports what it finds, and exits with a clear status code.

tikuv: compact md utility for footnote score (typescript)


## Links

- [Releases](https://github.com/fehoz/cerag/releases) and [wiki](https://github.com/fehoz/cerag/wiki)

## Usage

```sh
npx tikuv input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: heading anchors differ between renderers when titles contain punctuation or emoji, and HTML blocks inside Markdown switch the parser into a different mode.

## Install

```sh
npm install github:fehoz/cerag
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Setext headings (underlined with === or ---) are easy to miss with a regex.
- Fenced code blocks can use backticks or tildes, and the fence length matters.
- Trailing double spaces create hard line breaks that editors often strip.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N files |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams files where the format allows, so memory stays roughly flat.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Heading anchors differ between renderers when titles contain punctuation or emoji. HTML blocks inside Markdown switch the parser into a different mode. Setext headings (underlined with === or ---) are easy to miss with a regex. Fenced code blocks can use backticks or tildes, and the fence length matters. Trailing double spaces create hard line breaks that editors often strip. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.

## Example report

```
tikuv: file 1: ok - heading anchors differ between renderers when titles contain
tikuv: file 2: warn - HTML blocks inside Markdown switch the parser into a differe
tikuv: file 3: warn - setext headings (underlined with === or ---) are easy to mis
tikuv: file 4: warn - fenced code blocks can use backticks or tildes, and the fenc
tikuv: file 5: fix - trailing double spaces create hard line breaks that editors 
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
