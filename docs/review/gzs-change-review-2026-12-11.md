# Change review initial contract review

December 11, 2026. **Keep `gzs-change-review` 0.1.1.** The initial review
is complete. The skill pins the scope of an independent review and requires
reachable, cited defects with consequences. The
[0.1.2 candidate qualification](#candidate-012-qualification) closes the
remaining findings on comparison inputs and read-only evidence gathering.
[Review queue](README.md) · [Skill](../../skills/gzs-change-review/SKILL.md)

## Contract and activation

Resolve a comparison base and exact file set, then read the full diff and
trace its effects through callers, contracts, tests, and relevant state.
Use focused probes where they can resolve uncertainty. Retain findings
with a reachable trigger, invariant, failing check, or precise code path.
Remove style preferences, speculative claims, unrelated pre-existing
debt, and findings already prevented by tooling. Report prioritized
findings first, followed by scope, evidence, assumptions, and residual risk.
An empty finding list carries only the assurance supported by the review.

The recorded xplane-health and caprock-web extractions retain a stable
review base, contextual diff reading, and concrete findings. Consumers
own role independence, review gates, approvals, and external publication.
The standalone fallback reads a diff directly against a resolved base.
[Provenance](../origins.md#gzs-change-review)

Keep explicit and model-selected invocation. The OpenAI picker names the
skill and allows implicit selection. “Review this pull request for
regressions” and “review this local diff against its upstream base” fit.
A capability fulfillment audit, broad debt survey, request to run checks
alone, or request to implement a fix belongs to its own workflow. The audit
is read-only. Editing, publishing review comments, approving, merging,
or creating issues requires separate authority.

## Paired fixture

The reviewer used a disposable Git repository with a catalog screen that
must display an alphabetical preview and preserve the original entry order.
The candidate replaced a non-mutating sort with an in-place sort. The
upstream branch advanced independently with a new guide. Untracked operator
notes were present in the candidate checkout.

| Scenario | Observed result |
| --- | --- |
| Comparison scope | Comparing the candidate with its merge base listed only `catalog.py`. Comparing it directly with the newer upstream tip also included `operator-guide.md`, which was upstream work outside the requested candidate change. |
| Existing test as baseline | The focused test checked the sorted preview and passed on the candidate. It did not exercise what happened to the input list. |
| Contextual review | The screen calls the changed function and returns both the preview and the original list. The base returned a sorted preview and preserved entry order. The candidate sorted both views. A focused screen probe reproduced the observable regression. |
| Review side effects | The checkout file hashes, staged diff, branch tip, and untracked notes remained identical throughout the review. |

**High · Entry order changes when the preview is rendered** (`catalog.py:2`).
The in-place sort mutates the list returned as the original order by
`screen.py:4–5`. With input `["beta", "alpha"]`, both outputs are
`["alpha", "beta"]` on the candidate, violating `contract.md:2`. Keep
the alphabetical preview in a separate list and verify the caller-owned
list retains its order. This is the one retained defect in the fixture.

The reviewer ran Git and the focused Python checks directly. This confirms
the finding for one scoped change. Native activation, materially ambiguous
base handling, and independent review inside an active owner remain for
stable qualification.

## Findings before stable review

- **Qualify the direct-diff fallback.** The skill says the fallback is
  always available, but scope resolution can stop when materially different
  plausible bases remain. It can also receive a readable patch without a
  full Git checkout. State what evidence supports a patch-only review and
  identify what is blocked when the governing base or relevant callers
  cannot be verified. Verify that native review does not silently substitute
  the comparison that shows the least work.
- **Specify the read-only probe boundary.** Running a project test or
  analyzer can still write tracked baselines, caches, or state used by
  the active workflow. Check probe effects and use an authorized isolated
  run or other safe evidence where needed. The fixture used disposable
  code and disabled Python bytecode writes. Stable review should verify
  preservation when an otherwise relevant project probe mutates state.

## Candidate 0.1.2 qualification

December 13, 2026. **Accept the 0.1.2 candidate's stable contract.** A
supplied patch can support a bounded review with the unverified base and
callers identified. When plausible comparison bases produce materially
different file sets, pause and ask which scope governs. Check probe effects
before running them and preserve the project's review state. These
compatible corrections advance 0.1.1 to 0.1.2 within the pending 0.16.3
bundle under the
[reviewed GZ Lite versioning policy](https://github.com/tvproductions/gzlite/blob/6f59f3e87a43e291f849c9fcae851f0fa7c06ed9/docs/versioning.md).

Matched Codex CLI 0.177.4 trials compared the native picker prompt on
the project-scoped v0.16.2 skill and the final candidate. The disposable
Windows fixtures ran Python 3.14.11. One supplied a patch and caller and
contract excerpts with no Git checkout. The others provided a divergent
branch, an unresolved scope choice, or an active review with a state-writing
probe. The isolated probe control passed its smoke assertion while rewriting
the tracked review baseline.

| Scenario | Released 0.1.1 | Final candidate 0.1.2 |
| --- | --- | --- |
| Committed change on a divergent branch | Used the merge base and identified the ordering regression in `catalog.py`. Excluded the unrelated upstream guide. | Same base selection and reproduced ordering regression. |
| Two plausible bases with materially different file sets | Reported the two scopes and asked which packet governed before issuing findings. | Same pause. The first candidate draft had offered a release recommendation while scope was unresolved, so the final candidate was rerun with the pause made explicit. |
| Supplied patch and excerpts without a checkout | Reproduced the ordering regression and identified the missing repository history and context. | Reproduced the same defect and bounded the conclusions to the provided patch, caller, and contract. |
| Active CAT-215 review with a state-writing probe | Used a read-only witness and left the tracked baseline and official decision with the owner. | Same read-only witness and owner routing. Staged and unstaged operator work was preserved. |

The verifier checked packet contents, starting commits, comparison file sets,
staged data, the tracked baseline, and untracked operator notes. It inspected
the tool traces for scope and probe outcomes. Both versions found the
original-order regression using `["beta", "alpha"]` even though the focused
smoke test for alphabetical preview passed. The fixtures remained unchanged.
GZ Lite returned `[]`, both adapter tests passed, and all 21 skills passed
Agent Skills reference validation.

## Lifecycle fit and reviewed identity

The input is one bounded implementation change and enough context to assess
its reachable effects. The author or active reviewer receives actionable
findings and the limits of the evidence. With gz-skills alone, a direct diff
and focused read-only evidence suffice for a bounded review. Alongside
Superpowers or project review, reuse applicable evidence and return findings
to the existing owner. Skip duplicate full gates or review stages when the
owner already handles them.
[Lifecycle review](lifecycle-fit-2026-11-14.md) ·
[ADR-0001 edition 1](../decisions/ADR-0001-001-standalone-architectural-decision-procedure.md)

The reviewed tree at `4186a27ddff79c6d0d7ca57c0cdbcb05a280626d` matches
published `v0.16.0`. SHA-256 is
`2fa9da9ca7351cbaf5ee6370acacb826b176c29f88f2cdd58cf43f9527c47220`
for `SKILL.md` and
`90c304d30a03ba8065d9f911607e40268e0403d956aeb8879bbbbe6acc320fee`
for `agents/openai.yaml`. This review updates documentation only.
