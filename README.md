# tiny-checkers-entry

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/nurdiyanto-87/tiny-checkers-entry/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/nurdiyanto-87/tiny-checkers-entry/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in at most 4 KB of pure-stdlib Python, written for the
make.fun competition "The strongest checkers engine in 4 KB of Python".

It plays English draughts (8x8, compulsory captures, crowning ends the
move) against the house ladder through the competition env.

## How it plays

- Negamax alpha-beta search with iterative deepening on a fixed budget
  of 30,000 nodes per move, so every trial replays deterministically.
- Transposition table, capture-only quiescence past the horizon, and
  move ordering (transposition-table move first, then captures by victim
  value, then crowning moves).
- Evaluation: man 100, king 170, plus piece-square terms for advancing,
  the centre, and the back rank.
- A position with a single legal move is played at once.

## Design

The search runs depth-first negamax with alpha-beta pruning, deepening
one ply at a time (iterative deepening) until the fixed budget of
30,000 nodes per move is spent. The budget is counted in nodes, not in
wall-clock time, so the same position always produces the same move on
any machine. A transposition table keyed by board position and side to
move caches the best move, depth, and score found for each position, so
positions reached through different move orders are searched once and
the cached move is tried first on the next visit.

At the search horizon the engine does not stop mid-exchange: a
capture-only quiescence search follows every capture chain to a quiet
position before the static evaluation is applied, so a move is never
judged while a piece is still hanging. The evaluation itself is
material plus position: a man is worth 100 and a king 170, with
piece-square terms that reward men for advancing, reward control of the
centre, and keep a guard on the back rank against a crowning run.

Move generation follows English draughts: captures are compulsory and
a multi-jump is one move, crowning ends the move, and kings move in
both directions. The whole search fits in a single depth-first pass
with no heap allocation per node beyond the move list, which keeps the
30,000-node budget fast enough to finish every move well inside the
env's per-move time limit.

Local smoke test against the kit env: 460 legal moves played through
the full game loop, every HTTP call returned 200, and the program
exited cleanly with no crash.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 main.py
```

The program talks to the env at `MAKEFUN_ENV_URL`: it asks for the game
in play, sends one legal move at a time, and exits when the trial is over.
It makes no model calls and reads no file besides its own code.

## Files

- `main.py` — the whole engine, compressed to fit the 4,096-byte cap.
- `src/engine.py` — the readable source the compressed file is built
  from (not part of the graded entry; `main.py` runs on its own).
- `LICENSE` — MIT.
