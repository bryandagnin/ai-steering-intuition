# State: ai-steering-intuition

**Last updated:** 2026-12-18 (session 2)

> Rewritten wholesale each session — no history here; git is the history.
> **Current direction only.** Established facts go to `findings/`, external
> source pointers to `REFERENCES.md`; a wholesale rewrite must not be able to
> lose either.

## Current position

The owner reacted to the RTS variant and to phase 3, and asked for a new kind
of picture (steering A9 to A11). Each reaction has been answered with a
reworked or new page, published and committed; none has been reviewed by the
owner yet.

- **Seeding the Vector v2** (A10; ADR 0005, finding 0004). The prompt section
  now paints every possible starting point by whether its series reaches a
  wanted word, so a prompt reads as placing a point. The untrained map turned
  out to be regions too, only misaligned with meaning; the page now says
  training lines the regions up with meaning rather than creating them.
- **Last Seen v2** (A9), still only on branch `hypothesis/rts-fog-of-war`.
  The agent lays a road from main to the feature, and the feature works only
  while the road holds. Teammates' roads that cross it start regressions;
  towers catch them. It also adds context deposits, an effort budget,
  never-seen ground left undrawn, bumpier uphill terrain, a minimap, and a
  "long way round" scene where route choice matters. Measured story is in the
  branch commit "Rework Last Seen as a road-building RTS". Not yet distilled
  into an ADR on master.
- **Many Ways There v1** (A11; ADR 0006, finding 0005), new: a 4-D web of
  program states, turning through the fourth dimension, seen through a
  hyperbolic lens that shifts with each step and steer.
- **Program Space v1** and **Steering Through Fog v1** are unchanged.

The artifact page contract changed (R-004): pages must be full HTML
documents with a `claude:search` description. The three pages published this
session were converted; Program Space and Steering Through Fog are still
fragments and need the same conversion when next republished. Republishing a
fragment-era artifact nests the new page in a legacy wrapper, which has to be
removed with `edit_version` (done for both republished pages this session).

Not yet checked anywhere: animated playback in a visible pane (this
session's pane was hidden, so the 4-D spin and the RTS animation were only
checked by stepping), real pointer input, and phone layout.

The island is public on GitHub (steers A16, A17):
https://github.com/bryandagnin/ai-steering-intuition, remote `github`, with
both branches pushed; rei stays the primary remote. Licensed MIT, CC0 or the Unlicense (A18). On
2026-12-18 GitHub's default branch was `hypothesis/rts-fog-of-war`, not
`master`, until the owner changes it in the repository settings. The maze
rework of Many Ways There is parked (A14, `QUESTIONS.md`).

## Next actions

1. Push every commit to both remotes (`rei` and `github`).
2. Get the owner's reaction to the three pages, starting with the questions
   dated 2026-12-13 in `QUESTIONS.md`.
3. Decide the RTS branch's fate with the owner, then write its ADR on master
   (merge Last Seen as a kept page, or drop it).
4. Check playback, pointer input and phone layout in a visible pane; convert
   and republish the two fragment-era pages if either changes.

## Artifacts

All private claude.ai artifacts; only the owner can open them until shared.
The three published this session were read back on 2026-12-13 and match
their committed sources line for line.

| Page | Source | Artifact | Version |
|------|--------|----------|---------|
| Program Space | `pages/program-space/index.html` (master) | https://claude.ai/artifact/UC3sURCwrHWpcPSdLRocaL | 1 (`1795896566-e8ce`) |
| Steering Through Fog | `pages/steering-through-fog/index.html` (master) | https://claude.ai/artifact/LtZzHvjxjv2LvjgLW5BqvK | 1 (`1795902408-d215`) |
| Seeding the Vector | `pages/seeding-the-vector/index.html` (master) | https://claude.ai/artifact/8NZGsmGqq9SnUVKn2QhuPj | 2 (`1797123730-95c4`) |
| Last Seen | `pages/last-seen/index.html` (branch `hypothesis/rts-fog-of-war`) | https://claude.ai/artifact/WZW9nLPEX1EqMSnSGqxfWB | 2 (`1797123730-eaed`) |
| Many Ways There | `pages/many-ways-there/index.html` (master) | https://claude.ai/artifact/3p2cFDqgE6dKNEbVMzXYAo | 1 (`1797123713-3127`) |

Each page exposes a `window.__*` hook (`__ps`, `__sf`, `__sv`, `__ls`,
`__mw`) for replay checks. To publish, copy the page into this session's
scratchpad first: the publisher only attaches files from the session's own
folders.
