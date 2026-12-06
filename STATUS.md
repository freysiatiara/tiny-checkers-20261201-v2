# STATUS — Tiny Checkers v2 rewrite (fresh session, 2026-12-06)

Engine: bitboard checkers, alpha-beta + PVS + LMR + transposition table,
capture-only quiescence, iterative deepening, fixed node budget N=12000/move.
No clock in search (deterministic), no randomness, no model calls.

Local tests (harness in tiny-checkers-v2-rewrite-test/, independent
coordinate-based move generator as cross-check):
- perft start: 7 / 49 / 302 / 1469 / 7361 (depths 1-5), 0 mismatch vs
  independent generator; midgame position depths 1-4 also 0 mismatch.
  Published counts agree (7/49/302/1469/7361/36768 depths 1-6).
- rules: compulsory capture, multi-jump, crown-ends-move, king 4-dir moves OK.
- clock-safety: avg 0.16 s/move, max 0.63 s/move; ~7.4 s/game of engine
  thinking -> ~178 s for a 24-game trial, inside the 360 s clock.
  grade-local trial ran 162.3 s wall for 24 games, exit 0, no timeouts.
- depth reached: 8 (start), 7-8 middlegame.

Local Elo vs plain alpha-beta opponents (own harness, 28 games, seed 11):
- vs depth-6 (house 1087): W2 D14 L0, score 0.562 -> Elo ~1131
- vs depth-8 (house 1235): W1 D10 L1, score 0.500 -> Elo ~1235
- pooled MLE Elo: 1176

Ground truth — grade-local trial-0 (kit, process driver, 3 runs):
- run 1 (HIST poison bug): Elo 353, W0 D3 L5, futility stop after 8 games.
- run 2 (HIST fix, colour bug still in): Elo 168, W1 D0 L4, futility, 5 games.
- run 3 (both bugs fixed): Elo 925, W6 D12 L6, all 24 games (stop cap).
  Per level: beat depth-2, split with depth-4 (W4 D11 L3), lost to
  depth-6 (0-2) and depth-8 (0-1). True strength ~ house depth-4.

Bugs found and fixed in this session:
- HIST/KILL tables accumulated across games and poisoned move ordering
  (history scores up to 1589 from stale positions); now cleared per move.
- Driver read st["colour"] as "b"/"w" but the env sends "black"/"white",
  so black games were searched as white and every free move fell back to
  legal_moves[0]; now parsed with startswith("b").

Build:
- source.py kept OUT of the repo (repo cap is 8192 B total; source.py
  ships via bundle). Location for the finisher:
  ~/workspace/makefun/tiny-checkers-v2-rewrite-test/source.py
- main.py 2608 B (kit compress),
  sha256 b9c66911576a67dcb55157e4d9f40260a5ed83b212ffa0e2feda736d0d2eb7c4
- repo total (main.py + README + LICENSE + STATUS): ~5.7 kB, under 8192 B.

Gate: submit ONLY if Elo > 1250 (v1 = 1250). Grade-local Elo 925 < 1250.
VERDICT: NO-GO — do not submit this entry. The engine is correct and
clock-safe but ~325 Elo short of v1; closing that gap needs a
fundamentally stronger engine (faster search / better eval), not tuning.
