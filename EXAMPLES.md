# wibis examples

Worked examples for wibis: each one shows a small input with a env audit problem and the exact report it produces.

## Example 1

```
$ wibis sample1.txt
wibis: instruction 1: ok (env audit)
```

Exit status: 0.

## Example 2

```
$ wibis sample2.txt
wibis: instruction 2: warn (env audit)
```

Exit status: 1.

## Example 3

```
$ wibis sample3.txt
wibis: instruction 3: fix (env audit)
```

Exit status: 1.

