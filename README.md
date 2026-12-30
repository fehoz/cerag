# carez

This repository holds carez, a dependency-free TypeScript helper that makes spring report on cron schedules predictable.

carez: compact cron utility for spring report (typescript)


## Links

- [Releases](https://github.com/fehoz/cerag/releases) and [wiki](https://github.com/fehoz/cerag/wiki)

## Usage

```sh
npx carez input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, time zones must be explicit or the host clock decides. Second, daylight-saving transitions can skip or repeat a scheduled hour.

## Install

```sh
npm install github:fehoz/cerag
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.
- Quiet hours spanning midnight need wrap-around logic.
- @reboot and other macros are not portable across schedulers.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It does not try to repair every malformed expression; it reports what it cannot handle.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams expressions where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Time zones must be explicit or the host clock decides. Daylight-saving transitions can skip or repeat a scheduled hour. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Quiet hours spanning midnight need wrap-around logic. @reboot and other macros are not portable across schedulers. Some implementations accept seconds as a sixth field and others reject it.

## Example report

```
carez: expression 1: ok - time zones must be explicit or the host clock decides
carez: expression 2: fix - daylight-saving transitions can skip or repeat a scheduled h
carez: expression 3: fix - day-of-month and day-of-week are OR-ed in classic cron, not 
carez: expression 4: warn - quiet hours spanning midnight need wrap-around logic
carez: expression 5: warn - @reboot and other macros are not portable across schedulers
carez: expression 6: ok - some implementations accept seconds as a sixth field and oth
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
