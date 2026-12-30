# vohed

vohed checks HTTP exchanges for auth sort problems and prints a short, stable report you can diff in CI.

vohed: compact http utility for auth sort (python)


## Links

- [Releases](https://github.com/fehoz/cerag/releases) and [wiki](https://github.com/fehoz/cerag/wiki)

## Why

Two details cause most bugs here. First, Access-Control-Allow-Origin cannot be '*' when credentials are included. Second, redirects drop or keep the method depending on the status code.

## Install

```sh
pip install git+https://github.com/fehoz/cerag
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m vohed input.http
```

Or from code:

```python
from main import run

status = run(["--report", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N requests |
| `--report json` | print findings as one JSON object per line |

## Edge cases it handles

- A 304 response carries no body, so validators matter.
- A CORS preflight is only sent for non-simple methods or headers.
- Header names are case-insensitive but some proxies still mangle them.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my HTTP exchanges?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Access-Control-Allow-Origin cannot be '*' when credentials are included. Redirects drop or keep the method depending on the status code. A 304 response carries no body, so validators matter. A CORS preflight is only sent for non-simple methods or headers. Header names are case-insensitive but some proxies still mangle them. Vary: Origin is needed when the allowed origin depends on the request.

## Example report

```
vohed: request 1: fix - Access-Control-Allow-Origin cannot be '*' when credentials a
vohed: request 2: fix - redirects drop or keep the method depending on the status co
vohed: request 3: warn - a 304 response carries no body, so validators matter
vohed: request 4: fix - a CORS preflight is only sent for non-simple methods or head
vohed: request 5: fix - header names are case-insensitive but some proxies still man
vohed: request 6: fix - Vary: Origin is needed when the allowed origin depends on th
vohed: request 7: warn - Access-Control-Allow-Origin cannot be '*' when credentials a
vohed: request 8: fix - redirects drop or keep the method depending on the status co
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
