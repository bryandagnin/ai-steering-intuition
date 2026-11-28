# ADR 0003: Build phase 2 as a new page: a steered path through fog

**Date:** 2026-11-29
**Status:** Accepted

## Context

Steering A5 asked phase 2 to show what Program Space v1 leaves out: the
direction of travel, the iteration steps, the user steering and interjecting,
and the uncertainty of the landscape itself. It answered the
`QUESTIONS.md` entry "Which variation next?".

## Decision

Build it as a new page, `pages/steering-through-fog/`, and leave v1 as it is.
The agent proposed each mapping below and the owner has not ruled on them.

- **Iteration and direction:** the agent is a path of steps. Each step is the
  sum of test feedback, the model's pull toward its plausible modes, the
  user's steer and noise, drawn as arrows at the head of the path.
- **Unknown landscape:** fog covers everything nobody has measured. A step
  lights only its own neighbourhood. Reverting on the timeline keeps what was
  learned.
- **Unknown unknowns:** a requirement no test covers (concurrent writes) is a
  hidden wall in the target basin. Only shipping reveals it, and adding a test
  for it changes what the agent's feedback can see.
- **Interjection:** a steer behaves like added context. It is a strong pull
  that settles to a lasting one until the path arrives, because a steer that
  faded within a few steps did not get the path out of the wrong dip
  (finding 0002).
- **A four-moment story** (iterate, step in, ship, add the test) with fixed
  seeds, plus free play: run, step, click to steer, revert and branch, ship,
  toggle the hidden test, lift the fog.

## Consequences

- v1 and phase 2 stay separately publishable and comparable, per
  `spec/ACCEPTANCE.md`.
- The page models the *user's* knowledge only through steers. The user's own
  uncertainty about what they want, and a target that moves as they learn,
  are not modelled yet (`QUESTIONS.md`).
- Each step's forces are hand-weighted (finding 0002). The picture shows the
  kinds of force, not their real proportions.
