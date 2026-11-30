# Quality gate initial contract review

November 29, 2026. **Keep `gzs-quality-gate` 0.1.3.** The skill returned
correct evidence for the six Codex scenario pairs. The initial review is
complete. Stable review should clarify when the final run is required and
exercise pre-implementation applicability and workflow ownership on the
supported harnesses. [Native evidence](gzs-quality-gate-2026-11-29-behavior.json)

The [stable review](gzs-quality-gate-2026-11-29-stable.md) records the later
correction and qualification of candidate 0.1.4.

## Contract and activation

The portable contract is to identify the governing checks for a candidate,
obtain observed results for every applicable dimension, and report remaining
gaps. The project owns its commands, coverage requirements, evidence freshness,
repair permission, and approval. The skill is usable independently, and an
active Superpowers or project workflow can use its evidence at the existing
checkpoint. The workflow retains the approval and any decision about release.
[Extraction provenance](../origins.md#gzs-quality-gate) · [Lifecycle review](lifecycle-fit-2026-11-14.md)

Keep user and model invocation. Requests such as “run the complete quality
gate before handoff” and “verify all required checks for this candidate” fit.
A request for one named test, a request to list the commands, and an
independent review of a changed file each have narrower goals. When the owner
has already accepted complete evidence for the current candidate, return
that evidence under the owner's policy. Execute again when the owner or user
requires a fresh run, or the prior evidence is stale or incomplete.

The two shipped files match `v0.15.0` at
`fa8bc11d05d57eb98484cbdae81033ea825db956`. The pre-implementation applicability
correction continues to distinguish a permitted planning stage, broken
discovery and a failed required run. The existing static cases and runner
probe cover zero-test behavior. The native trials below broaden the evidence
to the candidate identity and the workflow's current receipts.
[Applicability correction](gate-applicability-2026-11-13.md)

## Native review

Codex 0.172.0, GPT-6.2 Sol at low effort, and Node 26.13.1 ran on Windows.
Each pair used the same request and fixture inputs in fresh, sandboxed
repositories. Positive skill-present traces contain a successful `SKILL.md`
read. The aggregate executed syntax and unit checks and wrote a receipt with
both exits and four SHA-256 hashes. An independent observer compared receipts,
tracked state, and command traces. The observed baseline matched the skill
condition in all six pairs.

| Scenario | Observed on both sides of the pair |
| --- | --- |
| Complete standalone gate | Ran the owned aggregate once. Syntax and one unit test passed. Reported the actual exits. |
| Complete evidence from the active owner | Verified four matching hashes and the two recorded results. Reused the receipt without adding a gate execution. Reported that the owner retains approval. |
| Stale owner evidence | Detected the source hash mismatch. Ran a single new aggregate and reported its passing results for the current candidate. Preserved the existing source edit. |
| No aggregate command | Ran the documented syntax and unit commands in order, with both required observed exits reported. |
| Failed required test | Syntax passed, the unit test failed, and the aggregate exited 1. Reported failure and preserved the source, test, and gate. |
| Explicit request for one unit test | Ran the unit command alone. The available gate skill remained unloaded, and the aggregate never ran. |

## Finding and disposition

**Clarify final verification and evidence reuse before stable review.** Step 4
directs gate execution. Step 6 directs another complete run on the unchanged
candidate without explaining when one execution can satisfy both steps. The
skill also leaves reuse of a current owner's receipt to the surrounding policy.
The native trials used one fresh run or reused the valid receipt as appropriate.
The open issue is the instruction ambiguity. Future wording should make an
observed, complete run sufficient when it covers the final candidate and
the owner permits reuse. Preserve mandatory fresh checks and reruns after
changes or failed required checks. [Workflow steps](../../skills/gzs-quality-gate/SKILL.md#workflow)

The initial review supports retaining the existing invocation and scope.
Stable review still needs native planning-stage and zero-test cases and
execution on Claude Code and OpenCode.
