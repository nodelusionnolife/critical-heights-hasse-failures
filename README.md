# Critical heights of Hasse failures: reproducibility code

Supplementary computational materials for Songyu Gu, *Critical heights of Hasse failures in three two-isogeny descents*.

The repository contains the finite computational checks and selected formalized identities accompanying the manuscript. The manuscript is not included.

## Reproduce the arithmetic

Download [critical-heights-code-only.zip](critical-heights-code-only.zip) and extract it. From the extracted directory, run with Python 3.9 or later (standard library only):

```sh
python3 verify/finite_descents.py
python3 verify/phases.py
```

The first script verifies the full local Kummer-image computations and the three lists of failing parameters at t=269, as well as the local solubility and descent obstruction at t=241. The second checks the anchor census through 1400, finite Lucas identities, covariance blocks and residual-band overlap computations. Expected output is in `verify/finite-results.txt`. Both scripts were rerun on 11 December 2026 and matched the expected output.

## Rebuild the formal components

Use Lean 4.19.0 and mathlib4 commit `c44e0c8ee63ca166450922a373c7409c5d26b00b` with the ordinary mathlib build cache. Set `MATHLIB_DIR` to the absolute path of that checkout and `LEAN_BIN` to the directory containing the matching `lean` and `lake` executables. On a Unix-like system, run:

```sh
python3 verify/lean/run.py ActualShaTriple HasseFiltration HasseAnchorGap MicroscopicHasseInverse
```

The runner builds the eight local source modules and dependencies in a private overlay (`verify/lean/build`). The retained cold-build log records 42 distinct declarations, with only `propext`, `Classical.choice`, and `Quot.sound` in their axiom reports. These modules check selected algebraic identities, descent comparisons, covariance computations, and deterministic inversion steps. The analytic sieve, probabilistic arguments, external quartic Pell theorem and isogeny inputs are established or cited in the manuscript, rather than formalized by this code.

## Verify the archived files

From the extracted directory:

```sh
sha256sum -c SHA256SUMS
```
