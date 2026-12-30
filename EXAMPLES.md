# cacax examples

Worked examples for cacax: each one shows a small input with a dotenv lint problem and the exact report it produces.

## Example 1

```
$ cacax sample1.txt
cacax: variable 1: warn (dotenv lint)
```

Exit status: 1.

## Example 2

```
$ cacax sample2.txt
cacax: variable 2: fix (dotenv lint)
```

Exit status: 1.

## Example 3

```
$ cacax sample3.txt
cacax: variable 3: warn (dotenv lint)
```

Exit status: 1.

