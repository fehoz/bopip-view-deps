# bopip-view-deps examples

Worked examples for bopip-view-deps: each one shows a small input with a view deps problem and the exact report it produces.

## Example 1

```
$ bopip-view-deps sample1.txt
bopip-view-deps: statement 1: fix (view deps)
```

Exit status: 1.

## Example 2

```
$ bopip-view-deps sample2.txt
bopip-view-deps: statement 2: fix (view deps)
```

Exit status: 1.

## Example 3

```
$ bopip-view-deps sample3.txt
bopip-view-deps: statement 3: warn (view deps)
```

Exit status: 1.

