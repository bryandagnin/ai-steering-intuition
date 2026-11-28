# Finding 0003: What Seeding the Vector v1 computes, and what it produces

**Status:** Established · **Recorded:** 2026-11-29 · **Class:** stable, append-only

> **Scope.** The toy embedding and toy text model inside
> `pages/seeding-the-vector/index.html` as committed on 2026-11-29 (published
> as artifact version 1). The design reasons are ADR 0004; the intuition it
> draws is steering A8.
>
> **What is fixed here.** Everything below is read from the page source or was
> measured by running the page's own functions in the browser on 2026-11-29.
>
> **What is NOT fixed.** The corpus, targets and rule constants are the
> agent's choices [my construction]. A different seed (the page's
> "New random start") gives different numbers; only seed 20251129 is
> measured.
>
> **Provenance and how much weight to give this:** source code and in-browser
> measurement of this island's own page. Reliable for what the page does, and
> silent on what real models do.

## The embedding

- Training data: 17 lines of content words (8 about animals, 9 about the
  caching task), 32 distinct words. Shown on the page under
  "The training data".
- Each word is a unit vector in 3-D, initialised at random (seed 20251129).
  Training is 600 full-batch steps of gradient descent on the sphere
  (learning rate 0.06) of Σ w·(cos − target)² over all pairs. Pairs that
  share a line have target min(0.95, 0.45 + 0.25·count) and weight 1. All
  other pairs have target −0.15 and weight 0.15. A snapshot every 10 steps
  drives the slider.
- Measured cosine similarities:

| Pair | Untrained (step 0) | Trained (step 600) |
|------|-------------------|--------------------|
| serval · cat | −0.70 | 0.86 |
| serval · dog | 0.05 | 0.22 |
| mammal · cat | −0.35 | 0.59 |
| mammal · dog | −0.75 | 0.77 |
| cat · dog | 0.20 | 0.66 |
| cache · cat | −0.66 | −0.91 |

## The toy text model

- The seed is the normalised sum of the prompt words' vectors. Each step
  takes a softmax (β 10) over the cosine between the current vector and each
  word that has a successor in the corpus. It mixes those words' bigram
  successor distributions, scales already-emitted words by 0.1, picks the
  most likely word, and sets the next vector to that word's vector plus
  0.6 × the seed (0 with "keep the prompt in context" off). It stops at
  7 words or at a word with no successor.
- Measured outputs:

| Prompt | Trained | Untrained |
|--------|---------|-----------|
| cache + tenant | tenant middleware request user database query tenant | middleware cache key animal wild pet tenant |
| wild + cat | cat africa | tenant cache middleware mammal animal user ship |
| test | purge cache test passes ship | not measured |
| pet + dog | mammal animal pet home | not measured |

- cache + tenant at training step 150 gives "tenant middleware user database
  query database user"; with the context term off (trained), "tenant
  middleware request user database user query".
- An earlier rule, which set the next vector to an average of successor
  vectors and decoded the nearest word, collapsed to repeating the prompt
  word (cache + tenant gave "tenant tenant").
