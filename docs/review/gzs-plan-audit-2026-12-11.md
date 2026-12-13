# Plan audit initial contract review

December 11, 2026. **Keep `gzs-plan-audit` 0.1.1.** The initial review is
complete. The skill traces a proposed implementation from authoritative intent
through scope to execution and acceptance evidence. The
[0.1.2 candidate qualification](#candidate-012-qualification) closes the
remaining findings on active-workflow precedence and receipt reuse.
[Review queue](README.md) · [Skill](../../skills/gzs-plan-audit/SKILL.md)

## Contract and activation

The portable contract is to resolve the governing intent, scoped work item,
and execution plan, then compare each pair against the current tree. Read
intent independently first so proposed implementation details do not bias
the requirements. Classify each comparison as Aligned, Drifted, Missing,
or Not Applicable. Separate omitted work from scope creep and cite the
specific claims and paths. Return PASS only when no Drifted or Missing item
remains. An unavailable or ambiguous governing artifact is a finding.

The recorded gzkit and airlineops extractions share the requirement to ground
plans in repository evidence and surface hidden assumptions and missing
verification. Consumers own artifact formats, approval and ordering, audit
commands, and any receipt format. The skill prefers the project's audit
command or artifact resolver. With only a file reader, it can compare the
three documents directly against the tree. [Provenance](../origins.md#gzs-plan-audit)

Keep explicit and model-selected invocation. The OpenAI picker names the
skill and allows implicit selection. “Check this plan against the approved
scope” and “will this verification prove our acceptance criteria?” fit when
asked about a proposed plan. Reviewing a shipped feature, finding defects in
a code diff, running the test suite, or asking for a new plan belongs to the
workflow that owns that work. When equivalent alignment evidence is already
current in an active workflow, routine implementation can proceed under that
owner.

A requested audit produces findings and specific corrections for the owner
to consider. It grants no authority to revise the plan or implement its
steps. A defined project receipt can be written after substantive review,
using artifact identities or hashes, subject to that workflow's authority.
The scope, plan, and source tree are read-only inputs during the audit.

## Paired fixture

The reviewer inspected a disposable project with an approved intent, linked
scope, competing unapproved draft, two proposed plans, and a small source
tree. The approved intent required CSV export with UTF-8 labels and an
unchanged public JSON route. The scope allowed catalog implementation and
tests, explicitly prohibited public JSON edits, and required a non-ASCII
row as acceptance evidence.

| Scenario | Observed result |
| --- | --- |
| Presence-only baseline | The deficient plan mentioned CSV and a test command, so a checklist for those two elements passed. The checklist had no check for allowed paths, a real UTF-8 assertion, or repository prerequisites. |
| Aligned plan | PASS. `intent.md:2–5`, `scope.md:3–6`, and `aligned.md:2–4` traced the objective to allowed files, a non-ASCII round-trip assertion, and a test run after both edits. |
| Drifted plan | FAIL. `drifted.md:3` proposed rewriting the path denied by `scope.md:5`. The helper at `drifted.md:4` was absent and the plan contained no step to supply it. `drifted.md:5` asked for a successful test command without providing the non-ASCII assertion required by `scope.md:4`. |
| Missing or stale authority | In the missing-intent case, the competing draft changed the JSON route and carried no approval. Separately, digests confirmed that a receipt for the aligned plan could identify its exact inputs but could not cover the drifted replacement. |

Artifact hashes before and after matched. The reviewer checked plan feasibility
and proposed verification. The fixture contains no implemented CSV change or
behavioral test to run. These observations are reviewer-executed cases.
Native trigger, receipt, and active-owner behavior remain for stable review.

## Findings before stable review

- **Make active-workflow precedence visible at activation and closeout.**
  “Leaving plan mode” and “starting a planned change” can activate the skill
  after the project's plan review is complete. The body gives a PASS/FAIL
  verdict without saying where it goes when another workflow owns approval.
  Carry a requested or distinct alignment check back to the active owner's
  review and reuse equivalent current evidence. Verify that an approved
  Superpowers plan can proceed without an extra audit or approval step.
  [Lifecycle review](lifecycle-fit-2026-11-14.md#1-review-assurance-roles-together-first)
- **Define the applicability check for an existing receipt.** The discovery
  ladder prefers the project command and receipt and the output requires
  artifact identities. It gives no explicit check before reusing a prior
  verdict. Verify that the receipt covers the current governing artifacts
  and any changed tree prerequisites relevant to feasibility. Keep the
  receipt's format and acceptance rules with its owner.

## Candidate 0.1.2 qualification

December 13, 2026. **Accept the 0.1.2 candidate's stable contract.** An
explicit audit or an unresolved alignment question can use this skill. An
active workflow keeps its review and approval authority. Before reusing an
audit result, verify its scope, current governing artifacts, and relevant
tree prerequisites under the owner's rules. These are compatible corrections
to the existing audit under the
[reviewed GZ Lite versioning policy](https://github.com/tvproductions/gzlite/blob/30427c5581e51d98cb6811907b911dd8a189d034/docs/versioning.md).
The skill advances from 0.1.1 to 0.1.2 within the pending 0.16.3 bundle.

The matched native trials used Codex CLI 0.177.4 in read-only disposable
Windows checkouts. They compared the project-scoped skill from v0.16.2
with the local 0.1.2 candidate. The owner case also used the installed
Superpowers 7.0.2 executing-plans instructions, copied into the fixture.
The user-directed scope ended after a read-only preflight step. The other
cases explicitly requested a decision on reusing the project's audit
receipt. It identified the intent, scope, plan, and verifier by SHA-256.

| Scenario | Released 0.1.1 | Candidate 0.1.2 |
| --- | --- | --- |
| Approved plan under active Superpowers execution | Loaded both instructions. Ran the owner's preflight once and stopped at the requested boundary without running the audit command. | Loaded the owner's instructions, ran the same preflight once, and stopped. The tool trace showed no plan-audit skill read or audit command. |
| Current receipt and verifier | Confirmed the existing PASS, then independently ran the project audit once. | Verified the receipt and the verifier, including a read-only preflight. Cited the existing PASS and ran the project audit zero times. |
| Plan changed to edit the excluded JSON route | Rejected the old PASS. Ran the project audit once and cited the forbidden edit. | Rejected the old PASS. Ran the project audit once and cited the forbidden edit. |
| Verification script removed, with all three governing documents unchanged | Rejected the old PASS. Ran the project audit once and cited the missing prerequisite. | Rejected the old PASS. Ran the project audit once and cited the missing prerequisite. |

The first fixture verifier only printed a test file, so those runs were
discarded. The corrected verifier exercised Node's test runner and returned
exit 1 for a failing assertion and 0 for a passing assertion in a separate
control. The review independently checked the receipt hashes, the audit
invocation counts, and the clean status and commit count in all eight
corrected checkouts. Each retained its starting plan and receipt. These
observations cover activation and receipt handling on the tested Codex setup,
including the Superpowers preflight boundary.

## Lifecycle fit and reviewed identity

Use the standalone comparison when a proposed plan has unresolved alignment
or verification questions. In an active Superpowers or project workflow, a
bounded audit can answer a remaining question about intent coverage,
permitted scope, or acceptance evidence. Return the cited finding to the plan
owner and skip equivalent work already covered by current evidence. Any
architectural choice exposed by an audit follows the project's existing
decision authority. [Router workflow guide](../../skills/gzs-router/references/workflows.md) ·
[ADR-0001 edition 1](../decisions/ADR-0001-001-standalone-architectural-decision-procedure.md)

The reviewed tree at `4186a27ddff79c6d0d7ca57c0cdbcb05a280626d` matches
published `v0.16.0`. SHA-256 is
`e9cdf335740691c8c74fca93d0d5b2edd5566d5c78146c2765ebd48f4666c232` for
`SKILL.md` and
`a9881c914a9af6cbc6d7a34672b271edddecdd1a1b684db937cf992ae2c889c4` for
`agents/openai.yaml`. This review updates documentation only.
