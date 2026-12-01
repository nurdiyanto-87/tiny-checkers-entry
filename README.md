# tiny-checkers-entry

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
