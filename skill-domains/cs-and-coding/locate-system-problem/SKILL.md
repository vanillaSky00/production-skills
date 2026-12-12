---
name: locate-system-problem
description: Entry point for a bug report or incident symptom in a repository-backed system. Trace the symptom to the responsible logic with evidence, decide whether a shallow diagnosis is enough or a deep investigation is needed, and draft a GitHub issue in the format of the write-issue skill. Do not use when the request is only to implement an already-known fix.
---

# Locate a system problem

Turn an incomplete incident report into an evidence-backed diagnosis and a draft
issue. The maintainer only needs to supply the observed symptom and any clues
they already have: a run ID, log line, timestamp, service name, or issue URL.
Derive commands, paths, and competing hypotheses from the repository.

Every diagnosis ends in the same deliverable: an issue draft written with the
[write-issue](../write-issue/SKILL.md) skill. Do not write `BUG-NNN` records or
investigation files into the repository.

## Steps

1. **Style.** Load
   [writing-clearly-and-concisely](../writing-clearly-and-concisely/SKILL.md)
   and apply it to the issue and the final report.
2. **Locate (shallow).** Follow [Locate the cause](#locate-the-cause) below.
3. **Decide depth.** Apply the [depth gate](#depth-gate) to what step 2
   proved. Decide from the evidence, not from how serious the impact is.
4. **Investigate, if deep.** Follow
   [deep-investigation.md](deep-investigation.md), starting from the step 2
   findings.
5. **Draft the issue.** Follow the [write-issue](../write-issue/SKILL.md) skill and write
   `ISSUE.md`. Shallow and deep diagnoses use the same issue format; a deep one
   adds the Mermaid causal flowchart the write-issue skill requires for multi-step
   causes.
6. **Draft a PR, only if asked.** If the maintainer asked for a fix and it was
   implemented, draft the PR with [write-pr](../write-pr/SKILL.md) and link the
   issue. Otherwise do not implement a fix.
7. **Report** in the [format below](#output).

## Locate the cause

### Find the service and its rules

Identify the service named by the maintainer or implicated by the clue. Read
that service's agent instructions, deployment configuration, runtime entrypoints,
tests, operational docs, and recent relevant diffs. Preserve unrelated or
pre-existing worktree changes.

### Diagnose from the boundary inward

First establish which process or resource exhibits the symptom. For resource
incidents, collect per-process or per-container evidence before attributing host
CPU, memory, disk, network, or cost to application logic. Then trace that
process through its entrypoint, configuration, persisted state, and user code.

Prefer evidence already available in the repository and read-only runtime
probes. Check version history when it can identify when suspect behavior was
introduced. Compare current worktree code with the checked-in baseline so an
ongoing maintainer change is not mistaken for an established production cause.

Keep these categories explicit:

- **Observed:** supplied by the maintainer or measured directly.
- **Proven:** a code/configuration path and evidence establish the causal link.
- **Hypothesis:** plausible but missing a required measurement.
- **Unrun probe:** an exact command or test that would confirm or reject a
  hypothesis.

Do not turn correlation, a suspicious diff, or an unrun command into a claimed
root cause. If live access is unavailable, locate the narrowest suspect logic,
state the remaining evidentiary gap, and provide probes that discriminate among
the remaining causes.

### What the diagnosis must establish

Collect these for the issue draft:

- the affected process, host role, environment, version, and observed impact;
- the smallest responsible code or configuration path, cited by `file:line` at
  a pinned commit or tag;
- competing causes checked and why they were rejected or remain open;
- a minimal, copy-pasteable reproduction and a control that changes one
  variable;
- expected versus actual behavior, with errors and measured values quoted
  verbatim.

Keep raw command output in a scratch directory outside the repository and quote
only what the issue needs. Do not invent measurements, claim an unverified fix,
or mutate production.

## Depth gate

The bug is **shallow** when the findings show all of these:

- One code or configuration path, cited by `file:line`, is **Proven** to cause
  the symptom.
- The reproduction triggers the original failure, not only its outcome.
- No edge on the causal path is still a **Hypothesis** or an **Unrun probe**.
- The cause and the failure that the maintainer saw are in the same component.

The bug is **deep** when the findings show any of these:

- A causal edge is still a **Hypothesis** or an **Unrun probe**.
- The trigger is transient, intermittent, timing-dependent, or not reproduced.
- The component that reported the error is not the one that started it, or
  the failure crosses a process or service boundary.
- Two causes act together: one starts the failure and another makes a
  recoverable failure terminal.
- An upstream library is implicated and its installed behavior is unverified.

When the findings meet neither list cleanly, treat the bug as deep.

Examples:

- **Shallow:** a website crawl fails on a dead image host. Every causal edge is
  Proven with `file:line`, each competing cause is rejected, and the same
  partition fails the same way on every run.
- **Deep:** a transient code-location error fails an asset backfill. The
  malformed gRPC response did not reproduce, and an unset daemon guard turned
  that transient error into a failed backfill. See
  [examples/deep-investigation-eg1.md](examples/deep-investigation-eg1.md).

## Output

Write the issue to `ISSUE.md` (and the PR, if drafted), then end with this
report:

```markdown
- **Issue:** <issue title> ([draft](ISSUE.md))
- **Depth:** Shallow | Deep — <the gate condition that decided it>
- **Cause:** <proven cause with file:line>, or <the question still open>
- **Open:** <hypotheses and unrun probes>, or None
- **Next:** <cheapest next probe>, or <fix to consider>
- **PR:** <PR title>, or Not requested
```

Keep each line to one or two sentences. Put detail in the issue and link to
it. Publish the issue or PR only when the maintainer asks.
