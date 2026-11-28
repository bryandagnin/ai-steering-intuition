# ADR 0002: Keep page sources in the island under pages/

**Date:** 2026-11-29
**Status:** Accepted

## Context

`AGENTS.md` says a thread's artifacts live in their own repos. This thread's
only artifacts are single-file HTML pages, and the owner set up the island
for "persistence and version control" of them (steering A1). Sibling islands
already keep small artifacts in-island (`bulk-storage/scripts/`).

## Decision

Each page lives at `pages/<name>/index.html` in this island and is the source
of truth. The published claude.ai artifact is a copy, republished from that
file. The agent chose this; the owner has not ruled on it (`QUESTIONS.md`).

## Consequences

- One repo versions both the pages and the reasoning behind them.
- If the work goes public as a GitHub repo (steering A4), the pages move there
  at distillation and this ADR is superseded.
- A page edited but not republished, or republished but not committed, drifts
  from its artifact. `STATE.md` records the published version of each page.
