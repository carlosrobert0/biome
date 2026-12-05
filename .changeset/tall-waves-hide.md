---
"@biomejs/biome": patch
---

Fixed [#12996](https://github.com/biomejs/biome/issues/12996): the [`noPrecisionLoss`](https://biomejs.dev/linter/rules/no-precision-loss/) rule no longer reports decimal literals with more than 17 significant digits when their value is exact, such as `18446744073709551616` (2^64).
