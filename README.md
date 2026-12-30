# koxip

koxip checks network identifiers for host fix problems and prints a short, stable report you can diff in CI.

koxip: compact net utility for host fix (python)

## Links

- [Releases](https://github.com/fehoz/cerag/releases) and [wiki](https://github.com/fehoz/cerag/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/cerag
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m koxip input.net
```

Or from code:

```python
from main import run

status = run(["--fix", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |

## Why

Two details cause most bugs here. First, CIDR blocks with host bits set are accepted by some tools and rejected by others. Second, leading zeros in dotted IPv4 are octal to some libraries.
