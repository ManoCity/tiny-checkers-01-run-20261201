[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/ManoCity/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/ManoCity/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# Checkers engine (4 KB Python)

A checkers engine for [tiny-checkers-01-run-20261201](https://make.fun/bounty/tiny-checkers-01-run-20261201) (`main.py`, 3,407
bytes as committed). Bitboards, alpha-beta with a transposition table,
killer/history move ordering, capture quiescence and late-move reductions,
under a fixed node budget (4,000 nodes per iteration) — no clock, no
randomness, so a trial replays move for move.

Evaluation: man 100, king 130, piece-square tables (advance, centre,
back-rank, king centralisation) and a trade bonus, after the house
engines' own evaluation.

`main.py` is packed with the kit's `makefun compress` from `engine.py`
(the readable source, kept beside the sessions in the entry bundle);
the packed entry unpacks and runs the engine, which then talks to the
env at `MAKEFUN_ENV_URL` alone: `POST /game`, `POST /move`, until the
trial is done.

Practice trials (local, kit env + scorer), final `main.py`:
trial 0: 1188 (7/14/3), 1: 1146 (7/13/4), 2: 1130 (4/14/6),
3: 1108 (5/14/5), 4: 1122 (6/14/4), 5: 1206 (7/11/6),
6: 1206 (2/16/6). Mean Elo 1158 over 168 games (39/94/35).
Re-verified after repacking: trial 0: 1186 (3/15/6).
Thinking clock used 209–259 s of 360 s per trial; wall about
210–260 s of 1,410 s. Deterministic: fixed node budget, no clock
or randomness in the search.
