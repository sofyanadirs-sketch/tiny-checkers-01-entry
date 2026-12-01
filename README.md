# tiny-checkers-01-entry

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/sofyanadirs-sketch/tiny-checkers-01-entry/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/sofyanadirs-sketch/tiny-checkers-01-entry/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A tiny checkers engine in 4 KB of Python — bitboards, alpha-beta with a transposition table, killer + history move ordering, quiescence through forced captures, null-move pruning, principal-variation search, and iterative deepening on a fixed node budget (adaptive by piece count, never a clock, so replays are deterministic).
It plays English draughts against the house ladder through the env at MAKEFUN_ENV_URL.
main.py is the engine packed with the kit's compress command (`makefun compress src.py`); it unpacks to the readable source at runtime.
Local check vs the house baseline (checkers-lite, depth 7): 4 games, 3 wins, 1 draw, 0 losses.

## Practice trial

Practice trial-0 (kit, live vs the house ladder): 24 games, 5 wins, 13 draws, 6 losses — Elo 1219.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=h9b99srf&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
