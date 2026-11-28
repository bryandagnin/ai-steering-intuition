# Finding 0001: What Program Space v1 models, and how it behaves

**Status:** Established · **Recorded:** 2026-11-29 · **Class:** stable, append-only

> **Scope.** The toy model inside `pages/program-space/index.html` as committed
> on 2026-11-29 (published as artifact version 1): its fields, its sampler, its
> agent loop and the numbers measured from it. What the picture is meant to
> say is ADR 0001; whether the picture is true of real models is not covered.
>
> **What is fixed here.** Everything below is read from the page source or was
> measured by running the page in the browser on 2026-11-29.
>
> **What is NOT fixed.** Every value is hand-tuned to read well
> [my construction]; none is calibrated against real model behaviour. A later
> page version that changes the constants needs its own finding.
>
> **Provenance and how much weight to give this:** source code and in-browser
> measurement of this island's own page. Reliable for what the page does, and
> silent on what real models do.

## The loss field

- `loss(x, y, z)` in the page script returns 0 to 1 over the cube
  [-1, 1]³: a 4-octave value-noise base plus seven Gaussian basins combined by
  `min`, warped by a second noise field. It is baked into a 72³ `R8` 3-D
  texture that the fragment shader raymarches (step 0.018, up to 200 steps).
- Named basins: *what you meant* at (0.42, −0.22, 0.30), floor 0; *another
  valid solution* at (−0.58, 0.52, −0.46), floor 0; *the common answer* at
  (−0.12, 0.10, −0.06), floor 0.30. Four unnamed local dips have floors
  0.42 to 0.46.
- A sample **passes** when loss < 0.15. The status text calls a failing sample
  with loss below 0.48 "plausible".

## The model's cloud

- `mixture(t)` for context `t` in [0, 1] is two isotropic Gaussians: a
  generic mode on *the common answer* (σ 0.10, weight ∝ 0.85·(1−t)^1.8) and a
  task mode moving from (−0.05, 0.05, 0.05) to *what you meant* along
  1−(1−t)^2.2 (σ from 0.34 to 0.05 along t^0.55, weight ∝ 0.15 + 0.85·t).
- Measured chance that one sample passes (3000 samples, seed 1234, run in the
  browser): t = 0 → 0%, 0.05 → 0.1%, 0.2 → 0.4%, 0.42 → 2.5%, 0.6 → 11.6%,
  0.8 → 34.8%, 1.0 → 78.4%. The scenes use t = 0.05, 0.55, 0.88, and 0.55 with
  tests; 0.55 and 0.88 were not measured directly.

## The agent loop

- Five attempts a round, up to 12 rounds. In round 1 all five are drawn from
  the cloud. After that each attempt is a fresh cloud sample with probability
  0.3; otherwise it is a step down the finite-difference gradient from the best
  attempt so far (length min(0.16, 0.06 + 0.25·loss)) plus noise of
  σ 0.08·0.8^round. The loop stops at the first pass.
- Measured: six runs of step 4 (t = 0.55, tests on) all passed, after 1, 1, 2,
  2, 2 and 9 rounds.
