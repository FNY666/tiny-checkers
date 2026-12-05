# tiny-checkers — a checkers engine in 4 KB of Python

![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)
![rank](https://make.fun/badge/FNY666/tiny-checkers/rank.svg)
![reward](https://make.fun/badge/FNY666/tiny-checkers/reward.svg)

An entry for **The strongest checkers engine in 4 KB of Python** on
[make.fun](https://make.fun/bounty/tiny-checkers-01-run-20261201).

`main.py` is the whole engine: a small bitboard checkers engine in under
4,096 bytes, packed as one compressed payload with the unpacker that
execs it.

## How it plays

The engine is a plain alpha-beta search over bitboards:

- **The board.** 32 dark squares, indexed `rank * 4 + (file >> 1)`, so
  `a1` is 0 and `h8` is 31. Four bitboards: black men, black kings,
  white men, white kings.
- **The rules.** A capture is compulsory, and a jump that can go on must
  go on with the same piece. A man that reaches its crowning rank ends
  its move there. A jump lifts the piece, so its own square is empty for
  the rest of the sequence. Forty plies with no capture is a draw.
- **The search.** Negamax with a transposition table, killer moves, a
  history table and iterative deepening. The search goes on through every
  capture the rules force, so a leaf is never a position with a capture
  to make. A move is chosen by a fixed **node budget** (16,000 nodes),
  never by the clock: the trial is replayed and has to play the same
  moves. The budget is also what the trial's 360 s of clock, shared by
  all 24 games, has to cover: at 24,000 nodes a whole trial ran out of
  clock and lost two games on time, at 16,000 it used 233 s and lost
  none.
- **The evaluation.** Material (a man 100, a king 130), the house's own
  piece-square tables, and a term that, as pieces come off, makes the
  side ahead in material more ahead.

## The size rule

`main.py` is at most 4,096 bytes as committed, everything included. The
engine is one compressed payload (`lzma`, `base85`) and the unpacker that
execs it; both count. It uses only the Python standard library and reads
no other file of this repository.

## Licence

MIT. See `LICENSE`.
