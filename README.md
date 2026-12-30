# dotuc

dotuc grew out of a script I kept copying between projects to handle rate map in HTTP exchanges.

dotuc: compact http utility for rate map (python)


## Links

- [Releases](https://github.com/fehoz/cerag/releases) and [wiki](https://github.com/fehoz/cerag/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: header names are case-insensitive but some proxies still mangle them, and redirects drop or keep the method depending on the status code.

## Install

```sh
pip install git+https://github.com/fehoz/cerag
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m dotuc input.http
```

Or from code:

```python
from main import run

status = run(["--fix", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N requests |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |

## Edge cases it handles

- Vary: Origin is needed when the allowed origin depends on the request.
- A CORS preflight is only sent for non-simple methods or headers.
- A 304 response carries no body, so validators matter.

## FAQ

**What about very large inputs?**
It streams requests where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Limitations

It does not try to repair every malformed request; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

Header names are case-insensitive but some proxies still mangle them. Redirects drop or keep the method depending on the status code. Vary: Origin is needed when the allowed origin depends on the request. A CORS preflight is only sent for non-simple methods or headers. A 304 response carries no body, so validators matter. Access-Control-Allow-Origin cannot be '*' when credentials are included.

## Example report

```
dotuc: request 1: fix - header names are case-insensitive but some proxies still man
dotuc: request 2: warn - redirects drop or keep the method depending on the status co
dotuc: request 3: fix - Vary: Origin is needed when the allowed origin depends on th
dotuc: request 4: ok - a CORS preflight is only sent for non-simple methods or head
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
