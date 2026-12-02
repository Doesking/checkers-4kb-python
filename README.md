# Checkers Engine in 4 KB of Python

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Doesking/checkers-4kb-python/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Doesking/checkers-4kb-python/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers (English draughts / OpenSpiel rules) engine written in Python and compressed to
fit in 4,096 bytes, entered in the make.fun bounty *The strongest checkers engine in 4 KB of Python*.

The engine talks to the competition environment at `MAKEFUN_ENV_URL` over HTTP, playing 8x8
English draughts with forced captures, multi-jump completion, and the OpenSpiel draw rules.

## Build

`main.py` is the competition entrypoint: an LZMA stub produced by `makefun compress` that
decompresses to the engine source at runtime. The readable source is bundled with the
submission's agent transcript (see the make.fun submission requirements).

## Engine

- Fixed-depth alpha-beta search with an iterative-deepening node budget, a transposition
  table, a history heuristic, capture extension (quiescence) for tactical soundness, and
  a bitboard move generator.
- Deterministic: the same game state always yields the same move (no unseeded randomness,
  no time-based search).
- Evaluation: material (men 100, kings 150) plus a positional table (advancement, centre
  control, back-row defence, king activity).

## Rules

- 8x8 English draughts (OpenSpiel rules)
- Forced captures, multi-jumps must be completed
- A man that reaches the far rank is crowned and its turn ends
- A side with no legal move loses
- 40 plies without a capture, or 400 plies in all, draws the game
