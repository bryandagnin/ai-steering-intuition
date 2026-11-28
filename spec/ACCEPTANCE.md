# Acceptance Criteria: ai-steering-intuition

**Date:** 2026-11-29

> User-owned. Agents: read in full every session. Edit only when a steer is in
> tension with it, and tell the owner (`AGENTS.md`, "Recording owner steering").

## Definition of done

The thread is open-ended by design (steering A3): it continues through
variations until the owner ends it.

- [ ] The owner has declared the thread finished.
- [ ] Every variation explored either has a page under `pages/` or an ADR
      recording why it was dropped.
- [ ] Every kept page's published artifact is listed in `STATE.md`, and its
      published version matches its `pages/` source at the final commit.
- [ ] A finding states the intuition in prose: what the pictures claim, where
      the analogy holds and where it breaks.

## Distillation (required for every thread)

- [ ] `findings/` and the final pages distilled into a home the owner names at
      the end: tentatively a public GitHub repo for anyone curious (steering
      A4), otherwise `ai-grounding/wiki/research/agents/` with an `INDEX.yaml`
      entry. Before anything is made public, the owner reviews it for private
      content. Anything lasting still sitting only in `STATE.md` is a finding
      that was never filed — file it before distilling.
- [ ] Essence of `decisions/` and `spec/STEERING.md` captured in the distilled
      document(s). Steering that governs a distilled artifact (skill, tool,
      method) travels with that artifact.
- [ ] Island archived or deleted; auto-memory pointer removed.
