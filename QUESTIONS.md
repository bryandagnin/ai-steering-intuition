# Open Questions: ai-steering-intuition

> Append new questions; delete answered ones (the answer becomes an ADR in
> `decisions/` or lands in `STATE.md`). A hypothesis branch may be opened to
> attack a single question.

- [ ] 2026-11-29 Who are the pages for? Left open by the owner (steering A2);
      revisit once a few variations exist.
- [ ] 2026-11-29 Is there a time box? The owner first called the island
      "short-lived", then chose open-ended iteration (A3).
- [ ] 2026-11-29 Where does the work end up (A4)? Partly answered: a public
      GitHub repo (A16, A17) under MIT, CC0 or the Unlicense (A18). Still
      open: host the pages as GitHub Pages, as claude.ai artifacts, or both?
      Does the owner confirm the "nothing private in pages" constraint
      drafted into `spec/RATIONALE.md`?
- [ ] 2026-11-29 Does Seeding the Vector capture A8? Still open: is a
      hand-written next-step rule acceptable, or should the sequence
      behaviour be learned too, as A8 claims it is in real models?
      (2026-12-13: A10 said the prompt part didn't land; v2, ADR 0005,
      answers with a map of where every seed goes. Does it?)
- [ ] 2026-11-29 Should phase 3 connect back to phases 1 and 2, showing the
      cloud and the fog as the same trained geometry seen from the user's
      side?
- [ ] 2026-11-29 What happens to the RTS branch
      (`hypothesis/rts-fog-of-war`, steer A7)? Merge it as a kept page, fold
      its ideas (stale snapshots, tests as towers) into phase 2, or drop it.
      Either way it ends as an ADR on master. (2026-12-13: v2 answers A9 with
      roads the feature depends on, regressions that travel them, towers,
      context and a minimap; its design is in the branch's commit message
      until that ADR is written. Does v2 read as an RTS, and does the path
      now matter?)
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
- [ ] 2026-12-13 Does Many Ways There (ADR 0006) capture A11? The owner
      offered a 4-D hypervolume, a warped hyperbolic space and a web of
      paths as alternatives; the page combines all three. Is that too much
      at once, or is it the "slightly incomprehensible" the owner meant?
- [ ] 2026-12-13 In Many Ways There, steering always arrives (finding 0005,
      300 of 300). Should it sometimes fail, for example when the target is
      only reachable through hidden requirements, to keep steering from
      looking like a guarantee?
- [ ] 2026-12-18 **Parked (A14):** rebuild Many Ways There as a maze (A13)?
      Corridors, graded endings (best, sub-optimal, common, failed), an
      imperfect "warmer or colder" glimpse at each junction standing for the
      user's intent, and a score at the end. Answers A12's "steering seems
      arbitrary". Resume only when the owner unparks it.
- [ ] 2026-12-18 Should Many Ways There's 4-D sliders stay rotations (A15)?
      They rotate by construction; moving along w would only zoom under the
      page's projection. A "slice" control (show only states near a chosen
      w) is the alternative that reads as moving through the dimension.
- [ ] 2026-12-18 Borrow anything from Anthropic's scaling-agents animation
      (R-005)? Its story is close to Many Ways There and to the parked maze:
      many attempts, most dead ends, then one worked route for the human to
      follow. Candidates are listed in R-005; none adopted.
