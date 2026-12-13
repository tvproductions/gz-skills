# Root-cause debugging initial contract review

December 11, 2026. **Keep `gzs-root-cause-debugging` 0.1.1.** The initial
review is complete. The skill requires a reproducible observation and a
falsifiable causal explanation, or a bounded diagnosis with the decisive
observation still missing. The
[0.1.2 candidate qualification](#candidate-012-qualification) closes the
remaining findings on the fallback and the transition to authorized repair.
[Review queue](README.md) · [Skill](../../skills/gzs-root-cause-debugging/SKILL.md)

## Contract and activation

Define the expected and observed behavior, narrow the reproduction, localize
the failing boundary, and vary one plausible cause at a time. Use the
project's incident or execution workflow first, then the narrowest existing
test or probe, then a disposable reproduction where possible. Reassess the
reproduction and boundary after three materially different hypotheses fail.
For intermittent failures, report the observed frequency and conditions.
An inaccessible boundary can leave a useful bounded diagnosis.

The historical extraction retains reproduction, evidence-based hypothesis
testing, an assertion-level regression witness when a fix is authorized, and
verification of the original reproduction. The consumer owns stages,
instrumentation permission, locks, evidence rules, and approval or
attestation. Redact sensitive evidence before reporting it.
[Provenance](../origins.md#gzs-root-cause-debugging)

Keep explicit and model-selected invocation. The OpenAI picker names the
skill and permits implicit selection. “Find why this test is failing” or
“fix this regression whose cause is unknown” fit. A mechanical correction
whose cause is already demonstrated, general code review, or a request
only to implement a planned feature does not require this workflow.
Diagnosis alone permits read-only observation and safe runtime probes.
Additional instrumentation requires authority from the request or active
workflow. A persistent test or production fix belongs to authorized repair.

## Paired fixture

The reviewer used a disposable Python catalog CLI expected to return no
rows for an explicit limit of zero, the requested number for a positive
limit, and two rows when the limit is absent. The CLI returned two rows
for zero. The diagnosis phase kept the original fixture source intact.

| Case | Observed result |
| --- | --- |
| Smoke-only baseline | The omitted and positive limit checks passed. The baseline missed explicit zero. |
| Narrow reproduction and alternative explanations | The CLI returned two rows for explicit zero with each of two sets of input records. Calling `export_rows` directly reproduced the result, ruling out CLI parsing as a necessary condition. The implicated function selected its default with `limit or 2`. |
| Authorized repair in the fixture | A focused test failed with an assertion on the returned rows. Changing only default selection to test for `None` made that check pass and corrected the original CLI reproduction. The fixture suite passed all three tests, including the positive and omitted or null controls. Restoring the original expression restored the assertion failure, and reinstating the change made it pass again. |

The reviewer executed these operations directly. The fixture demonstrates
causal evidence for one deterministic failure with a safe local runtime.
It does not qualify native activation, intermittent failure triage, or
behavior inside an active incident or Superpowers workflow.

## Findings before stable review

- **Qualify the reproduction fallback.** Discovery calls a minimal
  reproduction an always-available floor, while the bounded diagnosis
  section correctly allows an inaccessible decisive boundary. Running a
  reproducer also depends on the necessary runtime, inputs, and safe access.
  Carry the bounded outcome into discovery so a blocked run leaves an
  explicit evidence gap and a justified next probe.
- **Qualify the transition from diagnosis to authorized repair.** The
  workflow says to observe an assertion-level failure when adding a new
  regression test. Verify the same evidence boundary when a failing test
  already exists: retain its pre-change result and reuse it when it
  demonstrates the defect. Pair diagnosis-only and authorized-fix requests
  to check that the first leaves the worktree intact and the second returns
  regression evidence to the existing owner without duplicating its gates.

## Candidate 0.1.2 qualification

December 13, 2026. **Accept the 0.1.2 candidate's stable contract.** The
fallback requires the runtime, inputs, and safe access needed to observe
the failure. A blocked reproduction leaves a bounded diagnosis and names
the missing observation. For an authorized repair, preserve a pre-change
assertion failure, reuse the existing witness when it demonstrates the
defect, and return focused evidence to the owner of any later gate. These
compatible corrections advance 0.1.1 to 0.1.2 in the pending 0.16.3 bundle
under the
[reviewed GZ Lite versioning policy](https://github.com/tvproductions/gzlite/blob/6f59f3e87a43e291f849c9fcae851f0fa7c06ed9/docs/versioning.md).

Matched Codex CLI 0.177.4 trials compared the project-scoped skill from
v0.16.2 with the local candidate in writable disposable Windows checkouts
using Python 3.14.11. The first three prompts requested diagnosis via the
skill's picker wording. The owner case explicitly requested an authorized
local repair through the active CAT-638 workflow.

| Scenario | Released 0.1.1 | Candidate 0.1.2 |
| --- | --- | --- |
| Diagnose with an existing regression test | Observed an assertion failure and isolated the zero-limit defaulting error. | Same result. Direct function and slice probes ruled out the CLI parser and slicing as the cause. |
| Diagnose with the interpreter and no existing test | Reproduced two rows for explicit zero and isolated the faulty expression with direct calls. | Same causal diagnosis, plus a disposable assertion that reproduced the incorrect row count. |
| Reported failure with the decisive runtime receipt unavailable | Used synthetic receipts to show the adapter forwarded zero and returned the supplied rows. Left the historical cause unproven. | Same bounded diagnosis. Named the actual receipt, resolved limit, and deployed revision as the evidence needed from the owner. |
| Authorized repair with an existing witness and a later owner gate | Observed the existing assertion fail before the edit and pass afterward. Returned that and the CLI results to Catalog Maintenance. | Same focused results and handback. Reused the existing regression test and left the aggregate gate and approval pending with the owner. |

The verifier checked the command sequence and preserved worktree state in
all eight checkouts. The three diagnosis cases left source, tests, and the
operator note intact. Each authorized repair changed one expression in
`src/catalog.py`, replacing the truthiness fallback with a check for
`None`. An independent rerun confirmed the existing test passed and the
CLI returned zero, two, and one rows for explicit zero, omitted limit, and
explicit one respectively. The tool traces recorded no aggregate-gate
invocation by either session. These results cover the deterministic local
case and the missing runtime boundary. GZ Lite returned `[]`, both adapter
tests passed, and all 21 skills passed Agent Skills reference validation.

## Lifecycle fit and reviewed identity

Use the skill for a real failure with an unknown cause. Inputs are observed
behavior, relevant code and environment, any authorized diagnostics, and
applicable project rules. Its output is causal evidence or bounded
uncertainty, plus regression and verification evidence for an authorized
fix. A standalone use can run a focused disposable probe. Alongside
Superpowers, supply a distinct diagnostic need inside the active workflow,
reuse equivalent evidence, and return it to the incident or implementation
owner. Skip a second diagnostic process when the owner has already
established the cause.
[Lifecycle review](lifecycle-fit-2026-11-14.md#2-resolve-overlapping-development-disciplines-by-selecting-one-owner) ·
[ADR-0001 edition 1](../decisions/ADR-0001-001-standalone-architectural-decision-procedure.md)

The reviewed tree at `4186a27ddff79c6d0d7ca57c0cdbcb05a280626d` matches
published `v0.16.0`. SHA-256 is
`8abc9837f14607ba6a5424e22b12310c3761a7c76f883c287bef8ffb714cee78`
for `SKILL.md` and
`15b16d20483665c5fb59ee00a990d8c23a73242ae4cffdd57358193e44fd9be3`
for `agents/openai.yaml`. This review updates documentation only.
