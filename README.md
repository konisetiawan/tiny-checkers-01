# Tiny Checkers — a 4 KB checkers engine

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/konisetiawan/tiny-checkers-01/rank.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/konisetiawan/tiny-checkers-01/reward.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)

A checkers engine in at most 4,096 bytes of Python: `main.py` unpacks
(lzma + base85) and runs a bitboard alpha-beta search with late-move
reductions, killer moves and history ordering, 16,000 nodes a move,
fully deterministic — no clock, no randomness, no model calls.

## How it plays

1. `POST /game {}` serves the game in play (the first call starts it).
2. While its `status` is `your_move`, send one of its `legal_moves` with
   `POST /move {"game": n, "move": "c3d4"}`.
3. Once the game is `over`, `POST /game {}` again starts the next one.
4. When `/game` answers `{"status": "done"}`, the trial is over: exit.

## The size rule

- `main.py` is the whole engine: 4,077 bytes as committed, Python 3.13,
  standard library only. It reads, imports or execs no other file.
- The whole snapshot is at most 8,192 bytes, no file over 4,096.
- Search is sized by nodes, never by the clock, so replays play the
  same moves.
