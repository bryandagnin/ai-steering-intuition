# Thread Island Conventions

This repo is a **thread island**: the durable state of one long-running work
thread. It contains state *about* the work; the work's artifacts live in their
own repos (pointers in `STATE.md`) and the documents it reasons against live
wherever they already live (pointers in `REFERENCES.md`).

## Session contract

1. **Bootstrap** (every session): read `README.md`, this file,
   `spec/RATIONALE.md`, `spec/ACCEPTANCE.md`, `spec/STEERING.md` and `STATE.md`
   **in full**. Together they say what the thread is, why, what done means,
   what the owner has said, and where it stands. Each is kept short enough to
   read whole; if one stops being so, raise it with the owner rather than
   skimming it. Do not read `decisions/`, `findings/` or `QUESTIONS.md` in full
   unless the task requires it — scan filenames/titles instead, then read the
   findings the task actually touches. If a **provenance finding** exists (one
   recording where the findings came from and how much weight each class of them
   can carry), read it before relying on any other finding — it governs their
   weight.
2. **During the session**: record each steer in `spec/STEERING.md` in the turn
   it arrives (see "Recording owner steering"), and register each external
   source in `REFERENCES.md` in the session it is consulted.
3. **Before the session ends**: check that every steer from this session has
   its entry and every source consulted is registered, rewrite `STATE.md`
   (never append), then commit and push (see "Commit identity").

## Concurrent sessions

If another session may be working this island at the same time (e.g. two agents
cooperating — one with network access, one with code access — handing work back
and forth), do not work in a shared checkout. Take your own worktree on a
working branch and cooperate through `master`:

1. **Consume** the peer's work by merging `master` into your branch before you
   start, and again before you rewrite `STATE.md`.
2. **Publish** with a fast-forward-only `git push . HEAD:master` — **never
   force**. A rejection means the peer advanced `master`: merge it in, resolve,
   push again. (The push is an atomic compare-and-swap, so this is race-free.)
3. A `STATE.md` **conflict on that merge is expected — it is the safety net.**
   Two wholesale rewrites always collide; merge both sessions' movement by hand,
   never discard the peer's version.
4. Keep the parallel workstreams on **separate hot files**
   (`subthreads/<name>/STATE.md`) so these merges stay clean and only the shared
   files ever need hand-resolution. `QUESTIONS.md` is the handoff bus — edit it
   with targeted appends/prunes, never a wholesale rewrite.

## Commit identity

The owner is the **committer** of every commit and the agent is the **author**
(`--author="<agent> <email>"`), so git keeps who did the work apart from who
answers for it. On the owner's machine the committer comes from their git
config; anywhere else, set it to the owner explicitly.

- **A steer gets its own commit, authored by the owner**, with the agent as a
  `Co-Authored-By` trailer: the judgement is the owner's, the wording the
  agent's. The commit holds the steering entry and any `spec/` edit the steer
  requires, and nothing else; work the steer leads to goes in later commits.
  `git log --author=<owner> -- spec/STEERING.md` then lists exactly the
  owner's steers.
- **Where the session cannot push** (no credentials, by design or not), commit
  and tell the owner the commits are ready. "Commit and push" means that there.

## File ownership and update rules

| File(s) | Class | Rule |
|---------|-------|------|
| `spec/RATIONALE.md`, `spec/ACCEPTANCE.md` | user-owned spec | **Read in full every session. Never edit on your own initiative.** The owner edits them or instructs an edit, and a steer in tension with either is such an instruction (see "Recording owner steering"). |
| `spec/STEERING.md` | owner-steering log | Thematic, append-only. An entry, in its own commit, in the turn a steer arrives. Never rewrite an old entry; supersede it with a new one and mark the old one's status. Rules at the top of the file. |
| `AGENTS.md` | generic | The same in every island: how to work *in a thread island*, not in this one. Do not edit it here. Working method for this thread is steering (status *Instruction*); a change to the conventions themselves goes to the thread-island template. |
| `README.md` | stable | One-line summary and pointers. Edit rarely, on instruction. |
| `REFERENCES.md` | register | **The reference register.** Every external source that a finding, steer or `STATE.md` relies on gets an entry *in the same session it is consulted*, including sources identified but not yet read. Entries have a stable `R-NNN` ID (never renumbered or deleted; mark *moved* or *superseded*), the location or identifier, the retrieval date, the **fidelity** (verbatim / near-verbatim / summary / not read), what the source is authoritative for (and not), and what cites it. Findings, ADRs and steering cite sources by `R-NNN`. The register holds pointers, not the findings themselves (those go to `findings/`), and never current position, which goes to `STATE.md`. Rules at the top of the file. |
| `STATE.md` | hot | Rewrite wholesale each session: **current direction only** — position, next actions, what is blocked. No history (git is the history), and **never established facts**; those go to `findings/` so a wholesale rewrite cannot lose them. |
| `findings/NNNN-slug.md` | stable, append-only | One document per topic, recording **established fact**: quotation from a primary source, or a measurement taken against a repo, with the source named at the point of use. Header states scope and what within it is *not* fixed. Correct an entry in place when a source is re-read and found to say otherwise — recording the correction, never silently. Supersede with a new number when a document is wholly overtaken. |
| `QUESTIONS.md` | append + prune | Add open questions; delete them when answered (the answer becomes an ADR or lands in `STATE.md`). |
| `decisions/NNNN-slug.md` | append-only | One ADR per substantive choice, next sequence number, format per `decisions/0000-adr-template.md`. Never edit past ADRs except to change `Status` (e.g. to Superseded). |
| `subthreads/<name>/STATE.md` | hot | Same rules as root `STATE.md`. First line restates the root goal. |

**Facts vs direction.** The split between `findings/` and `STATE.md` is the one to
hold: `STATE.md` says *where we are and what to do next* and is disposable;
`findings/` says *what is true* and is not. If a session finds itself writing a
verbatim quotation or a measured count into `STATE.md`, that belongs in
`findings/`. If it finds itself writing "we should" or "next" into `findings/`,
that belongs in `STATE.md`.

## Structure rules

- **Established fact → `findings/NNNN-slug.md`.** Numbered for stable citation.
  These outlive every `STATE.md` rewrite; cite them by number from anywhere.
- **Sub-problem → directory** (`subthreads/<name>/`). Durable parallel
  workstreams live on this branch, always current.
- **Hypothesis → git branch.** Disposable experiments only; a branch ends by
  being distilled into an ADR here and deleted. Never park durable state on a
  branch.
- Keep the hierarchy two levels deep (root + subthreads). No deeper.

## Eliciting decisions from the user

Open questions in `QUESTIONS.md` often need the user's call. By the time one
does, the island usually holds more context than the user does — earlier
sessions built this state, not them. So **lead with background, then ask**:

- Explain the mechanism from first principles, cite the ADRs / `spec/` for what
  was actually built and the threat/problem model, and lay out the realistic
  alternatives with symmetric trade-offs — *before* putting the decision.
- **One question at a time.** Be ready to refine the question itself with the
  user rather than force a premature call.
- Each settled call becomes an ADR in `decisions/`, recording the call and who
  made it; then delete the question. If the owner's answer adds anything beyond
  the options offered, that part is also a steer, and the ADR cites its entry.

This is the island-specific reason to go slower than the global
`ask-if-uncertain` default: here the asker holds the context and the decider
does not, so background is the work, not a preamble to it.

## Recording owner steering

`spec/STEERING.md` records the judgement the owner brings to the thread. It
does two jobs: it anchors every later session to the direction the owner chose,
and it keeps the owner's contribution, the one input to the thread that no
agent can regenerate. Without it, that judgement lives only in a session
transcript, and the next session cannot tell a deliberate owner call from an
agent's own choice. The rules for entries are at the top of that file.

- **What counts as a steer:** judgement the owner *adds*, meaning something
  that was not already on the table. It is a steer when the owner:
  - sets or changes direction, scope, priorities, focus ("look at X,
    especially Y") or constraints;
  - corrects, clarifies or reframes the thread's understanding, including
    ratifying or rejecting a reading the thread was working on;
  - answers a question with something beyond the options offered: a new
    option, a condition, a reason, or a reworking of the question itself;
  - says how *this* thread is to be worked (status *Instruction*).

  **Not a steer:** picking one of the options as offered (the ADR records the
  call and who made it); go-aheads; and commands that carry no judgement
  ("merge that PR", "reply in the review"). When one of these comes with a
  reason, a condition or a hedge, that part is a steer. Preferences that apply
  beyond this thread (e.g. "use `uv` for Python") belong in auto-memory.
- **Persist it as it arrives, as intent plus context.** The *because* is the
  valuable part: it is rationale, and it is what a later session needs to apply
  the steer to a case the owner never saw. Save it in the same turn, under its
  theme: a sentence or two saying what the owner meant and what it answered.
  Record how firm it is, too: a hedge ("probably", "may") or a call made against
  the agent's recommendation. Put the working detail in the sub-thread's
  workings or against the relevant `QUESTIONS.md` entry. Do not keep a
  transcript; quote word for word only for primary sources and where the exact
  wording carries weight. Write entries in English; quote a non-English steer in
  the original with a translation beside it. **Agent-side memory does not
  survive the session**, so anything that has to outlast it goes in the island.
- **Record a steer at the scope the owner gave it.** You may annotate a steer;
  you may not invent one, widen it to cover more than it answered, or narrow an
  inconvenient one. Mark your own reading of it as such (`[inference]`).
  Superseding an entry is the owner's act — when a later session finds a steer
  in tension with the work, raise it in `QUESTIONS.md` rather than marking it
  superseded.
- **A steer is the prompt `spec/` waits for.** When a steer is in tension with
  `spec/RATIONALE.md` or `spec/ACCEPTANCE.md`, edit that file in the same turn
  to remove the tension, tell the owner which lines changed and that their
  steer is why, and name the edit in the entry. Never leave the spec
  contradicting a steer, and never edit it without one.
- **Commit it on its own**, authored by the owner (see "Commit identity").

## Regulation overrides owner steering

**Legal requirements always win.** Check every ruling, steer and instruction
against the binding text of any regulation the thread's work falls under,
before you record it and before you act on it. If it contradicts a legal
requirement, counter it firmly and plainly, in the same turn: name the
provision, quote it, and say the steer cannot stand. Do not soften it, and do not
go looking for a reading that lets it through. Record the entry with the
conflict stated, and do not act on it unless the owner withdraws or reshapes it
so it complies. A steer already on record that is later found to conflict is
raised the same way.

- **Interpretation is unstable ground.** If a steer holds only under one
  reading of the text, treat it as a conflict, not as compliant: state the
  provision, the reading the steer depends on, and that the reading is
  unsettled. Never resolve an ambiguity in the steer's favour. Your reading is
  not legal advice; say so when a call turns on it.
- **Keep the tiers apart.** Binding text (the regulation's articles and annexes,
  and the delegated and implementing acts made under it) cannot be overruled by
  the owner. Non-binding guidance, standards, and internal or customer policy
  can be. Never present the second as if it were the first, or the first as if
  it were the second.
- **Quote from a primary source.** Use the regulation's own text, pinned and
  pointed to from `REFERENCES.md`. Do not rely on memory or a summary. A check
  done against a paraphrase is not a check.

## Scope of spec-first

`spec/` here means: *understand the reasoning before acting on the thread, and
treat the spec as user-owned*. The test-first steps of the spec-first workflow
apply only to code artifacts produced by this thread (scripts, tools) — not to
the prose/research files in this repo.

## Concluding the thread

The thread is done when `spec/ACCEPTANCE.md` says so, which must include
**distillation**: lasting findings and the essence of `decisions/` move to the
org's durable stores; then this island is archived or deleted. Steering that
governs something distilled out as a reusable artifact (a skill, a tool, a
method) travels with that artifact, restated in general terms — it must not stay
behind in this island's `spec/`, or the artifact loses the reasons it is shaped
the way it is.
