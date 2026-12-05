---
name: write-adr
description: Write or update an architecture decision record (ADR) in docs/decisions using adr-template.md. Use when a change picks one technical approach over others, or replaces an earlier decision.
---

# Write an ADR

Record one decision in `docs/decisions/NNNN-short-slug.md`.
Use the next unused number. Copy [adr-template.md](adr-template.md).
Apply [writing-clearly-and-concisely](../writing-clearly-and-concisely/SKILL.md).

## Every claim needs a source

- Put the link right after the claim it supports: `Hermes starts fast ([Hermes](url)).`
- Link only what you opened and read: pinned docs, a code permalink, an issue, or a measurement.
- No source, no claim. Cut it rather than state it unsupported.
- Use at most three sources. Pick the primary ones; skip lists of loosely related links.
- `Sources` repeats only links already cited above.

## Keep it thin

- One or two short sentences per bullet.
- Omit a bullet that does not apply. Never pad one.
- `Context` states the forcing problem, not background.
- `Rejected` names real alternatives you weighed, with the reason each lost.
- `Risk` says what could break and how you would notice.

## Superseding

- Add `Supersedes: [NNNN](./NNNN-slug.md)` to the new ADR.
- Add the one-line `Superseded by` note to the top of the old ADR. Leave the rest of it as history.
