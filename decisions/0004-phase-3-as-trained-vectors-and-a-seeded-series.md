# ADR 0004: Build phase 3 as live-trained word vectors and a seeded series

**Date:** 2026-11-29
**Status:** Accepted

## Context

Steering A8 gave the owner's own intuition: training selects a geometry in
which related things sit together (serval nearer cat than dog, mammal near
both); a text model is like an embedding model with many vectors in series;
and a prompt seeds the vector that training made fall the right way.

## Decision

Build `pages/seeding-the-vector/` on master, as the agent proposed; the owner
has not ruled on it.

- **The embedding is actually trained, not drawn.** The page runs gradient
  descent from random vectors on co-occurrence in a small corpus that holds
  the owner's own example words, and a slider replays the snapshots. This
  keeps "emerges because training selected for it" true of the picture
  itself.
- **A sphere in 3-D**, because cosine similarity only depends on direction.
- **A toy text model** whose next-step rule uses the trained geometry
  (finding 0003). The prompt's vectors set the seed, an optional context term
  keeps the prompt in play, and the series is drawn as arcs on the sphere and
  decoded back to words.
- **Four steps:** untrained, trained, seed a series, the same seed untrained.
  The last one is the point of the page: identical words get nowhere without
  the trained geometry.

## Consequences

- The page shows selection producing structure, which the earlier pages took
  for granted as the "cloud".
- The next-step rule is hand-written. Only the embedding is learned, so the
  page understates A8's claim that the sequence behaviour is selected too. The
  notes say so.
- Words with the same contexts land on top of each other in 3-D (purge and
  write, wild and serval), and their labels overlap.
- Not yet connected back to phases 1 and 2 (the cloud and the fog as the same
  geometry seen from the user's side). See `QUESTIONS.md`.
