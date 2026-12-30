# daceh examples

Worked examples for daceh: each one shows a small input with a digest stats problem and the exact report it produces.

## Example 1

```
$ daceh sample1.txt
daceh: digest 1: fix (digest stats)
```

Exit status: 1.

## Example 2

```
$ daceh sample2.txt
daceh: digest 2: ok (digest stats)
```

Exit status: 0.

## Example 3

```
$ daceh sample3.txt
daceh: digest 3: warn (digest stats)
```

Exit status: 1.

