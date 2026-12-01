# Tiny checkers engine

An 8x8 English draughts engine in one Python file: bitboard move
generation (compulsory captures, multi-jumps, crowning ends the move),
negamax alpha-beta with a transposition table, killer moves, history
ordering and capture-only quiescence, searching under a fixed node
budget per move so replays play the same moves. It talks to the env
alone over HTTP and makes no model calls.
