# Rationale: ai-steering-intuition

**Date:** 2026-11-29

> User-owned. Agents: read in full every session. Edit only when a steer is in
> tension with it, and tell the owner (`AGENTS.md`, "Recording owner steering").

## Goal

Build up, and keep, the owner's own intuition of what using AI for coding
actually does: a model proposes code from a distribution of what looks
plausible, the user steers that distribution with words, code and feedback,
and only measurement (tests, types, review) shows where a proposal really
landed. The intuition is expressed as interactive visualisations, starting
with Program Space (`pages/program-space/`), and refined through many
variations until the owner is satisfied with it.

## Why it matters

An explicit, inspectable picture of the intuition can be tested, argued with
and refined in a way an implicit one cannot. Without this island each
variation lives only in a chat session and a private artifact: versions, the
reasons behind them and the ideas tried and dropped are all lost between
sessions.

## Constraints and non-goals

- The pages state the owner's perspective (steering A2). They present it as
  intuition, not as a claim about model internals, and label toy models as toy
  models.
- Each page is one self-contained HTML file that publishes as a claude.ai
  artifact within its page contract (R-002). The source of truth is
  `pages/<name>/` in this island; a published artifact is a copy of it.
- Pages hold nothing private (real colleagues, employer code or data), so that
  any of them could be made public later without rework (steering A4).
- No audience-specific polish until an audience is chosen (`QUESTIONS.md`).
- Non-goal: a rigorous or quantitative account of LLM behaviour. Fields,
  odds and loops in the pages are illustrative.
- Non-goal: a general visualisation library. Pages may share code by copying.
