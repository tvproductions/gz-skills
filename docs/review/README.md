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
| 1 | [`gzs-router`](../../skills/gzs-router/SKILL.md) | 0.6.0 workflow-entry review ([cases](adopter-workflows-2026-11-14.md)); stable acceptance pending | Historical [0.5.1 inference](gzs-router-2026-10-25-opencode-followup.md) covers orientation, not the new action contract. Qualify standalone/complementary behavior and invocation robustness before stable acceptance. |
| 2 | [`gzs-git-sync`](../../skills/gzs-git-sync/SKILL.md) | 1.0.0 baseline stable contract accepted ([decision](gzs-git-sync-2026-10-25-acceptance.md)); current 1.1.0 additions need qualification | Preserve the accepted baseline. The later release checkpoint and applicability corrections have case/process evidence; do not extend the original native matrix to untested behavior. |
| 3 | [`gzs-update-dependencies`](../../skills/gzs-update-dependencies/SKILL.md) | 0.5.1 stable contract accepted ([native review](gzs-update-dependencies-2026-11-29-native.md)) | Codex paired matrix plus bounded OpenCode and Claude Code trials. |
| 4 | [`gzs-quality-gate`](../../skills/gzs-quality-gate/SKILL.md) | 0.1.4 stable contract accepted ([review](gzs-quality-gate-2026-11-29-stable.md)) | Shipped in v0.15.1 after the matched duplicate-run, owner-evidence, and native applicability trials. |
| 5 | [`gzs-repository-hygiene`](../../skills/gzs-repository-hygiene/SKILL.md) | 0.1.1 initial contract review complete ([review](gzs-repository-hygiene-2026-12-11.md)); stable acceptance pending | Includes conditional cleanup authority and artifact classification. Fixture scenarios separated the read-only audit from the authorized repair; native trials remain for stable review. |
| 6 | [`gzs-session-handoff`](../../skills/gzs-session-handoff/SKILL.md) | Pending | Explicit continuity workflow with durable artifact choices. |
| 7 | [`gzs-agent-context-diet`](../../skills/gzs-agent-context-diet/SKILL.md) | Pending | Changes persistent agent context and generated surfaces. |
| 8 | [`gzs-plan-audit`](../../skills/gzs-plan-audit/SKILL.md) | Pending | Defines pre-implementation alignment evidence. |
| 9 | [`gzs-intent-audit`](../../skills/gzs-intent-audit/SKILL.md) | Pending | Defines post-delivery fulfillment evidence. |
| 10 | [`gzs-tech-debt-review`](../../skills/gzs-tech-debt-review/SKILL.md) | Pending | Must distinguish evidenced risk from preference. |
| 11 | [`gzs-cross-platform`](../../skills/gzs-cross-platform/SKILL.md) | Pending | Review shared portability checks and language-specific evidence. |
| 12 | [`gzs-root-cause-debugging`](../../skills/gzs-root-cause-debugging/SKILL.md) | Pending | First horizontal primitive explicitly composed beneath project-owned workflows. |
| 13 | [`gzs-hexagonal-architecture-audit`](../../skills/gzs-hexagonal-architecture-audit/SKILL.md) | Pending | Read-only architecture analysis must remain helpful, language-aware, and distinct from plan and intent audits. |
| 14 | [`gzs-change-review`](../../skills/gzs-change-review/SKILL.md) | Pending | Must prioritize concrete defects without duplicating intent audit, debt review, or project-owned approval. |
| 15 | [`gzs-dependency-risk-audit`](../../skills/gzs-dependency-risk-audit/SKILL.md) | Pending | Current external evidence, private-package handling, and ecosystem differences need realistic review. |
| 16 | [`gzs-test-driven-change`](../../skills/gzs-test-driven-change/SKILL.md) | Pending | Explicit activation must preserve a meaningful red while adapting to difficult behavioral seams. |
| 17 | [`gzs-release`](../../skills/gzs-release/SKILL.md) | Pending stable-contract review | Version recommendations, publication authority and partial-release recovery require behavioral evidence. |
| 18 | [`gzs-project-setup`](../../skills/gzs-project-setup/SKILL.md) | Pending | Review first-use selection, preservation of settings, gzkit exclusion, promotion boundaries and honest heavy-readiness claims. |
| 19 | [`gzs-idiomatic-pattern-detect`](../../skills/gzs-idiomatic-pattern-detect/SKILL.md) | Pending | Review concrete candidate evidence, project-version policy and read-only scope without requiring an external scanner or corpus. |
| 20 | [`gzs-idiomatic-pattern-apply`](../../skills/gzs-idiomatic-pattern-apply/SKILL.md) | Pending | Review one authorized refactor with before/after behavior evidence, project-owned gates and preserved architecture boundaries. |
| 21 | [`gzs-architectural-decisions`](../../skills/gzs-architectural-decisions/SKILL.md) | Pending stable-contract review | Qualify approval/content identity, editions, consumer authority and actual continuation independently of structural checks. |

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

The `gzs-git-sync` 1.0.0 baseline review is complete. Its current additions still
need behavioral evidence. The `gzs-update-dependencies` 0.5.1 native review
records the bounded stable-contract decision across the supported harnesses.
The [pre-implementation applicability correction](gate-applicability-2026-11-13.md)
adds a bounded static case review for Git sync and quality gate; it does not
extend the historical native execution evidence or accept quality gate as stable.
The next skill without an initial review is `gzs-session-handoff`.
The router's provider blocker is
resolved; its remaining invocation-guidance finding precedes stable acceptance.
