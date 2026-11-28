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

## <Group heading — by source, system, or topic>

### R-001 — <Document title>
<Location: URL, path or identifier — enough for a session with no context to
retrieve it. Owner, status and date.> Retrieved <YYYY-MM-DD>, **<fidelity>**.
**Authoritative for:** <the specific questions this source settles>.
**Not authoritative for:** <only when a misreading has been made or is likely:
what the source does not say, and what the nearest text actually says.>
**Cited by:** <findings, ADRs, steering entries>.
