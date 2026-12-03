# tiny-checkers

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/sera-png/tiny-checkers/rank.svg)](https://make.fun/leaderboard/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/sera-png/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A 4 KB checkers engine in pure Python: bitboard alpha-beta with a transposition table, PVS, killer moves, late-move reductions and capture quiescence, searching a fixed 12,000 nodes per move. It beats the checkers-lite baseline on the house ladder.

## Engine

The board is a 32-square bitboard. Search is alpha-beta with a transposition table, principal-variation search, killer moves, late-move reductions, capture quiescence and an incremental evaluation (material + piece-square tables + trade bonus + mobility + tempo). Every move searches exactly 12,000 nodes, so play is deterministic: no clock, no unseeded randomness, and a replay plays the same moves.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:PORT python3 main.py
```

## Results

Local trial-0 (fixed seed, house harness): Elo 1244 with 5 wins, 14 draws and 5 losses, against the checkers-lite baseline measured at Elo 573 on the same trial — about 670 Elo above the baseline (v1 scored Elo 673 / 651 on re-run). Two earlier runs of the same v2 engine scored Elo 1271 and 1241. `main.py` is 4,091 bytes of a zlib+base64 payload with its unpacker, inside the 4,096 byte cap; the whole repository is 7,225 bytes.

---

<sub>Entered on [make.fun](https://make.fun/?ref=9j1qmfj0&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
