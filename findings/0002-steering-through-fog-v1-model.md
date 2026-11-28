# Finding 0002: What Steering Through Fog v1 models, and how its story plays out

**Status:** Established · **Recorded:** 2026-11-29 · **Class:** stable, append-only

> **Scope.** The toy model inside `pages/steering-through-fog/index.html` as
> committed on 2026-11-29 (published as artifact version 1). It reuses the
> Program Space landscape (finding 0001) with the changes listed here. The
> reasons for the design are in ADR 0003.
>
> **What is fixed here.** Everything below is read from the page source or was
> measured by running the page's own functions in the browser on 2026-11-29.
>
> **What is NOT fixed.** All constants are hand-tuned so the scripted story
> reads clearly [my construction]. Free play with other seeds or steers is not
> measured here.
>
> **Provenance and how much weight to give this:** source code and in-browser
> measurement of this island's own page. Reliable for what the page does, and
> silent on what real agents do.

## Changes from Program Space v1

- The *what you meant* basin is wider: σ (0.30, 0.24, 0.34) instead of
  (0.25, 0.18, 0.31).
- Two losses. `lossTests` is the v1 field. `lossTrue` adds a hidden term: a
  sigmoid wall (offset 0.02, width 0.035) across the half of the meant basin
  that faces the common answer, times a Gaussian bump (σ 0.32) around the
  basin, height 0.55. The agent's feedback uses `lossTests` until the
  concurrent-writes test is added, and `lossTrue` after.
- Fog: a 64³ `RG8` texture of what is known. Each agent step lights a Gaussian
  of σ 0.09 around the new point (channel R). Shipping lights σ 0.16 and
  reveals the hidden term there (channel G). Rendered loss is the tests' loss
  where the hidden term is unrevealed and the true loss where it is revealed.
  "Lift the fog" shows everything.

## One agent step

The next point is the current point plus a step of length 0.022 + 0.05·loss
along the normalised sum of four vectors:

- **test feedback:** −0.5 × the finite-difference gradient of the active
  loss, clipped to length 1.2;
- **model's pull:** toward the context mixture's mode centres (v1 `mixture`),
  clipped to length 1, times 0.45;
- **your steer:** toward the steer target with strength starting at 1.6,
  decaying ×0.95 a step to a floor of 0.9, until within 0.12 of the target
  or 45 steps have passed;
- **noise:** σ 0.35 on each axis.

## The scripted story (seed 11, context 5%)

Measured by replaying the four scenes' actions without animation:

| After | Step | Tests loss | True loss | Where |
|-------|------|-----------|-----------|-------|
| 1 Let it iterate (36 steps) | 36 | 0.329 (fail) | 0.382 | in the common answer's dip |
| 2 Step in (steer to the meant basin's centre) | 55 | 0.117 (pass) | 0.617 (broken) | near half of the meant basin, hidden term 0.50 |
| 3 Ship it | 55 | 0.117 | 0.617 | wall revealed; status names the concurrent-writes bug |
| 4 Add the test, keep going | 62 | 0.139 (pass) | 0.139 (works) | far side of the wall, hidden term 0.08 |

Under 1% of the cube's voxels are known (> 0.5) at the end of scene 4.

An earlier version, where the steer decayed ×0.93 a step over 16 steps,
failed scene 2: the path fell back into the common answer's dip (step 116,
tests loss 0.30).
