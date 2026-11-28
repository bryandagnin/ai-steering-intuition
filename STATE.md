# State: ai-steering-intuition

**Last updated:** 2026-11-29 (session 1, phase 3)

> Rewritten wholesale each session — no history here; git is the history.
> **Current direction only.** Established facts go to `findings/`, external
> source pointers to `REFERENCES.md`; a wholesale rewrite must not be able to
> lose either.

## Current position

There are three pages on master and one on a branch, and every published
artifact has its source in the repo (steering A6).

- **Phase 3, Seeding the Vector** (A8; ADR 0004, finding 0003) is the
  owner's core intuition, in a first version. Its live training reproduces
  the serval / cat / dog / mammal example, and its seeded series reads as
  sense when trained and mixes topics when untrained. This is the thread's
  current focus.
- **The RTS variant, Last Seen** (A7), lives only on branch
  `hypothesis/rts-fog-of-war`. Its story was measured by simulation (in the
  branch's commit message); it is not yet distilled into an ADR.
- **Phase 2, Steering Through Fog** (ADR 0003) and **Program Space v1**
  (ADR 0001) are unchanged.

Not yet checked: animated playback in a visible pane, real pointer input on
all three newer pages, and phone layout for any page. The owner has not yet
reacted to phase 2, the RTS variant or phase 3.

## Next actions

1. Get the owner's reaction to Seeding the Vector, then work through its
   `QUESTIONS.md` entries one at a time, starting with whether the
   next-step rule should be learned too.
2. Ask what happens to the RTS branch, and record the answer as an ADR on
   master.
3. Check the unverified items above in a visible pane, then republish any
   page that changes, updating its published version below in the same
   commit.

## Artifacts

All private claude.ai artifacts; only the owner can open them until shared.
A claude.ai session republishes one by passing its URL.

| Page | Source | Artifact | Version |
|------|--------|----------|---------|
| Program Space | `pages/program-space/index.html` (master) | https://claude.ai/artifact/UC3sURCwrHWpcPSdLRocaL | 1 (`1795896566-e8ce`) |
| Steering Through Fog | `pages/steering-through-fog/index.html` (master) | https://claude.ai/artifact/LtZzHvjxjv2LvjgLW5BqvK | 1 (`1795902408-d215`) |
| Seeding the Vector | `pages/seeding-the-vector/index.html` (master) | https://claude.ai/artifact/8NZGsmGqq9SnUVKn2QhuPj | 1 (`1795903733-77c8`) |
| Last Seen | `pages/last-seen/index.html` (branch `hypothesis/rts-fog-of-war`) | https://claude.ai/artifact/WZW9nLPEX1EqMSnSGqxfWB | 1 (`1795903548-9e89`) |

The first two were read back from claude.ai on 2026-11-29: each matched its
committed source apart from the HTML wrapper the platform adds. Each page
exposes a `window.__*` hook (`__ps`, `__sf`, `__sv`, `__ls`) for replay
checks.
