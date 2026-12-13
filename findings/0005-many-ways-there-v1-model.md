# Finding 0005: What Many Ways There v1 computes, and how its walks end

**Status:** Established · **Recorded:** 2026-12-13 · **Class:** stable, append-only

> **Scope.** The web, walk and projection in
> `pages/many-ways-there/index.html` as committed on 2026-12-13 (ADR 0006),
> web seed 41.
>
> **What is fixed here.** Read from the page source, or measured by running
> the page's own functions in the browser on 2026-12-13.
>
> **What is NOT fixed.** Every constant (layer sizes, link counts, dead-end and
> barrier rates, pull and steer strengths, temperature) is the agent's choice
> [my construction]. "New web" gives other numbers.
>
> **Provenance and how much weight to give this:** in-browser measurement of
> this island's own page. Reliable for what the page does; silent on real
> models.

## The web (seed 41)

- 80 states in layers of 1, 3, 6, 9, 12, 14, 14, 12, 9; 165 links. States:
  64 plain, 8 hidden requirements, 5 dead ends, and 3 passing ends (common,
  other, meant).
- Positions: layer k sits at radius 0.62·k in 4-D, each state's direction a
  jittered copy of a random parent's. The common answer is the last-layer
  state furthest along x; what you meant is the one furthest from it (4-D
  distance 9.11); the other answer is furthest from both.
- Routes from the prompt to what you meant: 57, of which 12 avoid every
  hidden requirement and dead end. Routes to the common answer: 84.

## The walk

- Option weight = (prior × pull × steer)^(1/0.8). Prior is log-normal
  (σ 0.5). Pull = exp(−1.15 × 4-D distance to the common answer). Steer =
  exp(−1.6 × steps to the target along un-cut links, capped at 10).
- Arriving at a hidden requirement or dead end cuts the link into it and backs
  up. While steered, the walk also backs out of any state from which the
  target is unreachable.

## Measured outcomes (300 walks each, walk seeds s·7919)

| Setting | Common answer | What you meant | Mean steps | Mean back-tracks |
|---------|---------------|----------------|------------|------------------|
| No steer | 295 | 5 | 12.6 | 3.2 |
| Steer toward what you meant | 0 | 300 | 10.7 | 1.9 |

The steered result is insensitive to steer strength (1.0, 1.6 and 2.5 all give
300 of 300).

## Designs that failed (kept so they aren't retried)

- **Steer by straight 4-D distance**, exp(−β·d): of 200 steered walks, β 2.4
  reached what you meant 48 times, β 4 93, β 6 71, β 9 17. Lowering the pull
  (0.35 to 0.85) did not lift it past about half.
- **Steer by steps-to-target without backing out of unreachable states:**
  76 of 300, and 52 to 73 of 200 across pull 0.5 to 1.15 and steer 2.5 to 6.
  A traced failure: the steer chose a branch whose only route on passed a
  hidden requirement; once that was cut, the walk carried on forward and the
  pull took it to the common answer.

## Scenes

| Scene | Walk seed | Result |
|-------|-----------|--------|
| Let it walk | 3 | common answer, 8 steps, 0 back-tracks |
| Steer | 1 | what you meant, 8 steps, 0 back-tracks |
| Hit a hidden requirement | 16 | a requirement planted on layer 4 of the likeliest steered route is hit; what you meant in 9 steps, 1 back-track |
