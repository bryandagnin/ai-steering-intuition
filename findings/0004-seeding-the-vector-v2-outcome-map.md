# Finding 0004: What Seeding the Vector v2's outcome map shows

**Status:** Established · **Recorded:** 2026-12-13 · **Class:** stable, append-only

> **Scope.** The outcome map and prompt scenes added to
> `pages/seeding-the-vector/index.html` on 2026-12-13 (ADR 0005). The
> embedding, training and next-step rule are unchanged from v1 (finding 0003).
>
> **What is fixed here.** Read from the page source, or measured by running
> the page's own functions in the browser on 2026-12-13 (training seed
> 20251129, keep-context on).
>
> **What is NOT fixed.** The wanted words, the 2,200-point lattice and the
> scene prompts are the agent's choices [my construction]. Another training
> seed gives different maps.
>
> **Provenance and how much weight to give this:** in-browser measurement of
> this island's own page. Reliable for what the page does; silent on real
> models.

## How the map is made

- 2,200 starting points on a Fibonacci lattice over the sphere. Each runs the
  v1 next-step rule (finding 0003) with that point as seed and context, and is
  green if any word of its series is the wanted word.
- The verdict line reports the green share of the sphere and the mean cosine
  between green points and the wanted word's own vector ("alignment").

## Measurements

| Wanted word | Green share, trained | Green share, untrained | Alignment, trained | Alignment, untrained |
|-------------|---------------------|------------------------|--------------------|----------------------|
| ship | 11.5% | 37.7% | +0.82 | +0.38 |
| africa | 14.7% | 12.8% | +0.80 | −0.16 |
| database | 31.4% | 11.4% | +0.36 | −0.09 |

- Neighbour agreement (share of each sampled point's 6 nearest lattice
  neighbours with the same colour, goal ship): trained 0.978, untrained
  0.904. Both maps are contiguous regions, not noise.

## The scene prompts (trained unless stated)

| Prompt | Series | Reaches ship? |
|--------|--------|---------------|
| purge + write | cache key tenant middleware request user database | no |
| purge + write + test | cache test purge passes ship | yes |
| purge + write + test, untrained | pet cache key animal user request loyal | no |
| cache + tenant + test | key tenant middleware request user database query | no |

- Single-word seeds that reach ship: trained, test and passes; untrained,
  user, key, request and passes.
- The inverse projection used for "click to drop a seed" round-trips
  screen → sphere → screen with error under 0.01 px at three test points.
