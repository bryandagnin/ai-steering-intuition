# Open Questions: ai-steering-intuition

> Append new questions; delete answered ones (the answer becomes an ADR in
> `decisions/` or lands in `STATE.md`). A hypothesis branch may be opened to
> attack a single question.

- [ ] 2026-11-29 Who are the pages for? Left open by the owner (steering A2);
      revisit once a few variations exist.
- [ ] 2026-11-29 Is there a time box? The owner first called the island
      "short-lived", then chose open-ended iteration (A3).
- [ ] 2026-11-29 Where does the work end up (A4)? If it is a public GitHub
      repo: under what licence, and hosted as GitHub Pages, as claude.ai
      artifacts, or both? Does the owner confirm the "nothing private in
      pages" constraint drafted into `spec/RATIONALE.md`?
- [ ] 2026-11-29 Does Seeding the Vector (ADR 0004) capture A8? In
      particular: is a hand-written next-step rule acceptable, or should the
      sequence behaviour be learned too, as A8 claims it is in real models?
- [ ] 2026-11-29 Should phase 3 connect back to phases 1 and 2, showing the
      cloud and the fog as the same trained geometry seen from the user's
      side?
- [ ] 2026-11-29 What happens to the RTS branch
      (`hypothesis/rts-fog-of-war`, steer A7)? Merge it as a kept page, fold
      its ideas (stale snapshots, tests as towers) into phase 2, or drop it.
      Either way it ends as an ADR on master.
- [ ] 2026-11-29 Do the phase-2 mappings in ADR 0003 match the owner's
      intuition? In particular: a steer as lasting added context, and
      unknown unknowns as a wall that only shipping reveals.
- [ ] 2026-11-29 Should phase 2 model the user's own uncertainty: a fuzzy
      target that sharpens as they see outputs, or moves as they learn what
      they want? ADR 0003 leaves it out.
- [ ] 2026-11-29 Which variation after phase 2 (A5 answered the first ask)?
      Remaining candidates the agent proposed; the owner has chosen none:
      - **Weak tests:** the tests' basin is offset from what you meant, so the
        agent loop passes and is still wrong (R-003). Phase 2's hidden wall
        covers part of this.
      - **Hallucinated APIs:** cloud mass that falls outside the region of
        programs that can exist at all.
      - **Several valid basins:** the model picks one; taste and review decide
        between them.
      - **Context rot:** a very long or noisy context widens or drifts the
        cloud instead of narrowing it.
      - **Other views:** a 2-D slice through the cube, or a light theme.
