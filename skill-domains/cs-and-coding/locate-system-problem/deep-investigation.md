# Deep investigation

Sub-skill of [locate-system-problem](SKILL.md). Use it when the depth gate marks a bug deep. Its result feeds the same issue draft as a shallow diagnosis.

Turn the locate findings into a **causal explanation supported by code, observations, and reproducible tests**. Work from the incident's observable outcome back to the initiating event, then forward through the system to verify every propagation step. A symptom can have multiple independent causes; do not collapse them into one "root cause."

| Path | Main question | Deliverable |
| --- | --- | --- |
| Shallow (locate) | Where is the failure and which logic is implicated? | Issue draft |
| Deep (this file) | Why did it happen, why did it propagate, and how can we prove it? | The same issue draft, with a Mermaid causal flowchart |

## Input and operating rules

Start with the findings from the locate step of `locate-system-problem`, plus any issue URL or clues the maintainer supplied. If you only have a symptom, run the locate step first. Read repository agent instructions, the existing findings, linked evidence, service boundaries, deployed versions, configuration, recent diffs, and existing tests. Distinguish **incident-time deployed code** from the current worktree.

- **Read first, mutate later:** inspect code, logs, metrics, traces, and persisted state using read-only commands. Do not restart services, alter deployments, rerun expensive jobs, cancel queued work, or inject faults into production.
- Run destructive, fault-injection, concurrency, network, or resource-stress experiments **only in an isolated staging/test environment** with explicit authorization. Specify rollback and cleanup.
- Minimize sensitive data in reports; redact credentials, tokens, PII, and internal connection strings.
- Do not write investigation files into the repository. Keep raw evidence in a scratch directory outside it, and quote only what the issue needs.
- Preserve all pre-existing worktree changes. Don't fabricate logs, timings, links, stack traces, test results, or upstream guarantees.

## 1. Establish the incident boundary

Write a compact fact sheet:

| Item | Value |
| --- | --- |
| User-visible failure | Exact symptom and impact |
| First known good state | Timestamp + evidence |
| First known bad state | Timestamp + evidence |
| Impact and blast radius | Runs, records, requests, users, cost |
| Relevant components | Process, service, host, network, storage |
| Environment | Deployment, versions, configs, flags |
| Evidence gaps | Missing logs, metrics, payloads, traces |

Normalize all timestamps to UTC, retain original timezone, and annotate clock uncertainty. Separate **trigger time**, **detection time**, **failure-handling time**, and **terminal-status time**. Preserve exact exception types and request or trace identifiers. Do not infer the triggering component from the component that ultimately reported the error.

## 2. Decompose the incident into causal layers

Create a **layer map** in which each layer has its own question, evidence, hypotheses, and independent repro target. Useful layers vary by system; choose only those relevant:

1. **Trigger / lifecycle:** Why was this operation invoked then (tick, reload, scheduler, retry, TTL, event, user request)?
2. **Boundary / protocol:** What crossed a process/service boundary (RPC method, message type, payload, timeout, compression, auth)?
3. **Execution / resource:** What happened on the sender and receiver (exceptions, threads, memory, CPU, queueing, partial state)?
4. **State / interpretation:** How was failed or missing information represented (unavailable vs deleted, stale vs absent, transient vs permanent)?
5. **Recovery / policy:** What decided retry, fail, cancel, restart, checkpoint, or compensation?
6. **Impact / persistence:** Which durable states or side effects changed and can they be safely recovered?

**Do not infer that a previous layer succeeded because a later layer emitted a message.** For example, an RPC deserialization exception identifies a decoding boundary but not necessarily which party corrupted data.

Produce an incident-specific **Mermaid sequence diagram** to show calls and observed events, with `Note` annotations for unknowns. Produce a **Mermaid flowchart** for the error-handling branch. Use standard Mermaid syntax so diagrams render in GitHub Markdown. Mark unobserved edges `Hypothesis` and observed edges `Observed`; diagrams must not visually promote guesses to facts.

## 3. Build a proof ledger for every causal edge

An end-to-end explanation is only as strong as its weakest causal edge. Maintain this table:

| ID | From → To | Classification | Supporting evidence | Alternative explanation | Discriminating test | Result |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | Trigger → RPC | Observed / Proven / Hypothesis | Log line, stack, code path | Other caller | Trace call site | Unrun |

Definitions:

- **Observed:** directly measured/logged; does not by itself establish why.
- **Proven:** source/configuration and evidence **or a controlled test** establish the specific causal claim; state the scope of that proof.
- **Hypothesis:** consistent with evidence but has at least one plausible alternative.
- **Unrun probe:** exact proposed measurement/test, never presented as a result.
- **Rejected:** contradicted by decisive evidence; explain why that evidence discriminates.

Prefer original evidence artifacts: timestamps, log offsets, full exception chain, trace IDs, process identity, build SHA, and relevant configuration. Keep raw files in the scratch evidence directory. Never treat absence of logs as proof an event did not happen without verifying the logging coverage.

## 4. Generate competing hypotheses, then design discriminating tests

For **each unresolved layer**, create at least two plausible explanations where possible. Rank by explanatory power and observability, **not** by intuition alone.

| Hypothesis | Predicted observation if true | Observation that refutes it | Cheapest safe probe | Status |
| --- | --- | --- | --- | --- |
| H1 | ... | ... | ... | Unrun |

Select a test that **separates hypotheses**, not one that merely reproduces the symptom. Progress from lowest risk and cost to highest:

1. **Static trace:** pinned upstream/local source, call sites, protobuf/schema definitions, flags, and exception handlers.
2. **Retrospective evidence:** correlated logs, traces, metrics, event IDs, persisted records, version/deploy timeline.
3. **Read-only targeted probe:** inspect state, versions, config, snapshot sizes, health, connection statistics.
4. **Isolated unit test:** reproduce the exact branch using fakes or injected failures.
5. **Isolated integration test:** exercise the real client/server protocol and persistence boundary.
6. **Controlled fault injection or load experiment:** single-factor perturbation, bounded concurrency/duration, explicit stop thresholds, cleanup.

For each command/test provide: **where to run**, permissions, production-safety label, prerequisites, expected output for H1 vs H2, artifact path, and interpretation. Never claim that a successful test proves the original trigger if it only proves the recovery path.

## 5. Trace code-level control and data flow

For each layer, locate the exact functions, call chains, and state transitions using pinned code and actual deployment configuration:

```text
entrypoint → caller → boundary → decoder/handler → exception mapping
           → state update → retry/cancel policy → persisted effect
```

Record `file:line` and commit/version where available. Verify implicit assumptions: error caught or propagated? retry budget? backoff? idempotency? partial success? state persistence? missing definitions vs unavailable definitions? lifecycle reloads? concurrency? package compatibility? transport errors vs application payload errors?

If upstream libraries are implicated, use the **exact installed version/tag**; check later versions separately and label any claimed fix as *verified*, *candidate*, or *unknown*. Avoid reasoning from current `main` about historical behavior.

## 6. Reproduce each layer independently and end-to-end

Define **two distinct types of repro**:

- **Mechanism repro:** deterministically forces a single suspected code path (e.g. injected unloadable location) and checks state transitions. It proves behavior under that condition, **not** what originally caused the condition.
- **Original-trigger repro:** produces the initiating failure through real interfaces (e.g. malformed RPC payload, server exception, concurrency race) and identifies the condition that makes it occur.

If practical, add an **end-to-end repro** linking both. Do not make an end-to-end repro a prerequisite for reporting a well-proven recovery bug.

A reproducible test must specify initial state, injected event, expected intermediate states, final state, cleanup, and negative/control cases. Test success paths, real deletion/configuration changes, temporary unavailability, repeated failure, timeout, and recovery when relevant. Assertions should check **durable outcomes**, not only emitted errors.

Provide either executable tests (when authorized) or precise unrun test pseudocode; never mark hypothetical tests as passing. Keep test data synthetic and bounded. Document any flakiness and repetition count.

## 7. Determine causality and decide what remains unknown

Use a finding summary for each layer:

| Layer | Finding | Confidence | Evidence IDs | Missing proof |
| --- | --- | --- | --- | --- |
| Trigger | ... | Proven / Likely / Unknown | E1 | ... |

Then explicitly answer:

- What is the **initiating failure**? Is its root cause verified?
- What is the **amplification mechanism** (where recoverable became terminal)?
- Which behavior belongs to **application code**, **configuration/deployment**, **upstream dependency**, or **infrastructure**? A trigger and an amplification mechanism may have different owners.
- Which protections would limit blast radius **without pretending to solve the trigger**?
- Which experiments remain necessary before claiming the original root cause?

**Stop** when each causal edge is proven or explicitly marked unknown with the cheapest next discriminating probe. Stop experimenting if tests threaten real data, produce uncontrolled resource usage, or no longer distinguish competing causes. A bounded, honest partial conclusion is better than speculative certainty.

## 8. Hand the result to the issue draft

Do not write a separate investigation report. Draft the issue with the [write-issue](../write-issue/SKILL.md) skill, in the same format a shallow diagnosis uses, and map the investigation into it:

| Issue section | From the investigation |
| --- | --- |
| Title | Trigger and terminal symptom, named by the component that fails |
| Describe the bug | Executive finding: mechanism, impact, expected versus actual |
| Root cause / Likely cause | Proof ledger summary by layer, with pinned `file:line` links. `Root cause` only when every edge is Proven |
| Causal flowchart (under the cause heading) | One Mermaid `flowchart` of the causal path from trigger to terminal state. Label edges `Proven` or `Hypothesis` |
| Proposed fix | Protections by owner (application, configuration, upstream, infrastructure); regression acceptance criteria. Not implemented unless asked |
| Minimum reproducible example | Mechanism repro and, if achieved, original-trigger repro, each with its control |
| Relevant log output | Test table and verbatim errors, normalized to UTC |
| Other/Misc. | Open hypotheses and the next probes ordered by information gain |

Sequence diagrams, timelines, and full ledgers are working tools; keep them in scratch unless a reader needs one to follow the issue.

### Mermaid templates (adapt to actual evidence)

```mermaid
sequenceDiagram
    participant S as Scheduler/Daemon
    participant C as Remote Code Server
    participant P as Persistent State
    S->>C: Request definition (observed only if logged)
    C-->>S: RPC error (observed)
    Note over S,C: Why decoding failed: UNKNOWN
    S->>P: Record unavailable location (verify)
    S->>P: Transition workflow to failing (observed)
```

```mermaid
flowchart TD
    A[Request definition] --> B{Load succeeds?}
    B -->|Yes| C[Validate actual definitions]
    B -->|No| D[Code location unavailable]
    D --> E{Retry guard enabled?}
    E -->|Yes| F[Skip iteration / retry later]
    E -->|No| G[Raise error / fail workflow]
    C --> H{Definition truly changed?}
    H -->|Yes| G
    H -->|No| I[Continue workflow]
```

The diagrams are illustrative; confirm specific conditions against the deployed version before presenting them as incident facts.

## Completion checklist

- [ ] Exact incident-time code version/config and timeline documented.
- [ ] Trigger, protocol failure, propagation, recovery, and impact are separately analyzed.
- [ ] Every claimed causal edge has evidence and an explicit classification.
- [ ] At least one alternative is tested or remains explicitly open for each unresolved layer.
- [ ] Original-trigger and mechanism repro are not conflated.
- [ ] Tests identify initial state, assertions, controls, cleanup, and production-safety level.
- [ ] Mermaid diagrams reflect evidence and label uncertainty.
- [ ] The issue draft links pinned source locations and states what remains unproven.
- [ ] No fix, deployment mutation, or production fault injection occurred without authorization.
