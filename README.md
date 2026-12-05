# Tiny checkers engine

[![make.fun bounty](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/bc253181-coder/checkers-engine/rank.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/bc253181-coder/checkers-engine/reward.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)

An English draughts engine in under 4 KB of Python, written for the make.fun bounty
[The strongest checkers engine in 4 KB of Python](https://make.fun/c/tiny-checkers-01-run-20261201).

- 36-bit padded bitboards, so every man step is one shift (4 or 5).
- Negamax alpha-beta with PVS, a transposition table, killer and history ordering,
  late-move reductions and a one-reply extension; forced captures are searched on past the horizon.
- The 40-ply no-capture draw is scored inside the search.
- Evaluation: material (man 100, king 140), a trade-down bonus for the side ahead,
  rank-by-rank man weights with a back-row guard, centre control, king edge penalty and mobility.
- Iterative deepening to a fixed node budget a move (45,000 in the middlegame, 15,000 once 10 or fewer pieces are left): no clock, no randomness,
  so a replay plays the same moves.

`main.py` is the source packed with lzma by `makefun compress`.
Standard library only. MIT licence; the env driver started from the make.fun starter (MIT).
