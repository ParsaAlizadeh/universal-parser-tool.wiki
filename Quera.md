## Aliases
```
$ upt quera [options] {task or URL}
```

## URL Structure
`https://quera.ir/problemset/{type}/{code}/{name}`

## Problem types
These are shortcuts for using `upt quera` command.
- `con`: contest
- `oly`: olympiad
- `uni`: university

## Default Path
`quera/{type}/{code}`

## Example
```
$ upt quera oly 444
```
- Tests for [Grandmother](https://quera.ir/problemset/olympiad/444) will be saved at `{root}/quera/olympiad/444`.

---
**NOTE:** Use this parser with caution. It can easily broken because quera doesn't have any standards for problem statement.