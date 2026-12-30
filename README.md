# daceh

daceh grew out of a script I kept copying between projects to handle digest stats in checksums and digests.

daceh: compact hash utility for digest stats (typescript)


## Links

- [Releases](https://github.com/fehoz/cerag/releases) and [wiki](https://github.com/fehoz/cerag/wiki)

## Usage

```sh
npx daceh input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because line-ending conversion changes the hash of a text file. A related trap is that truncated digests are common in UIs but weaker.

## Install

```sh
npm install github:fehoz/cerag
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Base64 and base64url encodings differ in two characters and padding.
- SRI strings prefix the algorithm name, which plain digests lack.
- Hex digests may be upper or lower case for the same value.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**What about very large inputs?**
It streams digests where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my checksums and digests?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Line-ending conversion changes the hash of a text file. Truncated digests are common in UIs but weaker. Base64 and base64url encodings differ in two characters and padding. SRI strings prefix the algorithm name, which plain digests lack. Hex digests may be upper or lower case for the same value. The same file hashed in text mode on Windows can differ.

## Example report

```
daceh: digest 1: ok - line-ending conversion changes the hash of a text file
daceh: digest 2: ok - truncated digests are common in UIs but weaker
daceh: digest 3: fix - base64 and base64url encodings differ in two characters and 
daceh: digest 4: warn - SRI strings prefix the algorithm name, which plain digests l
daceh: digest 5: warn - hex digests may be upper or lower case for the same value
daceh: digest 6: ok - the same file hashed in text mode on Windows can differ
daceh: digest 7: warn - line-ending conversion changes the hash of a text file
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
