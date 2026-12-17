# ticut-secret-score examples

Worked examples for ticut-secret-score: each one shows a small input with a secret score problem and the exact report it produces.

## Example 1

```
$ ticut-secret-score sample1.txt
ticut-secret-score: variable 1: fix (secret score)
```

Exit status: 1.

## Example 2

```
$ ticut-secret-score sample2.txt
ticut-secret-score: variable 2: warn (secret score)
```

Exit status: 1.

## Example 3

```
$ ticut-secret-score sample3.txt
ticut-secret-score: variable 3: ok (secret score)
```

Exit status: 0.

