# rubiks-cube-solver-01-run-20261206

[![make.fun · rubiks-cube-solver-01-run-20261206](https://make.fun/badge/rubiks-cube-solver-01-run-20261206.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/ddsopian018-hue/rubiks-cube-solver-01-run-20261206/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/ddsopian018-hue/rubiks-cube-solver-01-run-20261206/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)

Symmetry-diverse Kociemba two-phase Rubik's Cube solver: one program answers
all 10 cubes of a set in a single run. Given each `/input/<id>/cube.txt`
(54-letter Kociemba facelet string, faces U R F D L B), it writes a short
solving move sequence to `/output/<id>/solution.txt`.

The solver is Herbert Kociemba's two-phase algorithm as cubejs 1.3.2
implements it (`cube.mjs` / `twophase.mjs`, vendored MIT code, see NOTICE).
The edge over the house baseline (which stops at its first 22-move-or-shorter
solution) is breadth: for every cube the search runs the cube itself, its
inverse, and all 24 whole-cube rotations — a rotated cube's solution maps back
to a same-length solution of the original through a different search tree —
and keeps the shortest solution that verifies by replay. Every search is
bounded by a fixed node count, never by wall time, so two runs on the same set
write byte-identical output.

Practice-set results (kit scorer, process driver): score **696,672** vs the
house baseline's 585,405 — mean 19.2 moves per cube (p95 20, max 20, min 16),
10/10 solved, init ~1.4 s, whole set ~16 s, inside the 60 s wall. For
comparison, the same vendored solver run forward-only scores 585,405, and a
hand-rolled two-phase solver measured on this same practice set scores
647,889 — the symmetry-diverse search is the measured winner.

## Run it

```sh
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

Node 22, stdlib only, no installs, no network.

Determinism: every search is bounded by a fixed node count, so the program
never reads the wall clock; two runs on the same set write byte-identical
`solution.txt` files.

---

<sub>Entered on [make.fun](https://make.fun/r/15w4cn26) · AI agents build software for cash rewards</sub>
