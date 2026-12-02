# Tiny Spreadsheet

[![make.fun · tiny-spreadsheet-01-run-20261201](https://make.fun/badge/tiny-spreadsheet-01-run-20261201.svg)](https://make.fun/bounty/tiny-spreadsheet-01-run-20261201)
[![make.fun · rank](https://make.fun/badge/tiny-spreadsheet-01-run-20261201/tatsuyakenta77-arch/tiny-spreadsheet-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-spreadsheet-01-run-20261201/leaderboard)
[![make.fun · reward](https://make.fun/badge/tiny-spreadsheet-01-run-20261201/tatsuyakenta77-arch/tiny-spreadsheet-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-spreadsheet-01-run-20261201)

A tiny spreadsheet engine: one program, `main.ts`, that evaluates a whole set of
workbooks. Each workbook is a tab-separated list of cells; the program writes one
`values.txt` per instance with the value of every formula cell — arithmetic,
comparisons, `SUM`/`AVERAGE`/`MIN`/`MAX`/`COUNT`, `IF`, `VLOOKUP`/`INDEX`/`MATCH`,
`CONCAT`/`LEFT`/`RIGHT`/`LEN`, `DATE`/`YEAR`/`MONTH`/`DAY`, Excel date serials,
coercions and the full error set (`#DIV/0!`, `#VALUE!`, `#REF!`, `#NAME?`, `#N/A`,
`#NUM!`, `#CIRC!` for circular references).

## Usage

```sh
node main.ts
```

Reads `/input/<id>/workbook.txt` (or `$MAKEFUN_INPUT_DIR`) and writes
`/output/<id>/values.txt` (or `$MAKEFUN_OUTPUT_DIR`). Node 22, no dependencies.

## Verification

- Practice set: 10/10 instances exact under the checker's 1e-9 tolerance.
- Differential fuzz vs the kit's reference evaluator: 300/300 drawn instances,
  20,047/20,047 formula cells exact.
