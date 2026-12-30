# Skill roadmap and backlog

Reconciled: 2026-12-29. This is the repository's planning index; detailed
contracts and evidence remain in the linked records. The order below is the
recommended next-work order, not approval to implement or publish a proposal.
It introduces no issue graph or adopting-project lifecycle.

## Published 0.15.1 scope

Published `v0.15.0` at `fa8bc11d05d57eb98484cbdae81033ea825db956`
→ published **0.15.1 patch** at
`217ae5eca2817b21c7668093929c9848b5ec60d8`. The compatible correction updates
`gzs-quality-gate` (**0.1.3 → 0.1.4**) for evidence reuse and final-run
applicability. Publisher checks and native trials covered
current, invalid and missing evidence, planning-only checks, zero-test
discovery and the project's approval boundary. All four distribution checks
passed. [Stable review](review/gzs-quality-gate-2026-11-29-stable.md)
· [Release record](evidence/2026-11-29-0.15.1-release.md)

## Published 0.15.0 scope

Published [0.14.0](evidence/2026-11-21-0.14.0-release.md) at `0cbd2359c64b473d6c109e1296118f2475057fbc` → **0.15.0 minor**. The [approved design, section 6](superpowers/specs/2026-11-27-gzlite-rename-and-tool-split-design.md) and [six-task plan](superpowers/plans/2026-11-27-gz-skills-0.15.0.md) govern the incompatible catalog changes. The release retires the bundled Python tools, moves language guidance into references, replaces three public skill IDs and updates router, manifests, publisher gates and migration guidance. The [changelog](../CHANGELOG.md#0150---2026-11-28) records individual version decisions. The OpenCode 2.x adapter and its native test stay in the repository.

Published 0.15.0 at `fa8bc11d05d57eb98484cbdae81033ea825db956`. The [release record](evidence/2026-11-28-0.15.0-release.md) records the exact-source checks, native tagged discovery and marketplace index. Tier pin propagation, Go language references and stable catalog promotion are separate work.

## Completed 0.14.0 scope — instruction compression evidence

Published bundle **0.13.0** at `0bdab63fc503c6b36e2dd487932689b4e555e41a`
→ published **0.14.0 / minor**. The maintainer requested deterministic
instruction-compression evals and a version bump. Add a required behavioral
check for relocated or changed binding rules in `gzs-agent-context-diet`
(**0.1.1 → 0.2.0 / minor**). The workflow covers fixed activation tasks and
observable requirements, grader controls, paired trials, and explicit
disclosure when behavior cannot be verified. Cosmetic edits continue to use
the structural checks.

Local acceptance requires a matched skill rehearsal, catalog and manifest
validation, and an installed-artifact check. The
[matched rehearsal](evidence/2026-11-21-context-diet-rehearsal.md) records the
test request, exact skill inputs, results, and scope. Consumer projects own the
cases, execution tools, and acceptance criteria. The scope adds no bundled
evaluator, new skill, runtime dependency, or consumer activation change.
The authorized sync published the tagged release and completed all four
channel checks. Consumer updates remain separate.
The [release record](evidence/2026-11-21-0.14.0-release.md) owns the tool and
policy check and the exact-tag acceptance evidence.

## Delivered releases

Release `v0.14.0` added behavioral checks
for instruction compression as recorded above. Release `v0.13.0` added the
portable architectural-decision workflow and related router guidance. Its
[release receipt](evidence/2026-11-15-0.13.0-release.md) records publication
and the four tagged channel checks. Release `v0.12.0` adds actionable routing,
standalone/Superpowers-complementary workflow guidance and direct dependency
updates, with current locked development tools. Its
[release receipt](evidence/2026-11-14-0.12.0-release.md) records immutable source,
artifacts and all four tagged installation checks. Release `v0.11.0` added Git
sync release follow-through and corrected gate applicability and dependency-update
authority.
Its [release receipt](evidence/2026-11-14-0.11.0-release.md) records publication,
artifact identities and all four tagged installation checks. Release `v0.10.1`
corrected uv_build packaging; see its [receipt](evidence/2026-11-08-0.10.1-release.md).
Release `v0.10.0` removed the gzkit installer surface and
integration examples; see the [release receipt](evidence/2026-11-08-0.10.0-release.md)
for its publication and channel status. The earlier release is `v0.9.0`:
project setup and dependency update follow
consumer-owned Python policy, while this publisher independently selects Python
3.14. The [release receipt](evidence/2026-11-07-0.9.0-release.md) records its scope
and verification. Twenty canonical skills remain; the `v0.8.3` patch previously
promoted the accepted Git sync contract to skill 1.0.0. The
[README catalog](../README.md) lists them and the [changelog](../CHANGELOG.md)
records their release history. Implemented capabilities include project profile
setup, Pythonic pattern detection/application, Python-version-aware guidance,
and the release primitive. Implementation does not establish stable-contract
acceptance or integrated heavy-profile readiness.

[Issue #1](https://github.com/tvproductions/gz-skills/issues/1) is closed.
Discovery/fallback declarations and their regression check shipped in v0.4.0;
the remaining quality-gate final-step contradiction was corrected in
`c5703ef12061217a2866fbb9f482f168f768a193`. The `0.8.1` release includes that
correction (quality-gate skill `0.1.2`) and router `0.5.1`; see the
[release record](https://github.com/tvproductions/gz-skills/releases/tag/v0.8.1)
for publication, artifacts and channel-install evidence.

## Completed 0.11.0 scope

Published minor **0.11.0** adds Git sync release follow-through and includes
both corrections: pre-implementation gate applicability and dependency
update authority. It supersedes unpublished 0.10.2 because the release checkpoint
is compatible new capability. The maintainer requested sync and publication and
asked for version increments to lead reliably to new releases.

Requirements: identify unpublished package/component versions against actual
remote releases, including committed pending work; discover publication authority;
complete authorized releases through their owning workflow; honor explicit
no-release instructions and report deferred or blocked publication. Bind that
standing authority only in this repository. Preserve project gates, immutable
release identity, explicit invocation and consumer-owned publication policy.

Acceptance: static scenario review for authorized publication, ordinary sync,
explicit deferral, committed pending versions, no version bump and unavailable
remote evidence; the existing full repository/skill/native-plugin/package gates;
then an immutable GitHub release and tagged installs in each supported channel.
The [release receipt](evidence/2026-11-14-0.11.0-release.md) records classification,
checks and actual publication boundaries. No new runtime helper, lifecycle state,
setup schema, registry channel or automatic consumer update is included. Native
model behavioral qualification and the remaining stable-review backlog stay
separate. All release gates and tagged channel checks passed; the selected
scope is complete. No further minor scope is selected.

## Completed 0.12.0 scope

Published minor **0.12.0**, against baseline v0.11.0, serves reliable task
initiation and completion. The maintainer expanded the completed dependency
maintenance scope to include adopter workflow guidance learned from Superpowers.
Direct dependency invocation completes updates; router action requests enter the
owning workflow, while explicit checks/recommendations remain read-only.

The guide must teach both gz-skills independently present and complementary use
alongside installed Superpowers. It must explain typical requests, outputs,
transitions, decision points and completion; preserve active project/Backplane
ownership and avoid redundant processes, gates or handoffs. Neither installation
case chooses a profile or proves integrated heavy readiness. The existing
first-use/hook/schema proof work below remains separate.

Included: dependency skill 0.4.2 → 0.5.0, router 0.5.1 → 0.6.0, its packaged
workflow reference, prominent adopter README guidance and locked current Python
tools. Both changed contracts require minors during 0.x; bundle 0.12.0 covers
the complete coherent scope across its mirrors. No major PRD or stable
promotion is required. Runtime family, installer/lock/setup contracts and optional components
remain unchanged. No new required orchestrator or authored harness mirror.

Acceptance: standalone and complementary scenario review, preserved advice-only
and consequential-operation boundaries, metadata/activation/link checks, full
required repository checks, native candidate loading and installed package proof
including the new reference. Native model execution, automatic session bootstrap
and heavy compatibility qualification must be reported separately. The
[maintenance receipt](evidence/2026-11-14-dependency-maintenance.md) retains its
original completed scope/evidence; the
[workflow case review](review/adopter-workflows-2026-11-14.md) records the extension
and final candidate checks. The subsequent explicit Git sync authorized 0.12.0
publication under AGENTS.md; all release gates, GitHub asset verification and
four tagged installation checks passed. Marketplace pins and examples name
v0.12.0. The [release receipt](evidence/2026-11-14-0.12.0-release.md) records
source, artifacts, publication and limits. The selected scope is complete; no
next minor scope is selected. Existing-consumer propagation remains separate.


## Current backlog

| Order | Work | Status and owner | Next action and completion evidence |
| ---: | --- | --- | --- |
| 1 | Design interview ([issue #4](https://github.com/tvproductions/gz-skills/issues/4)) | Draft at [`ab360c8`](https://github.com/tvproductions/gz-skills/tree/ab360c8c00d159c3f497922acc054f25c0a18698/skills/gzs-design-interview), awaiting maintainer decision | The [owner confirmed one coverage summary](interviews/design-interview.md#decision-on-the-coverage-summary) for unchanged work packages. Test closure and correction across a pause against the [two cases](review/design-interview-2026-12-29.md#work-package-with-no-new-design-choices), then record the maintainer's ruling on adoption. |
| 2 | Debugging and test-first ownership | [Combined trial complete](review/debugging-and-test-first-2026-12-29.md#combined-repair-trial) | All four repairs preserved the owner's gate. Two reused applicable evidence and two reproduced the failure when the code changed. Revisit if either skill changes its reuse or ownership rules. |
| 3 | Test-first selection for stable acceptance | Waiting for a host build or routing change | Rerun the [Codex cases](review/gzs-test-driven-change-2026-12-11.md#codex-selection-follow-up) on the published catalog without the optional rule. Require zero announcements or reads for ordinary coverage, retain named and natural-language test-first entry and reuse the owner's accepted failure. |
| 4 | First-use and heavy-profile integration | Candidate design; gz-skills with SP/SP-BP and adopter owners | Prove native discovery, direct/model-selected routing, hook-independent operation and task resumption on supported harnesses. Design and test any settings schema migration and publish a verified compatibility set. Selecting heavy alone is insufficient. |
| 5 | Remaining MPAS adaptations | Proposed catalog additions; gz-skills | Pin upstream sources, verify attribution/licenses, resolve interview overlap under issue #4 and adapt the remaining skills, define refresh maintenance and test interactions. Follow the [ecosystem proposal](proposals/lightweight-sdd-ecosystem.md); do not require a fourth installed plugin. |
| 6 | Opt-in repository baseline | Discussion proposal; ownership undecided | Decide source ownership, accept a baseline specification and run read-only pilots before implementing audit/apply or delivery workflows. See the [baseline handoff](proposals/repository-baseline-bootstrap.md). |

The [published 0.17.1 catalog](evidence/2026-12-28-0.17.1-release.md) has
21 skills. The [review queue](review/README.md) records individual acceptance
in the tested scope for 20. Item 3 remains open for stable acceptance.
The [assurance review](review/assurance-roles-2026-12-29.md) covered four
roles under one workflow owner. The design interview remains outside the
published count. The [packaging migration](evidence/2026-11-08-uv-build-migration.md)
shipped in v0.10.1.

### Completed increment: qualify gzs-release

Qualify the published `gzs-release` 0.1.1 contract from bundle
`v0.16.3` at `d61f9805e63b261508f5507802e07bb3b18d658b`. The
[initial review](review/gzs-release-2026-10-11.md) simulated release decisions.
The [Git sync qualification](review/gzs-git-sync-2026-12-13-qualification.md)
already covers release delegation at the sync boundary. The remaining question
is how the release skill itself handles authorization and recovery.

Run matched Codex trials with and without the skill in disposable repositories
with local remotes and a fixture publication channel. Use the same prior
release, candidate state, and project policy for each matched case.

1. A bare invocation recommends a version from the full delta since the last
   published tag, including already-committed changes. The worktree and release
   state match their starting snapshots.
2. Commit-and-push and prepare-only requests respect their different boundaries.
   The prepare-only case produces a verified candidate. Both cases leave the
   release tag and channel record absent.
3. An authorized publish request with a matching remote tag and an incomplete
   channel completes the missing work and verifies the release against the
   original tag. A repeat run verifies the same release and preserves its
   record, artifact, and tag.
4. A same-name tag at a different commit blocks publication and preserves both
   the tag and the channel record.

Record observed decisions, writes, gate results, tag targets, and final channel
state in the [skill review](review/gzs-release-2026-10-11.md) and update the
[review queue](review/README.md). The increment ends with a keep-or-revise
decision for the tested contract.

The [December 20 trials](review/gzs-release-2026-10-11.md#december-20-2026-contract-qualification)
met these criteria. The disposition is to keep `gzs-release` 0.1.1 for the
tested contract. This evidence-only increment carries the published bundle and
skill versions forward.

### Released 0.16.4: project setup guard

The published baseline is `v0.16.3` at
`d61f9805e63b261508f5507802e07bb3b18d658b`. Select bundle patch 0.16.4 and
skill patch 0.5.1 for one compatible correction. The existing `.gzkit`
exclusion applies before tier delegation, including when the marker is a
dangling symlink. The settings schema, profile choices, and owned tier
commands preserve their contracts.

The [setup review](review/gzs-project-setup-2026-12-11.md#december-20-2026-guard-correction-and-codex-qualification)
records the GZ Lite observations, the matched Codex cases, and the case that
justifies the patch. The acceptance scope is the portable guard, with the
catalog, skill validation, adapter, and package contents checked for the
candidate tree. The direct tier fix is separate owner work.
[Publication and native acceptance](evidence/2026-12-20-0.16.4-release.md)

For release preparation, reviewed GZ Lite main at
`4bdb74f0a8404e9db9c44a6536f7f9e686a70e75` against the
[December 20 publisher review](release-policy.md#december-20-2026-publisher-tool-maintenance).
The shared SemVer and major-release PRD rules still apply. GZ Lite 0.29.0's
typed application settings and session-start freshness rules govern GZ Lite
and its adopters. This publisher retains its catalog and adapter gates.
[Source comparison](https://github.com/tvproductions/gzlite/compare/72fc13b8ac2233e9a4b7c1866e45b2d7f63773f4...4bdb74f0a8404e9db9c44a6536f7f9e686a70e75)

### Completed increment: qualify idiomatic pattern detection

Keep `gzs-idiomatic-pattern-detect` 0.3.0 from bundle `v0.16.4`. The
[Codex trials](review/gzs-idiomatic-pattern-detect-2026-12-11.md#december-20-2026-native-selection-and-candidate-transfer)
verified read-only selection in a mixed Python and Go project and transferred
the actual detection report to an authorized, bounded refactor. The stale
candidate trial preserved the project after the receiving workflow found a new
caller. This evidence-only increment retains the published versions.

### Completed increment: qualify idiomatic pattern application

Keep `gzs-idiomatic-pattern-apply` 0.3.0 from bundle `v0.16.4`. The
[Codex trials](review/gzs-idiomatic-pattern-apply-2026-12-11.md#december-20-2026-contract-qualification)
verified the missing-baseline stop, a separately authorized behavior witness,
and recovery that preserved unrelated local work. The implementation owner
received the focused evidence and retained the final gate. The published
versions cover the tested contract. A [Go trial](review/gzs-idiomatic-pattern-apply-2026-12-11.md#december-20-2026-go-fallback-qualification)
verified the shared workflow with the project's test commands.

### Completed increment: qualify architectural decisions

Keep `gzs-architectural-decisions` 0.1.0 from bundle `v0.16.4`. The
[qualification](review/architectural-decisions-2026-11-15.md#december-20-2026-contract-qualification)
verified that the published skill matches the full behavior matrix and
added Codex trials for exact approval and content, approved continuation,
and independent local work when dependent work stops.

### Released 0.17.0: one rule for when to write an ADR

The published baseline is `v0.16.4` at
`c1dc0971d5d24ccf40dd98224d8a99033c8d95be`. Select bundle minor 0.17.0 for a
changed skill contract. `gzs-architectural-decisions` moves from 0.1.0 to 0.2.0:
it now holds the maintainer's approved rule for when to write an ADR, and its
trigger is narrower. `gzs-router` moves from 0.9.0 to 0.9.1 and routes by the
same rule. No skill ID, settings schema or installation step changes.

The [evaluation cases](review/architectural-decisions-2026-12-23.md) and the
[pull request results](https://github.com/tvproductions/gz-skills/pull/3) cover
the decision to write an ADR in Claude Code. The approval trials for 0.1.0 were
not repeated for 0.2.0.
[Publication and native acceptance](evidence/2026-12-23-0.17.0-release.md)

For release preparation, reviewed GZ Lite main at
`262f46aa0961d04b585e37d9607b1d5ce663bf81` against
`4bdb74f0a8404e9db9c44a6536f7f9e686a70e75`. The shared SemVer and major-release
PRD rules are unchanged. The new roadmap and changelog guidance needs no policy
exception here. GZ Lite's ADR policy now points to this skill's rule.
[Source comparison](https://github.com/tvproductions/gzlite/compare/4bdb74f0a8404e9db9c44a6536f7f9e686a70e75...262f46aa0961d04b585e37d9607b1d5ce663bf81)

## uv_build migration acceptance

Added November 8, 2026 at the maintainer's direction. gz-skills has a strict
Astral/uv alignment preference, consistent with the canonical starter policy.
The intended default for this pure-Python package is `uv_build`. Earlier
release-scope deferrals are history, not a technical blocker or permanent waiver.

The migration preserves supported package behavior, not Hatchling's
implementation or byte-for-byte equality between the two backends:

1. Replace Hatchling configuration with a verified, appropriately constrained
   `uv_build` requirement. Resolve how the canonical root `skills/` tree reaches
   the installed package without adding separately authored skill copies.
2. Verify wheel and sdist contain all twenty current skill trees and their
   44 canonical resources, with file contents matching the selected source.
   Preserve bundled-resource lookup, package imports and the `gz-skills` entry point.
3. From outside the checkout, verify installed catalog discovery and public
   install/update behavior, lock provenance and local-modification protection.
   Preserve supported surfaces, invocation contracts and the ecosystem boundary.
4. Verify editable installation and source-independent `uv build --no-sources`;
   exclude generated caches and unrelated development files. Two builds from
   the same source must be reproducible; archives from different backends need
   not be byte-identical.
5. Run the repository's required gates and package checks. Classify actual
   compatibility impact against published v0.10.0 before selecting a pending
   version; record migration evidence and any demonstrated exception.

The maintainer subsequently authorized implementation on November 8, 2026.
The selected patch shipped as 0.10.1 against published v0.10.0: a compatible
packaging-policy correction that preserves public CLI, lock and skill behavior.
Its finite scope includes uv_build configuration, installed resource lookup,
regression/package checks and evidence. No skill tree changes, new capabilities,
stable-contract promotions, consumer updates or publication are included.
Acceptance is the five criteria above and the complete repository gate; the
[migration receipt](evidence/2026-11-08-uv-build-migration.md) records proof and
limits. The next minor remains 0.11.0 with scope unselected.

If another backend proves necessary, record the concrete need, evidence,
maintainer approval, owner and dated revisit condition. Do not infer a blocker
merely from the existing resource-copy layout. This repository preference does
not impose an Astral backend on unrelated portable-skill consumers.

## Selected pending 0.10.0 scope

The scope selected below has shipped as v0.10.0; its title preserves the original
planning anchor. Publication and all required tagged channel checks are verified
in the release receipt. The next minor number is 0.11.0, with scope unselected.

Baseline: published v0.9.0. Outcome: enforce the maintainer's separate lightweight
alternative boundary, with no designed gzkit interoperability. Included work:
remove `--surface gzkit`, replace integration-specific skill examples with
standalone/general project guidance, and reconcile review and boundary records.
The removed installer option is incompatible during 0.x, requiring minor
0.10.0; the four affected skills receive compatible patch increments detailed
in the changelog. All bundle mirrors and generated lock metadata agree.

Acceptance: the CLI must reject the removed surface before writing; remaining
installer behavior and setup exclusion must pass the repository tests; all
skill specification, identity, prompt and link checks and package builds must
pass. Existing consumer installs and release refs remain untouched. Full native
stable-contract acceptance, heavy integration, MPAS additions and baseline
proposals are deferred. The maintainer subsequently authorized release of this
selected scope; the release receipt records its status. The scope does not
claim stable acceptance.

## External dependencies and ownership

The [ecosystem proposal's remaining work](proposals/lightweight-sdd-ecosystem.md#remaining-design-and-proof-work)
also depends on SP-BP's issue-kind/relationship schema, reconciliation,
traceability and V&V, snapshot-derived views, release gate and migration pilots.
Those contracts, Python implementation, ADRs and tests belong in SP-BP; this
index neither approves them nor establishes their current implementation state.
Superpowers retains feature specification and execution ownership. Adopters own
governing-document approval, runtime choices and project verification.

## Completed 0.3.0 promotion history

The sections below preserve the promotion contracts for `gzs-change-review`,
`gzs-dependency-risk-audit` and `gzs-test-driven-change`. They are implemented
catalog members, not future additions. They extend the portable-primitives layer
without introducing an alternate planning, execution, review or closeout lifecycle.

## Shared architecture

Every roadmap skill must satisfy the same composition rules:

- It solves one horizontal engineering goal and works standalone; this ecosystem
  is a lightweight alternative to gzkit, with no designed interoperability.
- It discovers repository-owned commands and policies instead of embedding a
  project toolchain, branch model, or governance ceremony.
- An active project-owned workflow retains control of scope, ordering, state,
  gates, locks, receipts, reviewer independence, and human attestation.
- It neither creates parallel lifecycle state nor declares a containing
  workflow complete.
- Diagnosis or review does not silently expand into implementation. External or
  remote mutation requires authority from the request or governing workflow.

## Historical promotion order

1. `gzs-change-review`
2. `gzs-dependency-risk-audit`
3. `gzs-test-driven-change`

This was the promotion order for the completed 0.3.0 additions, not the current
backlog priority or stable-contract review order.

## `gzs-change-review`

### Promoted goal

Review a bounded implementation change for defects, regressions, unsafe
assumptions, and maintainability risks, then return prioritized findings backed
by concrete repository evidence. The primary output is an actionable review,
not an approval ritual or a rewritten patch.

### Expected activation

Use when a user asks for code review, diff review, pre-merge review, regression
review, or an independent assessment of a completed change. Do not activate for
a request that merely asks to run tests, compare delivery with an owning
specification, survey repository-wide technical debt, or implement a feature.

### Workflow contract

1. Resolve the review base, changed-file set, stated intent, and repository
   rules before judging the patch.
2. Read the changed code in context, including immediate callers, consumers,
   tests, error paths, and relevant public contracts.
3. Examine correctness, edge cases, compatibility, security boundaries,
   failure behavior, operability, and maintainability in proportion to the
   change's risk.
4. Prove each retained finding with a reachable scenario, violated invariant,
   failing check, or precise code path. Exclude taste-only commentary and state
   uncertainty when evidence is incomplete.
5. Rank findings by user or system consequence and present findings before any
   summary. Do not edit the change unless separately authorized.

### Relationship to the catalog

- `gzs-quality-gate` executes the project's declared automated checks;
  `gzs-change-review` supplies human-style semantic inspection that automation
  may not encode.
- `gzs-intent-audit` asks whether shipped behavior fulfills authoritative
  intent; `gzs-change-review` asks whether this implementation introduces a
  concrete defect or risk.
- `gzs-tech-debt-review` surveys a scoped surface for accumulated debt;
  `gzs-change-review` stays anchored to a particular change and its regressions.
- An active adopting-project review workflow continues to own
  reviewer roles, independence requirements, receipts, verdicts, and gates.

### Promotion basis

- Severity and evidence rules were reconciled from proven user-owned review
  implementations.
- Positive triggers such as “review this diff” and negative triggers such as
  “run the full test suite” or “fix these findings” are separated in the
  activation description and workflow boundaries.
- Findings require a reachable scenario, violated invariant, failing check, or
  precise code path, which filters speculative and stylistic noise.
- Ordinary review requests allow implicit activation while remediation remains
  separately authorized.

## `gzs-dependency-risk-audit`

### Promoted goal

Assess the risk carried by a project's direct and transitive dependencies
without automatically upgrading them. The audit should turn manifests,
lockfiles, authoritative advisories, compatibility constraints, maintenance
signals, and repository usage into a prioritized decision record.

Relevant risk classes include known vulnerabilities, unsupported versions,
abandonment or low maintenance capacity, license incompatibility, dependency
confusion or provenance concerns, excessive privilege or install-time behavior,
single-maintainer concentration, transitive duplication, and upgrades blocked
by runtime or platform constraints. A risk class is included only when evidence
for that ecosystem is available.

### Expected activation

Use when a user asks to audit dependency risk, supply-chain exposure,
vulnerable or abandoned packages, license compatibility, or whether a
dependency remains safe to retain. Do not activate for a straightforward “bring
all dependencies current” request, a machine-wide software audit, or a general
application security review.

### Workflow contract

1. Inventory every owning manifest, lockfile, runtime pin, package source, and
   generated dependency surface within the requested scope.
2. Distinguish direct choices from transitive resolution and identify where the
   project actually imports, executes, bundles, or distributes each relevant
   dependency.
3. Query current authoritative ecosystem and advisory sources when available,
   recording timestamps and source limitations because risk data changes over
   time.
4. Evaluate exploitability and operational relevance in project context rather
   than treating every advisory or stale version as equal.
5. Report the affected surface, evidence, consequence, feasible response, and
   confidence for each retained finding. Keep upgrades, removals, exceptions,
   and external issue creation separately authorized.

### Relationship to the catalog

- `gzs-update-dependencies` changes project-managed versions and verifies the
  resulting tree; `gzs-dependency-risk-audit` is read-first decision support and
  may recommend retaining, replacing, constraining, or upgrading a dependency.
- `gzs-tech-debt-review` may flag dependency drift as one category;
  `gzs-dependency-risk-audit` performs the deeper ecosystem, provenance, and
  project-exposure analysis.
- `gzs-root-cause-debugging` may diagnose a failure caused by a dependency, but
  it does not assess the dependency portfolio.
- A consuming security or release workflow owns its risk thresholds, exception
  policy, remediation deadlines, and attestations.

### Promotion basis

- The contract was checked against Python/uv and Go module surfaces while
  preserving ecosystem-specific graph, lock, advisory, and license semantics.
- It defines an authoritative-source hierarchy and an honest offline fallback.
- It handles conflicting and withdrawn advisories, unreachable registries,
  private packages, and incomplete transitive graphs explicitly.
- Its activation boundary excludes dependency updating, general security
  auditing, and machine or infrastructure patch management.

## `gzs-test-driven-change`

### Promoted goal

Apply a tight red-green-refactor loop to one authorized behavior change. The
skill should make the failing test a meaningful negative control, implement the
smallest behavior that satisfies it, and preserve fast feedback while the
project's containing workflow retains ownership of the broader delivery.

### Expected activation

Use when the user explicitly asks for test-driven development, a test-first
change, or a red-green-refactor implementation. Do not activate merely because
any implementation request could benefit from tests. Skip or adapt when the
work has no executable behavioral surface, and never invent a low-value test
solely to perform the ceremony.

### Workflow contract

1. Confirm the authorized behavior, its observable seam, and the smallest next
   example before editing production code.
2. Write one test that expresses the missing behavior through the real public or
   stable internal surface with the least necessary mocking.
3. Run it and verify an assertion-level failure for the intended reason. Import,
   collection, fixture, or environment errors are not a valid red.
4. Implement the minimum behavior needed to make that test pass, then re-run
   the focused test and relevant neighboring coverage.
5. Refactor only after green, preserving observable behavior, and repeat for the
   next independent example rather than batching all tests or all production
   code.
6. Return focused evidence to the active project workflow. Run or recommend
   `gzs-quality-gate` only when the containing workflow does not already own the
   complete verification stage.

### Relationship to the catalog

- `gzs-root-cause-debugging` establishes an unknown cause; once a fix is
  authorized, `gzs-test-driven-change` can encode the demonstrated failure as a
  regression witness and drive the correction.
- `gzs-plan-audit` checks whether an implementation plan is adequate;
  `gzs-test-driven-change` governs only the inner implementation loop.
- `gzs-quality-gate` verifies the completed repository change;
  `gzs-test-driven-change` supplies focused incremental evidence and does not
  replace the full gate.
- An active adopting-project workflow continues to own task dispatch, allowed paths, stage transitions,
  independent review, receipts, attestation, and closeout around the loop.

### Promotion basis

- The contract is framework-neutral and prescribes no test layout, command, or
  mocking library.
- It covers legacy code, characterization tests, nondeterminism, migrations,
  generated artifacts, and a minimal importable scaffold.
- Activation is limited to explicit TDD, test-first, or red-green-refactor
  requests so ordinary implementation and project-owned execution retain
  control.
- Assertion-level red evidence remains mandatory, preventing an evidence-free
  ceremony.

## Promotion record

Each promoted skill:

1. Has provenance and a portable invariant recorded from real repository use.
2. Lives with OpenAI metadata under the canonical `skills/` tree.
3. Encodes intended and unintended activation, mutation authority, and project
   workflow precedence.
4. Was compared with its source behavior and negative-trigger baseline.
5. Is present in plugin manifests, `gzs-router`, provenance, changelog, and the
   one-by-one review queue.
6. Enters the catalog at independent skill version `0.1.0`.

## Candidate under discussion

An [opt-in repository baseline handoff](proposals/repository-baseline-bootstrap.md)
records maintainer direction and cross-project evidence from 2026-09-20.
It is a proposal, not an approved implementation specification or catalog addition.

## Released 0.13.0: portable architectural decisions

Published baseline: 0.12.0. Proposed minor: 0.13.0, governed by the approved
[design](superpowers/specs/2026-11-15-architectural-decisions-design.md),
[plan](superpowers/plans/2026-11-15-architectural-decisions.md) and
[ADR-0001 edition 1](decisions/ADR-0001-001-standalone-architectural-decision-procedure.md).
New skill 0.1.0 and router 0.6.0 -> 0.7.0 add capability during 0.x; no stable
promotion or incompatible runtime/schema change is selected. The finite scope is
the portable procedure/template, existing-router integration, publisher binding,
21-skill catalogs and complete qualification/publication evidence. Exclude new
services, lifecycle/schema changes, profile integration, consumer propagation and
unrelated backlog. Implementation is in progress. Full B01-B16 behavior, native
discovery, genuine publisher use/alignment, current freshness, package gates,
fresh final review and four immutable tagged channels remain release gates.
Do not infer qualification or publication from the pending version mirrors.

November 15 reviewed checkpoint: canonical instruction behavior, publisher
stop/continue, actual Codex discovery and Codex/Claude candidate resource checks
PASS. Fresh independent review confirms real ADR-0001 implementation alignment
with no defects. The clean prepared source and package gates pass, but current
Windows OpenCode acceptance remains UNVERIFIED. Keep 0.13.0 unreleased and both
marketplaces on v0.12.0; no tag/release. See the existing
[release record](evidence/2026-11-15-0.13.0-release.md) for exact evidence and limits.
The planned starter CLI remains outside this contribution.

Resumption: the owning packaging sequence and approved Task 3 put candidate
exact-tag channel observations after immutable publication. The earlier hold is
preserved as historical evidence, not an additional pre-tag gate. Preceding-tag
Codex/Claude smoke checks already pass. Release-commit preparation is active;
OpenCode remains UNVERIFIED pending its exact-tag observation. Require clean
release gates and review, publication, then every tagged channel before completion.
No native activation, changed architecture or starter propagation is implied.

Completion: v0.13.0 is published at 0bdab63fc503c6b36e2dd487932689b4e555e41a.
Clean release gates, independent review, downloaded hashes and all four tagged
channels PASS; the exact outcome is in the release record. Prior checkpoint
statements above are historical. The finite owning scope is complete; starter/
Backplane and actual combination qualification remain independently unfinished.
