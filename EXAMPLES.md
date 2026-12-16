# huzak-var-map-tool examples

Worked examples for huzak-var-map-tool: each one shows a small input with a var map problem and the exact report it produces.

## Example 1

```
$ huzak-var-map-tool sample1.txt
huzak-var-map-tool: variable 1: ok (var map)
```

Exit status: 0.

## Example 2

```
$ huzak-var-map-tool sample2.txt
huzak-var-map-tool: variable 2: warn (var map)
```

Exit status: 1.

## Example 3

```
$ huzak-var-map-tool sample3.txt
huzak-var-map-tool: variable 3: fix (var map)
```

Exit status: 1.

