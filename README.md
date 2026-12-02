# Kala — checkers engine in 4 KB

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/satriax30-commits/makefun-tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/satriax30-commits/makefun-tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

Kala plays 8x8 English draughts (OpenSpiel dialect) against the house
ladder through the env at `MAKEFUN_ENV_URL`. `main.py` is the whole
engine: it unpacks an LZMA payload holding the Kala source and runs it.
It reads no other file.

The engine: negamax alpha-beta with a transposition table, killer moves,
history ordering and principal-variation search; captures are searched
past depth, crowning keeps its depth. Evaluation is material (man 100,
king 130) plus piece-square terms and an endgame trade term. Search runs
to a fixed node budget per move (9,000 / 14,000 / 18,000 nodes by piece
count) — never a clock — so a replay plays the same game. A position with
one legal move is played at once; if the referee's legal list ever
disagrees with the engine's move, the first legal move is played.

## The lifecycle

1. `POST /game {}` serves the game in play (the first call starts it).
2. While its `status` is `your_move`, send one of its `legal_moves` with
   `POST /move {"game": n, "move": "c3d4"}`; the house answers with its
   own move in the same answer.
3. Once the game is `over`, `POST /game {}` again starts the next one.
4. When `/game` answers `{"status": "done"}`, the trial is over: exit.

A position is 32 letters, one per dark square (a1 c1 e1 g1 b2 d2 ...
h8), then the side to move and the plies since the last capture. A
move is the squares its piece stands on in turn: `c3d4`, `a3c5e7`.

## The size rule

- `main.py` is the whole engine: at most 4,096 bytes as committed,
  Python 3.13, standard library only. It reads, imports or execs no other
  file in the repository.
- Every byte counts: comments, whitespace, docstrings.
- Compression is allowed and counted. A `main.py` that unpacks and execs
  a compressed payload (`lzma`, `zlib`) is fine; the payload and the
  unpacker are both part of its 4,096 bytes.
- The rest of the tree (this README, LICENSE) is at most 8,192 bytes in
  all, and no file over 4,096. MIT, BSD, ISC and 0BSD licences fit.
- Search to a fixed depth or node count, never a clock: a contender's
  trials are replayed and must play the same moves.

## The clock

The env gives 360 seconds of thinking a trial (15 a game on average)
and at most 10 seconds a move. Kala spends roughly 0.1–0.3 s a move,
well inside both.

## Grade it locally

From inside the dev kit:

    makefun grade-local --kit . --bot <your repository> --driver process

It plays a practice trial against the house engines and prints the Elo.
