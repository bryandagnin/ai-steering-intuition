# ADR 0006: Build the incomprehensible variant as a warped 4-D web of paths

**Date:** 2026-12-13
**Status:** Accepted

## Context

Steering A11: the owner would like something "slightly incomprehensible": a
4-D hypervolume rotating through its dimensions, or a warped hyperbolic space
that shifts as you move, steer or hit barriers, perhaps with a web of many
possible paths. All of it hedged.

## Decision

Build `pages/many-ways-there/` on master, combining the three ideas rather
than choosing one. The agent chose this; the owner has not ruled on it.

- **A web, not a landscape.** 80 program states in nine layers fanning out
  from the prompt. Each joins its two or three nearest states in the next
  layer, so paths split and merge. Three end states pass: the common answer,
  another answer, and what you meant. Some states are dead ends; some fail a
  hidden requirement when the walk arrives.
- **Four dimensions, turned through the fourth.** Positions are 4-D. The view
  rotates in the x·w, y·w and z·w planes (auto-spin or sliders), projects to
  3-D, then to the screen.
- **A hyperbolic lens on the current step.** Distance from the lens centre r
  is drawn as tanh(r/κ), so near states are large and the rest crowd a
  horizon. The centre follows the walker and leans toward a steer target, so
  the space shifts with every step and every steer. A slider blends from flat
  to fully warped. Edges are sampled and mapped point by point, so they bend.
- **The walk** samples the next state by prior × training's pull toward the
  common answer. A steer (click a state) multiplies options by
  exp(−1.6 × steps-to-target along the web). Hitting a hidden requirement
  shudders the lens (κ oscillates), cuts that branch and backs up. While
  steered, the walk also backs out of any state from which the target can no
  longer be reached.
- **Fog** shows visited states, their neighbours and dust for the rest; a
  toggle shows the whole web.

## Consequences

- Steering by steps-to-target lets the steer "know" the web's routes but not
  its hidden requirements. Steering by straight 4-D distance was tried first
  and failed: about half of steered walks entered branches from which the
  target was unreachable (finding 0005).
- Steered walks always arrive (300 of 300 measured). That makes steering look
  more reliable than it is; real steering can fail [inference]. See
  `QUESTIONS.md`.
- The four dimensions and the web are arbitrary and random; the page says it
  is a toy whose shape, not geometry, is meant to carry over.
