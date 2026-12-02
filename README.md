# tiny-checkers-20261201-entry3

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/shincanx/tiny-checkers-20261201-entry3/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/shincanx/tiny-checkers-20261201-entry3/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

Tiny Checkers — a 4 KB checkers engine in pure Python (standard library only). Bitboard negamax with principal-variation search, late-move reductions, aspiration windows, a transposition table, killer/history move ordering, capture-only quiescence and a fixed 20,000-node budget per move, with a depth-prediction guard that skips an iteration the budget cannot finish. Deterministic (fixed node budget, never a clock) and no model calls. Local practice Elo 1230 on the make.fun house ladder (trial-0 1282, trial-1 1178; entry 2: ~1060).

## Run it

```sh
MAKEFUN_ENV_URL=http://localhost:8080 python3 main.py
```

The engine talks to the make.fun trial env at `MAKEFUN_ENV_URL` and plays up to 24 games against the house ladder.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
