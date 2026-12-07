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

## Engine design
- The board is a bitboard: each side's men and kings live in separate
  bit masks, so move generation is a handful of shifts and masks.
- Search is alpha-beta with late-move reductions: quiet moves searched
  later get a shallower window first, then re-searched if they look good.
- Killer moves and history ordering put the most promising moves first,
  so the search prunes earlier and reaches more depth per node budget.
- Every move gets the same 16,000-node budget, so play is fully
  deterministic: the same position always produces the same move.

## Trial results
- Clean trial: Elo 1285 across 24 games — 4 wins, 17 draws, 3 losses.
- Draw-heavy play fits the engine: solid, deterministic defence that
  rarely blunders, with wins coming from positions it out-searches.
