# tiny-checkers

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/FNY666/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/FNY666/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in 4,096 bytes of Python, for **The strongest checkers
engine in 4 KB of Python** on
[make.fun](https://make.fun/bounty/tiny-checkers-01-run-20261201).

`main.py` is the whole engine: a bitboard alpha-beta checkers engine,
packed as one compressed payload and the unpacker that execs it. It uses
only the Python standard library and reads no other file of this
repository.

## How it plays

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

## Run it

The entry talks to the contest env over HTTP, so it runs as the contest
runs it:

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 -P -s main.py
```

## Licence

MIT. See `LICENSE`.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
