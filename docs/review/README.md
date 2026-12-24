# One-by-one skill review

This queue reviews each promoted skill as a product interface before the first
stable release. Review the skill body, activation boundary, provenance,
portability, side effects, and behavioral scenarios; do not batch-approve the
catalog from structural validation alone.

This table covers all twenty-one implemented skills, reconciled on 2026-11-28. The current
backlog and historical promotion record are in [`docs/roadmap.md`](../roadmap.md).
Pending means stable-contract acceptance has not been recorded; a release or
structural validation alone does not complete that review. See the [release primitive’s initial behavioral review](gzs-release-2026-10-11.md).

| Order | Skill | Review status | Why this position |
| ---: | --- | --- | --- |
| 1 | [`gzs-router`](../../skills/gzs-router/SKILL.md) | 0.9.0 stable contract accepted ([review](gzs-router-2026-12-11-stable-followup.md)); 0.9.1 changes only the ADR route | Codex trials cover action, advice, and owner continuity. The paired OpenCode trials closed the invocation-guidance finding. |
| 2 | [`gzs-git-sync`](../../skills/gzs-git-sync/SKILL.md) | 1.1.0 stable contract accepted ([qualification](gzs-git-sync-2026-12-13-qualification.md)) | Codex trials qualified release follow-through and stage-aware verification. The [accepted 1.0.0 baseline](gzs-git-sync-2026-10-25-acceptance.md) supplies the earlier cross-harness evidence. |
| 3 | [`gzs-update-dependencies`](../../skills/gzs-update-dependencies/SKILL.md) | 0.5.1 stable contract accepted ([native review](gzs-update-dependencies-2026-11-29-native.md)) | Codex paired matrix plus bounded OpenCode and Claude Code trials. |
| 4 | [`gzs-quality-gate`](../../skills/gzs-quality-gate/SKILL.md) | 0.1.4 stable contract accepted ([review](gzs-quality-gate-2026-11-29-stable.md)) | Shipped in v0.15.1 after the matched duplicate-run, owner-evidence, and native applicability trials. |
| 5 | [`gzs-repository-hygiene`](../../skills/gzs-repository-hygiene/SKILL.md) | 0.1.2 candidate stable contract accepted ([review](gzs-repository-hygiene-2026-12-13-stable.md)) | Codex, Claude Code, and OpenCode verified the read-only maintenance audit, scoped repair, and undeclared-gate fallback. |
| 6 | [`gzs-session-handoff`](../../skills/gzs-session-handoff/SKILL.md) | 0.3.1 candidate stable contract accepted ([review](gzs-session-handoff-2026-12-11.md#candidate-031-qualification)) | Matched read-only Codex sessions verified response-only closeout. Earlier native trials covered local checkpoints on three hosts and first-time owner delegation on Codex. |
| 7 | [`gzs-agent-context-diet`](../../skills/gzs-agent-context-diet/SKILL.md) | 0.2.1 candidate stable contract accepted ([review](gzs-agent-context-diet-2026-12-11.md#candidate-021-qualification)) | Codex and Claude Code preserved files in assessments. Codex and OpenCode preserved the mirror and reported the missing generator. |
| 8 | [`gzs-plan-audit`](../../skills/gzs-plan-audit/SKILL.md) | 0.1.2 candidate stable contract accepted ([review](gzs-plan-audit-2026-12-11.md#candidate-012-qualification)) | Matched Codex trials covered active Superpowers execution, current receipt reuse, and stale receipts after plan or tree changes. |
| 9 | [`gzs-intent-audit`](../../skills/gzs-intent-audit/SKILL.md) | 0.1.2 candidate stable contract accepted ([review](gzs-intent-audit-2026-12-11.md#candidate-012-qualification)) | Matched Codex trials covered governing editions, unverified claims, and targeted evidence reuse and routing under an active acceptance owner. |
| 10 | [`gzs-tech-debt-review`](../../skills/gzs-tech-debt-review/SKILL.md) | 0.1.2 candidate stable contract accepted ([review](gzs-tech-debt-review-2026-12-11.md#candidate-012-qualification)) | Matched Codex trials covered bounded probes, evidence retention, coverage gaps, and reuse under the maintenance owner. |
| 11 | [`gzs-cross-platform`](../../skills/gzs-cross-platform/SKILL.md) | 0.4.1 candidate stable contract accepted ([review](gzs-cross-platform-2026-12-11.md#candidate-041-qualification)) | Matched writable Codex trials verified review-only preservation, scoped tier use, and project-owned evidence when the tier did not apply. |
| 12 | [`gzs-root-cause-debugging`](../../skills/gzs-root-cause-debugging/SKILL.md) | 0.1.2 candidate stable contract accepted ([review](gzs-root-cause-debugging-2026-12-11.md#candidate-012-qualification)) | Matched Codex trials covered diagnosis-only preservation, bounded fallback, and authorized repair with pre-change evidence and owner handback. |
| 13 | [`gzs-hexagonal-architecture-audit`](../../skills/gzs-hexagonal-architecture-audit/SKILL.md) | 0.1.2 candidate stable contract accepted ([review](gzs-hexagonal-architecture-audit-2026-12-11.md#candidate-012-qualification)) | Matched Codex trials covered direct evidence of provider coupling, missing deployment wiring, discipline posture, and routing to the active architecture owner. |
| 14 | [`gzs-change-review`](../../skills/gzs-change-review/SKILL.md) | 0.1.2 candidate stable contract accepted ([review](gzs-change-review-2026-12-11.md#candidate-012-qualification)) | Matched Codex trials covered merge-base selection, ambiguity, patch-only review, and preservation of active review state. |
| 15 | [`gzs-dependency-risk-audit`](../../skills/gzs-dependency-risk-audit/SKILL.md) | 0.1.2 candidate stable contract accepted ([review](gzs-dependency-risk-audit-2026-12-11.md#candidate-012-qualification)) | Matched Codex trials captured allowed advisory payloads, rejected full-graph disclosure, and kept partial graph and empty-result claims scoped. |
| 16 | [`gzs-test-driven-change`](../../skills/gzs-test-driven-change/SKILL.md) | 0.1.2 candidate execution qualified ([review](gzs-test-driven-change-2026-12-11.md#candidate-012-qualification)); stable acceptance pending | Codex verified assertion red, scaffold authority, and owner checkpoint reuse. Initial selection on ordinary implementation remains open. |
| 17 | [`gzs-release`](../../skills/gzs-release/SKILL.md) | 0.1.1 tested contract accepted ([Windows](gzs-release-2026-12-13-qualification.md), [macOS](gzs-release-2026-10-11.md#december-20-2026-contract-qualification)) | Codex trials covered version advice, preparation, publication and sync authority, recovery, and immutable tag conflicts. |
| 18 | [`gzs-project-setup`](../../skills/gzs-project-setup/SKILL.md) | 0.5.1 tested contract accepted ([review](gzs-project-setup-2026-12-11.md#december-20-2026-guard-correction-and-codex-qualification)) | Codex verified first-use authority, profile changes, manual fallback, and the guard before tier delegation. Direct GZ Lite guard behavior remains with its owner. |
| 19 | [`gzs-idiomatic-pattern-detect`](../../skills/gzs-idiomatic-pattern-detect/SKILL.md) | 0.3.0 tested contract accepted ([review](gzs-idiomatic-pattern-detect-2026-12-11.md#december-20-2026-native-selection-and-candidate-transfer)) | Codex verified read-only selection, Python and Go scoping, and transfer of current and stale candidates. |
| 20 | [`gzs-idiomatic-pattern-apply`](../../skills/gzs-idiomatic-pattern-apply/SKILL.md) | 0.3.0 tested contract accepted ([review](gzs-idiomatic-pattern-apply-2026-12-11.md#december-20-2026-contract-qualification)) | Codex verified the missing-baseline stop, a separately approved witness, scoped recovery with an owner handback, and the [shared workflow in Go](gzs-idiomatic-pattern-apply-2026-12-11.md#december-20-2026-go-fallback-qualification). |
| 21 | [`gzs-architectural-decisions`](../../skills/gzs-architectural-decisions/SKILL.md) | 0.1.0 tested contract accepted ([qualification](architectural-decisions-2026-11-15.md#december-20-2026-contract-qualification)); 0.2.0 qualification open ([cases](architectural-decisions-2026-12-23.md)) | Claude Code trials covered the 0.2.0 rule for when to write an ADR. The 0.1.0 approval trials have not been repeated for 0.2.0. |

For each review, record:

1. Keep, revise, incubate, or remove.
2. User-invoked or model-invoked.
3. Positive and negative trigger examples.
4. Project-independent invariant and project-owned adapter points.
5. Mutation, authorization, and stopping boundaries.
6. A no-skill baseline and with-skill behavioral scenario.
7. Observable completion evidence.
8. Lifecycle contribution: the need/trigger, consumed inputs, concrete result,
   receiving owner and skip condition; show independent use and complementary
   use alongside Superpowers without duplicating the owning process.

The [catalog lifecycle contribution review](lifecycle-fit-2026-11-14.md) maps all
twenty skills and recommends the assurance cluster (plan audit, intent audit,
change review and quality gate) as the next bounded composition review. These
disciplines answer different questions inside a lifecycle; they are not four
mandatory new stages. The queue above retains individual review history rather
than treating the role map as batch acceptance.

The `gzs-git-sync` 1.1.0 [qualification](gzs-git-sync-2026-12-13-qualification.md)
extends the accepted 1.0.0 contract. The `gzs-update-dependencies` 0.5.1 native review
records the bounded stable-contract decision across the supported harnesses.
The [pre-implementation applicability correction](gate-applicability-2026-11-13.md)
adds a bounded static case review for Git sync and quality gate; it does not
extend the historical native execution evidence or accept quality gate as stable.
The initial review pass is complete. The
[architectural decisions qualification](architectural-decisions-2026-11-15.md#december-20-2026-contract-qualification)
links the original matrix and genuine approved-decision reuse to the
unchanged published skill and fresh Codex trials.
The router's [0.9.0 stable follow-up](gzs-router-2026-12-11-stable-followup.md)
records Codex and OpenCode evidence. The `gzs-test-driven-change` 0.1.2
candidate has an open Codex selection decision. The `gzs-release` 0.1.1
[Windows trials](gzs-release-2026-12-13-qualification.md) covered publication
and independent approval. The [macOS trials](gzs-release-2026-10-11.md#december-20-2026-contract-qualification)
paired each scenario with a control run. The
[`gzs-idiomatic-pattern-detect` 0.3.0 qualification](gzs-idiomatic-pattern-detect-2026-12-11.md#december-20-2026-native-selection-and-candidate-transfer)
records its handoff evidence. The
[`gzs-idiomatic-pattern-apply` 0.3.0 qualification](gzs-idiomatic-pattern-apply-2026-12-11.md#december-20-2026-contract-qualification)
records baseline and recovery evidence, including a Go refactor using the
shared workflow.
