# Steering: ai-steering-intuition

> **Owner-steering log.** This records the judgement the owner brings to the
> thread (rulings, steers and working instructions) as **intent plus
> context**, grouped by theme. It is not the rationale (`RATIONALE.md`,
> user-owned) and not the decisions (`decisions/`). It is where a session finds
> out *what the owner meant* before it writes an ADR, or when an ADR leaves the
> reasoning thin. What counts as a steer: `AGENTS.md`, "Recording owner
> steering".

## Rules

- **Thematic, then dated.** Entries sit under their theme, oldest first, with a
  stable ID (`A1`, `A2`, … per theme) so ADRs and workings can cite them.
- **Append-only.** Never rewrite or delete an entry. When the owner changes
  course, add a new entry, and mark the old one *Superseded by* the new ID
  (that status edit is the only change allowed to an old entry). Superseding is
  the owner's act, never an agent's.
- **Intent, not transcript.** Write a sentence or two saying what the owner
  meant and what it answered. Quote word for word only where the wording
  itself carries weight. Most quotes live in the ADR or workings cited.
- **In English, original wording kept.** Write every entry in English. When a
  steer was given in another language, keep each quoted phrase in the original
  and put an English translation beside it: *"original"* ("translation"). The
  original is the evidence and the translation is the agent's reading; keeping
  both lets a later session re-check the reading instead of inheriting a
  mistranslation.
- **At the owner's scope.** An entry covers what the owner addressed — no more,
  no less. Mark the agent's own reading `[inference]`.
- **Status** is one of:
  - **Ruling:** settled; when it answers a question, the ADR cites it;
  - **Steer:** binding on direction, open on detail;
  - **Instruction:** how agents work on *this* island, beyond the generic
    `AGENTS.md`;
  - **Open:** raised by the owner, not yet answered;
  - **Superseded.**
- **A steer in tension with `RATIONALE.md` or `ACCEPTANCE.md`** is edited into
  that file to remove the tension, and the owner is told in the same turn. The
  entry's *Recorded:* line names the edit.
- **One commit per entry**, authored by the owner (`AGENTS.md`, "Commit
  identity").
- **Regulation overrides steering.** Check every entry against the binding
  text of the regulations the thread falls under before recording it (`AGENTS.md`,
  "Regulation overrides owner steering"). If it conflicts — or holds only
  under a contested reading — say so in the entry, and do not act on it.

---

## A. Thread scope and how we work

**A1 · 2026-11-29 · Steer: the thread is about steering AI; Program Space is its first picture.**
- *Intent:* the owner spun the Program Space page off into an island "for
  persistence and version control" and named it `ai-steering-intuition`.
  [inference] The name sets the scope: the intuition of steering AI, which
  Program Space is one expression of, not the limit of.
- *Context:* the agent offered `program-space` (recommended) and
  `ai-coding-intuition`; the owner proposed a new name, hedged as
  "something like". The owner's first request called the island
  "short-lived"; see A3.
- *Recorded:* `README.md`, `spec/RATIONALE.md` Goal.

**A2 · 2026-11-29 · Steer: no audience yet; the pages are the owner's own perspective.**
- *Intent:* asked who the page is for, the owner said they honestly don't know
  and want to see where it goes; it is, or will become, their own
  perspective and intuition. Do not shape pages for a particular audience yet.
- *Context:* the agent offered colleagues or a talk (recommended), just the
  owner, or the public. The owner chose none of them.
- *Recorded:* `spec/RATIONALE.md` constraints (perspective framing, no
  audience polish); `QUESTIONS.md`.

**A3 · 2026-11-29 · Steer: done is open-ended; many variations, iteration.**
- *Intent:* the thread has no fixed endpoint. It explores many variations of
  the picture and iterates on them until the owner calls it finished.
- *Context:* chosen over the agent's recommendation (polish plus one
  weak-tests scene) and over polish-only. It loosens the owner's opening
  "short-lived"; [inference] that word may have described the island's weight
  rather than its duration. Not resolved; see `QUESTIONS.md`.
- *Recorded:* `spec/ACCEPTANCE.md` Definition of done (owner declares done;
  every variation kept as a page or dropped with an ADR).

**A4 · 2026-11-29 · Open: perhaps publish it as a public GitHub repo.**
- *Intent:* unsure where the lasting notes should go; perhaps publish the work
  as a GitHub repo for anyone curious. Hedged ("perhaps").
- *Context:* the agent offered the ai-grounding wiki (recommended) or nothing
  beyond the published artifact. The owner chose neither.
- *Recorded:* `spec/ACCEPTANCE.md` Distillation (tentative target, owner
  review before anything goes public). The `spec/RATIONALE.md` constraint
  that pages hold nothing private is the agent's construction to keep this
  option open [inference]; the owner has not confirmed it.

**A5 · 2026-11-29 · Steer: phase 2 shows the path, the steering and the unknown landscape.**
- *Intent:* Program Space v1 is excellent but shows only the final end state.
  Phase 2 should show directionality, the iteration steps, the user steering
  and interjecting along the way, and the uncertainty of the loss landscape
  itself: at the start nobody knows what they don't know.
- *Context:* given right after v1 and the island scaffold. It answers
  "Which variation next?" in `QUESTIONS.md` with something none of the
  agent's candidates covered; [inference] the weak-tests candidate overlaps
  only its unknown-landscape part.
- *Recorded:* answers the `QUESTIONS.md` entry; how phase 2 is built goes in
  an ADR.

**A6 · 2026-11-29 · Instruction: persist every artifact in the island repo.**
- *Intent:* every artifact the thread makes, published pages included, has
  its source committed here, not only on claude.ai. [inference] This covers
  later artifacts too, and settles the open question on ADR 0002 (page
  sources live in the island) in its favour.
- *Context:* given after phase 2 was published and committed. Both pages were
  already in `pages/`; the instruction makes the practice binding.
- *Recorded:* answers the ADR 0002 entry in `QUESTIONS.md`.

**A7 · 2026-11-29 · Steer: build an RTS-style fog-of-war variant on a branch, for now.**
- *Intent:* a variant drawn like a real-time strategy game, on a 3D elevation
  map like the earlier pages. Its fog of war hides the goal and the landscape,
  and also re-hides past movement once you leave it: changed files and CI
  builds are snapshots of when you last saw them, and can go stale. Unit tests
  are watch towers that keep an eye on places you have moved on from. Build it
  as a branch or fork "for now".
- *Context:* the idea came from a different session, which this island has no
  record of; this entry is the owner's summary of it. "For now" and "perhaps"
  hedge it. [inference] The branch is a hypothesis branch in `AGENTS.md`
  terms: it ends distilled into an ADR on master, or deleted.
- *Recorded:* branch `hypothesis/rts-fog-of-war`.

**A8 · 2026-11-29 · Steer: phase 3 is the real intuition: we seed a vector that training made fall the right way.**
- *Intent:* the owner's own model of what an AI is doing, to be built as
  phase 3:
  - An embedding model places words as vectors compared by cosine
    similarity. Untrained, the vectors are random. After training, "serval"
    is closer to "cat" than to "dog", and "mammal" is close to both. The
    clustering emerges because training selected for it.
  - Text and coding models are similar. They work because training selected
    for models whose vectors happen to fall in the right direction, given an
    initial prompt and the ongoing context.
  - So we don't so much talk to the AI or give it instructions. We seed the
    vector that will happen to produce a desirable result.
  - A text model is like an embedding model, but with many vectors in
    sequence instead of one final vector.
- *Context:* given with A6 and A7; the owner calls phase 3 "where a real
  intuition is", and framed the model as "in my mind". [inference] It sharpens
  `spec/RATIONALE.md`'s Goal (steering a distribution with words) rather than
  contradicting it, so the spec is not edited.
- *Recorded:* phase 3 design goes in an ADR.

**A9 · 2026-12-13 · Steer: Last Seen should read like a real RTS, and the changes around you should matter by the time you arrive.**
- *Intent:* the owner's reaction to the RTS variant (A7), given as a stream
  of thought, so every point is hedged ("maybe"):
  - make it read more like an actual real-time strategy game;
  - draw never-seen fog as transparent or invisible, not as a visible flat
    plane, which looks strange;
  - it feels "off": teammates' edits rarely cross your path, and when they do
    it doesn't matter by the time you reach the goal;
  - perhaps bumpier ground, perhaps a global uphill slope;
  - perhaps drop the heightmap for real RTS elements, asking: resources?
    enemies? what is the goal? does the path matter by the time we get there?
- *Context:* the first reaction to Last Seen v1, on branch
  `hypothesis/rts-fog-of-war`. [inference] The last question is the core one:
  in v1 the path is irrelevant once the goal is reached, so the fog and the
  stale snapshots carry no cost. The fix is a world where what changed behind
  you, or near your route, changes the outcome.
- *Recorded:* the rework happens on the branch; its design goes in the ADR
  that settles the branch.

**A10 · 2026-12-13 · Steer: the prompt part of Seeding the Vector doesn't say what it is for.**
- *Intent:* the owner is "not too sure what the prompt part is supposed to
  convey", and wonders whether that is a side effect of an over-simplified
  example. The seeded-series section has to make its point legibly.
- *Context:* the first reaction to Seeding the Vector v1 (ADR 0004). The
  training half (serval, cat, dog, mammal) drew no comment. [inference] In v1
  the seed's effect is only visible as a word list that changes with the
  chips; nothing shows *why* a different seed gives a different series, or
  what makes one series "desirable".
- *Recorded:* answers part of the Seeding the Vector entry in `QUESTIONS.md`;
  the rework goes in an ADR.

**A11 · 2026-12-13 · Steer: try something slightly incomprehensible: a 4D or warped space, with a web of possible paths.**
- *Intent:* the owner would like a page that "looks slightly
  incomprehensible": maybe a 4D hypervolume instead of 3D, with rotation
  through the dimensions; or maybe a warped hyperbolic space that shifts
  around as you move, steer or hit barriers. It might also be good to have
  more of a "web" structure, many different possible paths. Hedged
  throughout ("not sure really", a closing question mark).
- *Context:* given alongside A9 and A10. [inference] The pull is away from
  the earlier pages' legible 3D landscapes, toward a picture that admits the
  real space is too high-dimensional to see, and away from a single path
  toward branching ones.
- *Recorded:* a new page; its design goes in an ADR.

**A12 · 2026-12-15 · Steer: Many Ways There is liked; too spinny, and steering feels arbitrary.**
- *Intent:* the owner likes Many Ways There. Two reservations:
  - the rotation through the dimensions feels "a bit too spinny"; the owner
    asked whether that is a normal side effect of 4-D or was added;
  - selecting a steer is liked, but "it seems a bit arbitrary – there's no
    reason to go in any particular direction". The owner wonders whether
    that is just a limitation of the analogy.
- *Context:* the first reaction to Many Ways There v1 (ADR 0006).
  [inference] On the spin: it was added (auto-spin on by default, sped up
  before publishing); a 4-D projection needs no motion to exist, only to be
  explored. On steering: the states carry no meaning the user can read, so
  there is nothing to steer by except knowing which end is the meant one.
  In real work the user steers by judging partial results against an intent
  the model lacks.
- *Recorded:* answered in the session's reply; the change goes in an ADR.

**A13 · 2026-12-15 · Steer: it is a bit like navigating a maze, with a few valid paths and some sub-optimal endings.**
- *Intent:* another idea the owner thinks "we might be able to
  incorporate": the experience resembles a maze, but with a few valid paths
  instead of one, and some endings that are sub-optimal rather than wrong.
- *Context:* given with A12, as a possible answer to the arbitrary-steering
  reservation [inference]. Hedged ("might"). Many Ways There already has
  three passing ends; [inference] "sub-optimal endings" widens that from
  "valid but not meant" to a gradient of worse-but-acceptable outcomes.
- *Recorded:* how it is incorporated goes in an ADR once the owner has
  chosen.

**A14 · 2026-12-18 · Steer: put the maze idea on hold; record it only.**
- *Intent:* the owner put the maze proposal (A13, as the agent detailed it in
  reply to A12) "on hold for now (just record in the island)".
- *Context:* the agent's proposal: walls so the walk follows corridors;
  endings graded best, sub-optimal, common and failed; at each junction the
  user gets an imperfect "warmer or colder" glimpse of each corridor, which
  stands for the user's intent that the model lacks; a score at the end. It
  answers A12's "steering seems arbitrary".
- *Recorded:* in `QUESTIONS.md` as parked; no page change.

**A15 · 2026-12-18 · Steer: the 4-D sliders look like rotation, not movement.**
- *Intent:* clarifies A12's "too spinny". The owner did not mean the
  auto-spin but that each slider (e.g. XW) "seemed to cause rotation rather
  than linear translation". "If that's genuinely what moving through the
  dimension looks like then leave it as is", but the spin seemed added on
  top.
- *Context:* the sliders are rotation angles in the x·w, y·w and z·w planes
  (ADR 0006), so they rotate by construction. [inference] Moving along w
  under the page's perspective projection would only scale the picture about
  its centre, like a zoom; the strange look of 4-D pictures comes from
  rotations that swap an axis with w.
- *Recorded:* answered in the session's reply; no page change yet.

**A16 · 2026-12-18 · Steer: push the thread to a new GitHub repository.**
- *Intent:* "Let's just push this up to GitHub. New repo."
- *Context:* partly answers A4 (where the work ends up). Visibility and
  licence were not stated. [inference] `spec/RATIONALE.md` already keeps
  pages free of anything private so that they could be made public.
- *Recorded:* the repository and its visibility go in `STATE.md` once it
  exists.

**A17 · 2026-12-18 · Steer: make the GitHub repository public.**
- *Intent:* "Harmless. Push as public." The owner chose a public
  repository after being told that the owner's commit email and two local
  paths in `REFERENCES.md` (R-001, R-003) would become public, and that
  visibility can be flipped later.
- *Context:* settles the visibility part of A4 and A16; licence still open.
- *Recorded:* the repository goes in `STATE.md` once it exists.

**A18 · 2026-12-18 · Steer: add an explicit permissive licence, as in the owner's other repo.**
- *Intent:* "we should probably add an explicit permissive license. Check
  "H:\dev\by_ai\optrolley-autoroute"."
- *Context:* that repo offers MIT, CC0 or the Unlicense at the user's
  choice, with a README section saying so. The island went public under A17
  with no licence, which left it all rights reserved.
- *Recorded:* the same three licence files and README section; answers the
  licence part of A4.
