# Hex30-Lean

**English** | [中文](README.zh-CN.md)

A self-contained Lean 4 formalization of Friedman's hexagonal-grid
`1-2-4-5-6` problem: the minimum number of cells is **30**.

The problem asks for a finite, connected set of hexagonal cells with no
repeated cell such that the vertex degrees are all in `{1, 2, 4, 5, 6}` and
each of these five degrees occurs the same number of times. The lower bound
allows holes.

This repository formalizes the construction, the lower bound, and their
combination:

| Result | Meaning |
| --- | --- |
| `H30.upper` | There is a valid set of exactly 30 cells. |
| `H30.lower` | Every valid set has at least 30 cells. |
| `H30.optimum` | The minimum is exactly 30. |

The formalization is not a claim of first discovery of the result.

## Problem source

Erich Friedman's Math Magic, problem 1216:
<https://erich-friedman.github.io/mathmagic/1216.html>

## Repository contents

| Path | Purpose |
| --- | --- |
| [`Hex30.lean`](Hex30.lean) | The complete Lean 4 proof. |
| [`hex.js`](hex.js) | Independent JavaScript check of the 30-cell witness and the small-case center-cell counts. |
| [`verified/`](verified/) | Logs from the verification runs. |
| [`lean-toolchain`](lean-toolchain) | Pinned Lean toolchain (`leanprover/lean4:v4.37.1`). |
| [`.github/workflows/verify.yml`](.github/workflows/verify.yml) | GitHub Actions workflow that checks the Lean proof and the JavaScript witness. |
| [`SHA256SUMS.txt`](SHA256SUMS.txt) | SHA-256 checksums for the repository files. |

## Requirements

- **Lean 4.37.1** with `Std` (no Mathlib dependency).
- **Node.js** (optional; only needed to run `hex.js`).

The proof was checked with the command-line `lean` executable. You can install
the pinned toolchain with [elan](https://github.com/leanprover/elan):

```bash
elan toolchain install leanprover/lean4:v4.37.1
```

## Verification

From the repository root:

```bash
lean --version
lean Hex30.lean
node hex.js
```

`lean Hex30.lean` should finish without errors. The final three lines are the
axiom checks for the main theorems:

```text
'H30.upper' depends on axioms: [propext, Classical.choice, Quot.sound]
'H30.lower' depends on axioms: [propext, Classical.choice, Quot.sound]
'H30.optimum' depends on axioms: [propext, Classical.choice, Quot.sound]
```

`node hex.js` checks the witness and the small-case counts and should print:

```text
1 1 7
2 9 10
3 99 12
4 1194 14
5 15198 16
witness 30 30 0,6,6,0,6,6,6 enclosed empty cells 0
```

The captured outputs are stored in [`verified/Lean.log`](verified/Lean.log)
and [`verified/Node.log`](verified/Node.log). The GitHub Actions workflow runs
the same checks on every push and pull request.

On Windows, if `lean` is not on `PATH`, invoke the `lean.exe` from your
Lean 4.37.1 installation directly, for example:

```powershell
& "C:\path\to\lean-4.37.1\bin\lean.exe" Hex30.lean
```

## Proof outline

Cells are represented by `Int × Int` with the six hexagonal neighbor offsets
in `H30.ds`. The predicate `H30.Valid` captures the problem statement:
no repeated cells, connectedness, allowed degrees, and equal multiplicities
for degrees `1, 2, 4, 5, 6`.

- `H30.upper` verifies the explicit 30-cell board.
- `H30.lower` proves that no valid set with fewer than 30 cells exists.
- `H30.optimum` packages the two directions into the exact optimum.

The proof uses only Lean's standard axioms `propext`, `Classical.choice`, and
`Quot.sound`, as reported by `#print axioms`.

## License

This repository is released under the [MIT License](LICENSE).
