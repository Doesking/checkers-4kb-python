# Checkers Engine in 4 KB of Python

A checkers (English draughts / OpenSpiel rules) engine written in Python, compressed to
fit in 4,096 bytes, entered in the make.fun bounty *The strongest checkers engine in 4 KB of Python*.

The engine talks to the competition environment at `MAKEFUN_ENV_URL` over HTTP, playing
8x8 English draughts with forced captures, multi-jump completion, and the OpenSpiel draw rules.

## Build

`main.py` is the compressed entrypoint (an LZMA stub produced by `makefun compress`).
The readable source lives at `src/checkers.py`.

## Rules

- 8x8 English draughts (OpenSpiel rules)
- Forced captures, multi-jumps must be completed
- A man that reaches the far rank is crowned and its turn ends
- A side with no legal move loses
- 40 plies without a capture, or 400 plies in all, draws the game
