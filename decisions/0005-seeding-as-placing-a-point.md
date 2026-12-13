# ADR 0005: Show a prompt as placing a point, with a map of where every seed goes

**Date:** 2026-12-13
**Status:** Accepted

## Context

Steering A10: the owner was "not too sure what the prompt part is supposed to
convey" in Seeding the Vector v1 (ADR 0004), and wondered whether the example
was over-simplified. In v1 the prompt chips changed a decoded word list and an
arc on the sphere. Nothing showed *why* one seed gives a different series
from another, or what made a series "desirable".

## Decision

Keep the trained embedding and the hand-written next-step rule from v1, and
change what the prompt section shows. The agent chose this; the owner has not
ruled on it.

- **An outcome map on the sphere.** The page runs the next-step rule from
  2,200 evenly spread starting points and paints each green if its series
  reaches a chosen word ("Wanted: a series that reaches…": ship, africa,
  database, or no goal). The prompt's words only place the seed on that map.
- **Seeds without words.** Clicking empty sphere drops a seed directly, to
  show that the words are just one way of choosing a point.
- **A verdict line** under the decoded series: whether it reaches the goal,
  how much of the sphere is green, and the green region's mean cosine to the
  goal word.
- **Five steps:** untrained; trained; "A prompt is a place" (purge + write
  misses ship); "Move the seed" (adding test lands in the green and the
  series ends in ship); "Same seed, untrained".

## Consequences

- The untrained model is not noise on the map. Its green regions are just as
  contiguous (they are cells of whichever word a seed resembles), only in
  arbitrary places. So the page's claim changed from "untrained points
  nowhere" to "training doesn't create the regions; it lines them up with
  what the words mean". The alignment number carries that claim (finding
  0004). [inference] This is closer to A8's wording, "fall in the right
  direction", than v1 was.
- Only one wanted word at a time; "desirable" is reduced to "the series
  contains this word".
- The next-step rule is still hand-written (see `QUESTIONS.md`).
