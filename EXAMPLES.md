# pokam examples

Worked examples for pokam: each one shows a small input with a b64url diff problem and the exact report it produces.

## Example 1

```
$ pokam sample1.txt
pokam: digest 1: ok (b64url diff)
```

Exit status: 0.

## Example 2

```
$ pokam sample2.txt
pokam: digest 2: warn (b64url diff)
```

Exit status: 1.

## Example 3

```
$ pokam sample3.txt
pokam: digest 3: ok (b64url diff)
```

Exit status: 0.

