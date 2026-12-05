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
  its move there. A jump lifts the piece, so its own square is empty for
  the rest of the sequence. Forty plies with no capture is a draw.
- **The search.** Negamax with a transposition table, killer moves, a
  history table and iterative deepening. Every move but the first is
  looked at in a null window first (principal variation search), and a
  quiet move late in the order is looked at two plies shallower (a
  selective depth reduction); the full window is used again only when
  the narrow look says the move may beat alpha. That reaches about depth
  12 where plain alpha-beta reached depth 10. The search goes on through
  every capture the rules force, so a leaf is never a position with a
  capture to make. A move is chosen by a fixed **node budget** (12,000
  nodes), never by the clock: the trial is replayed and has to play the
  same moves. The budget is also what the trial's 360 s of clock, shared
  by all 24 games, has to cover: at 24,000 nodes a whole trial ran out of
  clock and lost two games on time, at 12,000 it used 170 s and lost none.
- **The evaluation.** Material (a man 100, a king 130), the house's own
  piece-square tables, and a term that makes the side ahead in material
  more ahead as pieces come off.

## Run it

The entry talks to the contest env over HTTP.

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 -P -s main.py
```

MIT licence, see `LICENSE`.

---
<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash</sub>
