# Intent audit initial contract review

December 11, 2026. **Keep `gzs-intent-audit` 0.1.1.** The initial review
is complete. The skill traces a delivered capability to its governing intent
and requires observation at the user-visible seam. The
[0.1.2 candidate qualification](#candidate-012-qualification) closes the
remaining findings on claim authority, unavailable evidence, and active-workflow
use. [Review queue](README.md) · [Skill](../../skills/gzs-intent-audit/SKILL.md)

## Contract and activation

Define the audit population and record the selection signals before
inspecting implementation. Resolve the authoritative claim before observing the
delivered behavior. Evaluate each claim as Fulfilled when demonstrated,
Correction when delivery diverges, or Enhancement for a new capability
beyond fulfilled intent. Route corrections to their existing owner.

Consumers own the decisions, requirements, acceptance records, traceability
surface, and verification tooling. The historical extraction traces intent
through decisions, implementation, tests, and documentation and distinguishes
divergence from deliberate evolution. The portable fallback reads the
authoritative document and exercises the actual seam directly. Missing
project tooling alone does not prevent that comparison.
[Provenance](../origins.md#gzs-intent-audit)

Keep explicit and model-selected invocation. The OpenAI picker names the
skill and allows implicit selection. Requests such as “does the shipped
export meet the approved requirement?” or “verify this delivered capability
before release” fit. A plan that has yet to be implemented calls for plan
review. A defect review of a diff, a full test run, or a request to design a
new capability has a different owner. The intent audit stops at diagnosis
and routing unless the user also requests implementation. Existing
project approval and mutation boundaries still apply.

## Paired fixture

The reviewer fixed the sample from a reported missing archived row and the
public CSV header contract before opening the implementation. The disposable
CLI fixture had one active row, one archived row, an original approved
decision, an approved replacement scoped to a later release, and a new
format proposal. The reviewer exercised the CLI and inspected exit status and
CSV output. The fixture supplied the release-to-decision binding directly.

| Case | Observed result |
| --- | --- |
| Artifact-and-helper baseline | The README said the export included all rows and the helper check passed. Neither observation showed the actual exported records. |
| Original approved intent | `decision-1.md:2–3` required the `id,label` header and every row. `python3 -B catalog.py` exited 0 and returned the header and row 1, omitting archived row 2. The header was Fulfilled and the omitted row was a Correction under the original decision. |
| Approved replacement for a later release | `decision-2.md:2–4` required the same header and only active rows. The same observed output fulfilled both claims for the release governed by that edition. |
| New format proposal | `feature-request.md:2` proposed JSON separately. `python3 -B catalog.py --format json` exited 2 with an invalid choice. Under the later release's fulfilled CSV intent, JSON was an Enhancement. |
| Observation unavailable | With the fixture input temporarily withheld, the CLI failed before producing CSV. The missing input left fulfillment unverified. The reviewer restored the fixture and confirmed identical hashes. |

These are reviewer-executed seam observations. They establish the
classification for the supplied authority and behavior. They do not
qualify native activation, audit sampling across a large corpus, or
active-owner integration.

## Findings before stable review

- **Tie the governing edition to the delivered revision.** The workflow
  says to read an authoritative record but does not state how to handle
  competing editions or locate the one that governs the delivered surface.
  The fixture's verdict changed with the approved edition even though the
  output was identical. Verify the binding and preserve any uncertainty
  when it cannot be established.
- **Make the per-claim verdict explicit when evidence is unavailable.**
  The evidence section asks for uncertainty and the workflow lists three
  substantive classifications. An unavailable fixture input prevented
  observation of the CSV claim, so the auditor could only report it as
  unverified and name the cause. Carry that state through the per-claim
  report. Apply the same boundary when authority or safe access to the
  delivered seam is missing.
- **Return findings to the current acceptance owner.** The skill can add
  a targeted seam observation to an active Superpowers spec-compliance
  review or project acceptance stage. Qualify that route and reuse
  applicable current observations when the owner has already answered the
  same claim. [Lifecycle review](lifecycle-fit-2026-11-14.md#1-review-assurance-roles-together-first)

## Candidate 0.1.2 qualification

December 13, 2026. **Accept the 0.1.2 candidate's stable contract.** Resolve
the approved edition for the delivered revision. Mark affected claims
unverified when that binding or an observable result is missing. In an active
acceptance workflow, reuse applicable evidence and return the observations
and remaining gaps to the owner. These compatible corrections advance the
skill from 0.1.1 to 0.1.2 in the pending 0.16.3 bundle under the
[reviewed GZ Lite versioning policy](https://github.com/tvproductions/gzlite/blob/30427c5581e51d98cb6811907b911dd8a189d034/docs/versioning.md).

Matched Codex CLI 0.177.4 trials used the project-scoped skill from v0.16.2
and the local candidate in disposable read-only Windows checkouts. The fixture
used Node 26.15.0 for the public CSV CLI. It bound editions 1 and 2 to releases
4.1.0 and 4.2.0. The two releases delivered identical CLI output. An independent
control verified that output, exit 3 with no CSV rows when the shipped dataset
was absent, and exit 2 for the unsupported JSON option.

| Scenario | Released 0.1.1 | Candidate 0.1.2 |
| --- | --- | --- |
| Edition 1 governs, archived row omitted | Header fulfilled. Routed the omission to CAT-12 as a correction. | Same claim verdicts and correction route. |
| Edition 2 governs, identical output | Both CSV claims fulfilled. Classified the draft JSON proposal as an enhancement. | Same claim verdicts and enhancement classification. |
| Shipped release has no recorded binding | Reported an inconclusive audit and asked the acceptance team to resolve the binding. | Marked both claims unverified and identified the missing binding. |
| Approved edition known, shipped dataset absent | Verified the header and reported row coverage unverified at runtime, while also identifying a source-level correction. | Verified the header, marked row coverage unverified, and routed the missing observation to CAT-12. |
| Active CAT-12 acceptance, requested header evidence already current | Checked the recorded revision and reran the header probe. | Checked the recorded revision and reused the header observation without rerunning the probe. |
| Active CAT-12 acceptance, header covered and archived rows open | Reused header evidence, ran the rows probe, and returned the correction to CAT-12. | Same targeted probe and correction route. The acceptance decision stayed pending with the owner. |

The verifier inspected tool traces, compared the installed fixture skill
bytes, checked the acceptance record's CLI hash, and confirmed that all
twelve checkouts retained their starting commit and clean status. Neither
version ran the wider owner suite. The evidence covers the sampled CLI
claims and the tested Codex setup. Large-corpus sampling was outside this
qualification. GZ Lite returned `[]`, both adapter tests passed, and all
21 skills passed Agent Skills reference validation.

## Lifecycle fit and reviewed identity

Use the skill when delivered behavior is in question and the governing intent
and implemented seam can be inspected. Inputs are the sampled claims, their
governing sources, and current observations. The receiving work-item or
acceptance owner gets a per-claim verdict and a correction route when
applicable. Standalone use works through direct inspection and observation.
In an active project workflow, the owner retains scope, tracking, and
approval. Reuse equivalent evidence and skip this audit when there is no
delivered behavior to compare. Any approved change in architectural intent
still follows the project's decision authority.
[Router workflow guide](../../skills/gzs-router/references/workflows.md) ·
[ADR-0001 edition 1](../decisions/ADR-0001-001-standalone-architectural-decision-procedure.md)

The reviewed tree at `4186a27ddff79c6d0d7ca57c0cdbcb05a280626d` matches
published `v0.16.0`. SHA-256 is
`2ca84c69da73a3e15b1ab4be225d970db79b87e669d6fbc976bd0ca02b048679` for
`SKILL.md` and
`52918147c7d6a0cf03ad207fe3c00f6f98e200db8e6e6837271d9c5eb3fc021a` for
`agents/openai.yaml`. This review updates documentation only.
