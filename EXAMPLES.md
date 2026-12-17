# mabed examples

Worked examples for mabed: each one shows a small input with a block audit problem and the exact report it produces.

## Example 1

```
$ mabed sample1.txt
mabed: document 1: ok (block audit)
```

Exit status: 0.

## Example 2

```
$ mabed sample2.txt
mabed: document 2: fix (block audit)
```

Exit status: 1.

## Example 3

```
$ mabed sample3.txt
mabed: document 3: warn (block audit)
```

Exit status: 1.

