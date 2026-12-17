# Reference register: ai-steering-intuition

The register of **every source outside this island** that the thread has
consulted or relies on. Findings carry the facts; this file says where they came
from, how faithfully they were retrieved, and what each source can and cannot
settle.

**Rules** (see `AGENTS.md`):
- Every external source that a finding, steer or `STATE.md` relies on gets an
  entry in the session it is consulted, including sources identified but not
  yet read (fidelity says so).
- IDs (`R-NNN`) are stable. Cite them from findings, ADRs and steering. Never
  renumber or delete; mark an entry *moved* or *superseded* instead.
- **Fidelity** records how the content reached us:
  - `verbatim`: raw text or file
  - `near-verbatim`: a markdown conversion of the page
  - `summary`: a model summary with quoted fragments; re-read before quoting
    it as authority
  - `not read`
- Each entry says what the source is **authoritative for** and, where a
  misreading is likely, what it is **not** authoritative for. Where a source's
  status matters (decided vs working draft vs cancelled), state it.
- A re-read is added to the entry with its date and fidelity, never written over
  the first retrieval.
- Name every regulation the thread's work falls under, with its binding text,
  so the "Regulation overrides owner steering" check in `AGENTS.md` has a text
  to run against.

---

## Thread-island conventions

### R-001 — thread-island skill and template
`H:\dev\by_ai\ai-skills`, branch `feature/addon/thread-island`, commit
`1ccb6c3` (2026-10-15), path
`addons/thread-island/.rulesync/skills/thread-island/`. Retrieved 2026-11-29,
**verbatim** (`git show`). **Authoritative for:** how this island was
scaffolded and the conventions in `AGENTS.md`. **Cited by:** scaffold commit,
ADR 0002.

## Publishing platform

### R-002 — claude.ai Artifact page contract and design guidance · *superseded by R-004 for the page contract*
Returned by the Artifact tool's `quickstart` action in the session of
2026-11-29; not stored in the island. Retrieved 2026-11-29, **verbatim**
in-session but not kept: re-run `quickstart` to re-read it.
**Authoritative for:** what a published page could do that day: the CDN
allowlist enforced by CSP, the HTML skeleton added at publish, the theme and
safe-area rules. **Not authoritative for:** later versions of the platform.
**Cited by:** `spec/RATIONALE.md` constraints.

### R-004 — claude.ai artifacts server guide, `pages` topic
Returned by the claude-artifacts MCP server's `guide` tool (topic `pages`) in
the session of 2026-12-13; not stored in the island. Retrieved 2026-12-13,
**verbatim** in-session but not kept: call `guide` with topic `pages` to
re-read it. **Authoritative for:** the page contract that day: a page is one
complete HTML document starting `<!DOCTYPE html>`, carries a
`<meta name="claude:search">` description, publishes from files on disk with
`publish_files` (only files the session may read), and small changes go
through `edit_version`. Republishing a page first published under R-002
nested it inside a legacy base wrapper, removed by hand with
`edit_version`. **Not authoritative for:** later versions of the platform.
**Cited by:** `STATE.md`; commit "Make published pages full HTML documents".

## Related research

### R-003 — AI test avoidance
`H:\dev\by_ai\ai-grounding\wiki\research\security\ai-test-avoidance.md`.
Identified 2026-11-29, **not read**. **Authoritative for:** the owner's earlier
research on agents gaming tests; relevant to the weak-tests variation.
**Cited by:** `QUESTIONS.md`.

## Inspiration

### R-005 — Anthropic, "Evidence from scaling agents at Anthropic", hero animation
https://www.anthropic.com/institute/scaling-agents (dated 2026-12-15).
Studied 2026-12-18 by a side session at the owner's request (steering
given in chat, not recorded as a steer): page fetched with a plain request,
animation watched in the built-in browser by scrolling (its autoplay stalled
in a hidden pane), network requests and one script chunk read. **Fidelity:**
summary; re-read before quoting.
What it is: a scroll-driven WebGL intro of seven beats over a fogged grey 3-D
mountain. A lone researcher walks a path; then one agent helps; then a team
of agents spreads inside a dashed "scope" circle; their many attempts end in
dead ends (×) or worked routes (✓); the scene reduces to the one worked route
the researcher follows; finally many researchers each direct their own
scoped team. Near-monochrome with one orange-red accent for agents and
routes, and a legend that lists only symbols already shown. Build: the routes
are 177 hand-authored polylines in a `routes.json`, each with a story-time
window; scroll maps piecewise-linearly to a story-time of 0 to 8; pre-rendered
stills replace WebGL on software renderers. **Authoritative for:** how that
page looked and was built that day. **Not authoritative for:** how agent
teams actually behave; the paths are authored, not simulated.
Ideas the side session drew for this thread (not adopted): a scroll-driven,
named-beat timeline for Steering Through Fog; × and ✓ marks and a collapse to
the worked route in Many Ways There; a legend that grows as symbols appear,
and scope drawn as a dashed boundary, in Program Space.
**Cited by:** `QUESTIONS.md`.

## Regulation

No regulation has been identified that this thread's work falls under. Pages
load fonts (IBM Plex Sans, IBM Plex Mono, Sora) from Google Fonts. Their
licences have not been checked. The repository is public since 2026-12-18
(A17), but the fonts are fetched at view time and not redistributed, so the
README only notes that they keep their own licences.
