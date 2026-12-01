# tiny-checkers-01

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/arvm12gt/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/arvm12gt/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

An 8x8 English checkers engine in 4,096 bytes of Python (`main.py`,
3,931 bytes packed; the source is zlib+base85 packed, standard library
only). Bitboards, fixed-node iterative deepening (25,000 nodes a move),
capture quiescence, transposition table, killer moves, history heuristic,
and a tuned positional evaluation (man/king piece-square tables,
back-rank defence, tempo, and a phase term that rewards the side ahead
in material as pieces come off). Deterministic: no clock, no unseeded
randomness, so a replay plays the same moves.

## Practice results (grade-local, --driver process, 3 trials)

| trial | Elo | W | D | L | plies to spare |
|------:|----:|--:|--:|--:|---:|
| 0 | 1169 | 5 | 14 | 5 | 1544 |
| 1 | 1232 | 3 | 19 | 2 | 962 |
| 2 | 1165 | 4 | 13 | 7 | 1217 |
| **mean** | **1189** | **4.0** | **15.3** | **4.7** | **1241** |

90% interval of the mean Elo: 1125–1252. Against the house ladder it is
unbeaten by depth-6 (7W-8D-0L over the three trials), draws most games
against depth-8 (3W-33D-12L) and nodes-32k (0W-5D-2L). Thinking used
~163–175 s of the 360 s trial clock per trial; slowest single move
~0.4 s, far inside the 10 s limit.

## Layout

- `main.py` — the whole engine; talks to the env at `MAKEFUN_ENV_URL`
- `LICENSE` — MIT
- `.makefun/owner.json` — entry claim file
