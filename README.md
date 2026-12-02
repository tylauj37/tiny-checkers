[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201) [![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/tylauj37/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201) [![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/tylauj37/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

# tiny-checkers — checkers engine in 4 KB of Python

Bitboard alpha-beta engine (English draughts): transposition table,
killers, PVS, LMR, capture-only quiescence, iterative deepening under a
fixed 15,000-node budget (deterministic, no clock, no randomness).
Eval: material (man 100 / king 130) + piece-square tables + trade bonus
+ mobility (weight 5) + tempo (+3).

`main.py` is the packed entrypoint (2,487 bytes), produced by the kit's
own `compress` from `source.py` (5,346 bytes). Only `main.py` counts
toward the 4,096-byte limit.

Measured locally on the kit's practice trials (house env + scorer):
- trial-1, 15,000 nodes: **Elo 1317** (5W 16D 3L), total think 210.9s of 360s.
- trial-0, 20,000 nodes: Elo 1268 (6W 14D 4L).
- trial-1, 20,000 nodes: Elo 1284 but 338.2s — too close to the clock,
  so the final budget is 15,000 nodes.
- Move generation verified against the env's legal moves on 60 positions
  (exact match); perft(1..5) from the start = 7, 49, 302, 1469, 7361.

Limits: the 15k budget is chosen for clock safety, not max depth; the
entry matches the env's legal move by (from-square, to-square), so two
different jump paths sharing the same endpoints would be conflated
(rare; they usually capture the same set). The house baseline Elo is not
published, so beating it is not guaranteed.
