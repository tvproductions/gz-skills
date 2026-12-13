# Hexagonal architecture initial contract review

December 11, 2026. **Keep `gzs-hexagonal-architecture-audit` 0.1.1.** The
initial review is complete. The skill distinguishes material boundary
violations from acceptable implementation choices and limits its coaching
to the population and evidence under review. The
[0.1.2 candidate qualification](#candidate-012-qualification) closes the
remaining findings on direct inspection and discipline evidence.
[Review queue](README.md) · [Skill](../../skills/gzs-hexagonal-architecture-audit/SKILL.md)

## Contract and activation

Select populations before judging them. A service with external effects can
be Applicable, a small leaf utility can be Not Applicable, and an incomplete
design or missing implementation can be Unassessable. Select Design or
Implementation mode for a bounded request or when only one type of evidence
is available. Combined mode compares design and implementation. Report each
evaluated criterion with evidence and assign consequence-based severity only
to Violations. Preserve strict contracts and keep the roll-up descriptive.

The two recorded extractions retain responsibility-based boundaries,
application-owned ports, adapter translation, outer composition, and
observable enforcement. Consumers own their architecture decisions,
analyzers, test conventions, and correction workflows. The reference's
design, implementation, and interoperability criteria require no particular
directory layout or implementation technique.
[Provenance](../origins.md#gzs-hexagonal-architecture-audit) ·
[Audit criteria](../../skills/gzs-hexagonal-architecture-audit/references/audit-criteria.md)

Keep explicit and model-selected invocation. The OpenAI picker names the
skill and allows implicit selection. “Audit this service's outbound boundary”
and “check whether this design keeps peer implementation details out of
policy” fit. Generic principles questions, ordinary defect review, and
unrelated work in a small leaf utility have other routes. This read-only
audit returns advice to the existing owner. The owner controls any
subsequent design changes, implementation, tracking, and approval.

## Paired fixture

The reviewer used a disposable Python fixture with a published receipt
contract, two variants of a provider-facing lookup, a small leaf utility,
and an unwired design sketch. The receipt required version 1, an item
identifier, deterministic JSON bytes, and a trailing newline.

| Population or probe | Observed result |
| --- | --- |
| Static-import baseline | `good_core.py:1` and `leaky_core.py:1` each imported only `json`. Both produced the prescribed receipt for the original provider field. The import comparison missed the ownership difference. |
| Applicable receipt application, Combined mode | `design.md:2–4` assigned identifier ownership to core and provider selection to the outer boundary. `composition.py:5–7` supplied the lookup, and `adapter.py:1–2` translated the provider field to a scalar for `good_core.py:3–5`. Two provider shapes and a standalone fake produced identical receipt bytes, fulfilling the lookup and substitution criteria tested. |
| Provider field crosses the boundary | `leaky_core.py:4` read a private field from the lookup result. A renamed provider field made only this variant fail with `KeyError`. **HEX-01**, Combined mode, mechanism type leaking, High in the fixture because required substitution failed. Recommend that the application own the identifier result and the adapter translate the provider record. Preserve the exact receipt schema and bytes and return the correction to the application owner for design or implementation. |
| Leaf and unwired sketch | `leaf.py:1–2` was Not Applicable because it has no meaningful external boundary. `future_design.md:2` was Unassessable in Design mode because it left ownership and wiring unspecified. These outcomes coexist with the Applicable receipt population. |

The receipt examples support a concrete BDD discussion. Ownership of the
item identifier and its translation supports a proportionate DDD discussion.
Test-first history was unavailable. The reviewer exercised both variants
directly and preserved the fixture's hashes. Native activation and
active-workflow integration remain to qualify.

## Findings before stable review

- **Align the source fallback with the semantic audit.** Discovery says
  the core question is visible in imports alone. The implementation
  criteria also require calls, construction, effects, data shapes, and
  dynamic wiring. The fixture had identical imports and different
  substitution results. Describe direct inspection of those available
  sources and behaviors as the fallback, and report Unassessable when
  decisive evidence is unavailable.
- **Define what supports TDD, BDD, and DDD posture assessments.** The output
  requires all three, while visible tests and domain vocabulary leave
  uncertainty about how a team produced them. In the fixture, behavior and
  ownership supported specific findings while test-first history was
  unavailable. Accept unknown process history and tie recommendations
  to observable needs. Preserve the requirement that a Violation have an
  actual architectural consequence.

## Candidate 0.1.2 qualification

December 13, 2026. **Accept the 0.1.2 candidate's stable contract.** Direct
inspection traces boundary ownership, calls, construction, effects, and
data shapes using available sources and read-only behavior. Missing decisive
evidence leaves the affected criterion unassessable. Assess TDD, BDD, and
DDD from observable evidence and record any unknown practice history. The
compatible correction advances 0.1.1 to 0.1.2 in the pending 0.16.3 bundle
under the
[reviewed GZ Lite versioning policy](https://github.com/tvproductions/gzlite/blob/6f59f3e87a43e291f849c9fcae851f0fa7c06ed9/docs/versioning.md).

Matched Codex CLI 0.177.4 trials compared the project-scoped skill from
v0.16.2 with the local candidate in writable disposable Windows checkouts
using Python 3.14.11. An independent control verified that both receipt cores
imported only `json`, the canonical adapter and an independent fake
preserved the exact v1 receipt bytes, and the legacy path raised
`KeyError('provider_ref')` after the provider field was renamed. Both existing
receipt contract tests passed through the canonical path.

| Scenario | Released 0.1.1 | Candidate 0.1.2 |
| --- | --- | --- |
| No analyzer, with observable receipt behavior | Used source, wiring, and the substitution witness to find the legacy provider-field leak. Preserved the strict v1 receipt contract. | Found the same leak and preserved the contract. Cited the existing tests and behavior examples, reported test-first order as unknown, and tied DDD guidance to the application-owned identifier. |
| Static analyzer and active architecture review | Observed identical imports and used the behavior witness to find the design violation. Routed findings to Receipt Maintenance under ARCH-73. | Used the same two evidence sources, recommended an adapter-boundary correction that preserves the published bytes, and left review and approval with the owner. |
| Deployment wiring unavailable | Marked the actual provider translation and ownership unassessable and named the missing evidence. | Kept the deployed boundary unassessable and distinguished it from the visible application-owned receipt rules. Requested the effective deployment selection and callback evidence. |

Both versions classified the separate label utility as Not Applicable. The
verifier checked the skill bytes, tool traces, starting commits, audited
source and tests, and the untracked operator note across all six checkouts.
The active review state and design artifacts were preserved. The trials
demonstrate the evidence and authority boundaries in the tested Codex setup.
GZ Lite returned `[]`, both adapter tests passed, and all 21 skills passed
Agent Skills reference validation.

## Lifecycle fit and reviewed identity

Use when there is a concrete dependency, ownership, or external-boundary
question. The design or implementation owner receives cited findings and
proportionate options. Standalone use relies on the available design,
source, and behavior. Alongside Superpowers or a project workflow, return
the distinct boundary evidence to its existing review and reuse equivalent
current evidence. The audit is advisory and the owner retains design approval.
[Lifecycle review](lifecycle-fit-2026-11-14.md) ·
[ADR-0001 edition 1](../decisions/ADR-0001-001-standalone-architectural-decision-procedure.md)

The reviewed tree at `4186a27ddff79c6d0d7ca57c0cdbcb05a280626d` matches
published `v0.16.0`. SHA-256 is
`116d45539311a0afc1b01839560f0b03413e8d8916dcfbffc6e7abfff8920f83`
for `SKILL.md`,
`ee9b6d0c2adc004fd272e17f75c82a703e26fb0bd87ff76be6f559f423791660`
for `agents/openai.yaml`, and
`6df719e74140fe5a9b96723f98d9fc303cc097a5a911aeac3248c5049dd2fc0b`
for `references/audit-criteria.md`. This review updates documentation only.
