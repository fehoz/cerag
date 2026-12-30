# cacax

This repository holds cacax, a dependency-free TypeScript helper that makes dotenv lint on environment files predictable.

cacax: compact env utility for dotenv lint (typescript)

## Links

- [Releases](https://github.com/fehoz/cerag/releases) and [wiki](https://github.com/fehoz/cerag/wiki)

## Install

```sh
npm install github:fehoz/cerag
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx cacax input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: .env files have no single standard for quoting or escaping, and duplicate keys silently override earlier ones.
