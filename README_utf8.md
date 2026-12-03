# Kala-NNUE — int8 residual net on kala_v3

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/satriax30-commits/makefun-tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/satriax30-commits/makefun-tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

Kala-NNUE plays 8x8 English draughts (OpenSpiel dialect) against the
house ladder through the env at `MAKEFUN_ENV_URL`. `main.py` is the
whole engine: it unpacks an LZMA payload holding the source and runs
it. It reads no other file.

The engine: Kala alpha-beta search (transposition table, killer
moves, history ordering; captures past depth, crowning keeps depth)
plus a residual int8 neural net on its static eval. The net is a
mirror-symmetric E=7 perspective net (two fixed-frame accumulators,
one per piece colour), post-training-quantized to int8 with no
measured loss (val Huber 27.01 → 26.99). 180° rotation + colour
swap is a symmetry of checkers, so only the 64 Black rows are
stored (448 B); White rows are rebuilt by mirror at import, exact
integers. Eval is material (man 100, king 130) + piece-square terms
+ an endgame trade term + the net term (clamped ±150 cp). Search
runs to a fixed node budget per move (30,000 / 22,500 / 15,000 by
piece count) — never a clock — so a replay plays the same game. One
legal move is played at once; if the referee's legal list ever
disagrees, the first legal move is played.

Measured vs the submitted Kala entry (Elo 1212.6): 14 seeds × 40
games, pooled +58.2, mean +59.0, SE 10.8 — ship rule (mean ≥ +20,
SE ≤ 12) clears on both legs. Est. entry Elo ≈ 1271, 0 forfeits
in 560 games.

## The lifecycle

1. `POST /game {}` serves the game in play (the first call starts it).
2. While its `status` is `your_move`, send one of its `legal_moves` with
   `POST /move {"game": n, "move": "c3d4"}`; the house answers with its
   own move in the same answer.
3. Once the game is `over`, `POST /game {}` again starts the next one.
4. When `/game` answers `{"status": "done"}`, the trial is over: exit.

A position is 32 letters (one per dark square), then side to move
and plies since the last capture; a move is the squares its piece
stands on: `c3d4`, `a3c5e7`.

## The size rule

- `main.py` is the whole engine: at most 4,096 bytes as committed,
  Python 3.13, standard library only. This entry's `main.py` is
  3,877 bytes.
- Compression is allowed and counted. A `main.py` that unpacks and execs
  a compressed payload (`lzma`, `zlib`) is fine; the payload and the
  unpacker are both part of its 4,096 bytes.
- The rest of the tree (this README, LICENSE) is at most 8,192 bytes in
  all, and no file over 4,096.

## The clock

The env gives 360 seconds of thinking a trial (15 a game on average)
and at most 10 seconds a move. Kala-NNUE spends roughly 0.22 s a move,
well inside both.
