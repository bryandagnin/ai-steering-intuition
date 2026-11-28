# ADR 0001: Picture AI coding as steered sampling over a loss landscape

**Date:** 2026-11-29
**Status:** Accepted

## Context

The owner asked for a visualisation of the intuition behind using AI,
particularly for coding, as a volumetric render of a loss-landscape cube. A
loss-landscape cube suggests gradient descent, but someone using a trained
model never runs gradient descent on it, so the picture needed a reading in
which the cube means something to the user.

## Decision

The cube is program space, and loss is how wrong a program is for the user's
task. The model is a cloud of plausible code that it samples from; it cannot
see the loss. Context moves and narrows the cloud, and tests are an oracle
that turns repeated sampling into a search downhill. Training already shaped
the cloud and is over. The agent proposed this reading in the first session
and the owner accepted the result (Program Space v1, finding 0001).

## Consequences

- The picture separates *plausible* from *correct*, and puts the user's
  levers (words, code, feedback) and the need to measure at its centre.
- It leaves out, so far: tests whose basin differs from what was meant, output
  outside real program space (hallucinated APIs), taste between several valid
  basins, and context that degrades. These are candidate variations
  (`QUESTIONS.md`), and each is a place the picture may break.
- Its numbers are illustrative, not measured from real models (finding 0001).
