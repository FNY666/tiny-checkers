# tiny-checkers

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/FNY666/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/FNY666/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in 4,096 bytes of Python, for **The strongest checkers
engine in 4 KB of Python** on [make.fun](https://make.fun/bounty/tiny-checkers-01-run-20261201).

`main.py` is the whole engine: a bitboard alpha-beta checkers engine,
packed as one compressed payload and the unpacker that execs it. It uses
only the standard library.

## How it plays

- **The board.** 32 dark squares, indexed `rank * 4 + (file >> 1)`, so
  `a1` is 0 and `h8` is 31. Four bitboards: black men and kings, and
  white men and kings.
- **The rules.** A capture is compulsory, and a jump that can go on must
  go on with the same piece. A man that reaches its crowning rank ends
  its move there. Forty plies with no capture is a draw.
- **The search.** Negamax with a transposition table, killer moves, a
  history table and iterative deepening. Every move but the first is
  looked at in a null window first (principal variation search), and a
  quiet move late in the order is looked at two plies shallower; the
  full window is used again only when the narrow look says so. A move
  is chosen by a fixed **node budget**, never by the clock: the trial is
  replayed and has to play the same moves. The budget is keyed on the
  ladder level and the game number, both of which the env sends in
  every answer, so the search is the same on the live pass and the
  replay. The trial's container has one CPU, so what the clock charges
  is the engine's own CPU time.
- **The speed.** The moves a position has are generated once and kept in
  a table, and the move the env offers is turned back into a move of the
  engine's own by reading the squares of its text: a jump is the only
  step whose rank and file both change by two, so the square it
  captures is the geometric midpoint.
- **The evaluation.** Material (a man 100, a king 130), the house's own
  piece-square tables, and a term that grows the lead as pieces come
  off.
- **The draw.** The position carries the plies since the last capture, so
  the engine sees a forty-ply draw coming.

## Run it

The entry talks to the contest env over HTTP.

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 -P -s main.py
```

MIT licence, see `LICENSE`.

---
<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash</sub>
