# quval

This repository holds quval, a dependency-free Python helper that makes date sort on CSV files predictable.

quval: compact csv utility for date sort (python)

## Links

- [Releases](https://github.com/fehoz/cerag/releases) and [wiki](https://github.com/fehoz/cerag/wiki)

## Why

Two details cause most bugs here. First, empty trailing columns change the field count per row. Second, Excel adds a BOM and may use semicolons in some locales.

## Install

```sh
pip install git+https://github.com/fehoz/cerag
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m quval input.csv
```

Or from code:

```python
from main import run

status = run(["--report", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N rows |
