# Verification logs

- `Lean.log` is the output of `lean Hex30.lean` for the pinned Lean 4.37.1
  toolchain. It records the axioms used by `H30.upper`, `H30.lower`, and
  `H30.optimum`.
- `Node.log` is the output of `node hex.js`.

The same commands are run by the GitHub Actions workflow in
`.github/workflows/verify.yml`.
