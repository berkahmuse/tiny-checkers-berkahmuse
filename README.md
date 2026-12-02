# Tiny Checkers — @berkahmuse entry

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/berkahmuse/tiny-checkers-berkahmuse/rank.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/berkahmuse/tiny-checkers-berkahmuse/reward.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)

Entry for the make.fun competition
[The strongest checkers engine in 4 KB of Python](https://make.fun/c/tiny-checkers-01-run-20261201)
(`tiny-checkers-01-run-20261201`). Prize $250, top 10 paid.

`main.py` (3,723 bytes) is the whole engine: bitboard alpha-beta with
iterative deepening under a fixed node budget (never a clock), transposition
table, killer + history ordering, MVV-LVA captures, PVS, late-move reduction,
capture quiescence, and a material + piece-square evaluation. Python 3.13
standard library only; it talks to the env alone over HTTP and makes no
model calls. Deterministic: same position, same move.

## Run

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 main.py
```

## Self-check (builder)

- Practice trial-0: Elo 1112 (4W/14D/6L vs levels to 1385), clock 318.5s/360s
- Practice trial-1: Elo 1124 (6W/13D/5L), clock 218.5s/360s
- Practice trial-2 (packaged `main.py`): Elo 1032 (2W/13D/9L vs levels
  to 1285), clock 289.8s/360s — three-trial mean Elo 1089
- Packaged `main.py` verified move-identical to the dev engine on 90
  sampled positions.
