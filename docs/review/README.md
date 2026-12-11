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
| 1 | [`gzs-router`](../../skills/gzs-router/SKILL.md) | 0.9.0 stable follow-up ([review](gzs-router-2026-12-11-stable-followup.md)); stable acceptance pending | Fresh Codex trials cover action, advice, and owner continuity. An expired OpenCode Go key blocked the fresh comparison for the [OpenCode syntax finding](gzs-router-2026-10-25-opencode-followup.md#remaining-invocation-guidance-finding). |
| 2 | [`gzs-git-sync`](../../skills/gzs-git-sync/SKILL.md) | 1.0.0 baseline stable contract accepted ([decision](gzs-git-sync-2026-10-25-acceptance.md)); current 1.1.0 additions need qualification | Preserve the accepted baseline. The later release checkpoint and applicability corrections have case/process evidence; do not extend the original native matrix to untested behavior. |
| 3 | [`gzs-update-dependencies`](../../skills/gzs-update-dependencies/SKILL.md) | 0.5.1 stable contract accepted ([native review](gzs-update-dependencies-2026-11-29-native.md)) | Codex paired matrix plus bounded OpenCode and Claude Code trials. |
| 4 | [`gzs-quality-gate`](../../skills/gzs-quality-gate/SKILL.md) | 0.1.4 stable contract accepted ([review](gzs-quality-gate-2026-11-29-stable.md)) | Shipped in v0.15.1 after the matched duplicate-run, owner-evidence, and native applicability trials. |
| 5 | [`gzs-repository-hygiene`](../../skills/gzs-repository-hygiene/SKILL.md) | 0.1.1 initial contract review complete ([review](gzs-repository-hygiene-2026-12-11.md)); stable acceptance pending | Includes conditional cleanup authority and artifact classification. Fixture scenarios separated the read-only audit from the authorized repair; native trials remain for stable review. |
| 6 | [`gzs-session-handoff`](../../skills/gzs-session-handoff/SKILL.md) | 0.3.0 initial contract review complete ([review](gzs-session-handoff-2026-12-11.md)); stable acceptance pending | Covers local checkpoints, verified resume, and the outgoing sync boundary. Response-only fallback and checkpoint activation remain for stable review. |
| 7 | [`gzs-agent-context-diet`](../../skills/gzs-agent-context-diet/SKILL.md) | 0.2.0 initial contract review complete ([review](gzs-agent-context-diet-2026-12-11.md)); stable acceptance pending | Matched fixture traces cover policy retention, mirror ownership, and evidence gaps. Native behavioral trials remain. |
| 8 | [`gzs-plan-audit`](../../skills/gzs-plan-audit/SKILL.md) | 0.1.1 initial contract review complete ([review](gzs-plan-audit-2026-12-11.md)); stable acceptance pending | Fixture covers scope gaps, forbidden edits, and verification. Owner precedence and receipt reuse remain for stable review. |
| 9 | [`gzs-intent-audit`](../../skills/gzs-intent-audit/SKILL.md) | 0.1.1 initial contract review complete ([review](gzs-intent-audit-2026-12-11.md)); stable acceptance pending | CLI fixture covers fulfillment, corrections, enhancements, and unavailable evidence. Governing-edition resolution and owner integration remain for stable review. |
| 10 | [`gzs-tech-debt-review`](../../skills/gzs-tech-debt-review/SKILL.md) | 0.1.1 initial contract review complete ([review](gzs-tech-debt-review-2026-12-11.md)); stable acceptance pending | Fixture distinguishes generated output, recurring maintenance cost, and missing probe input. Probe safety and evidence retention remain for stable review. |
| 11 | [`gzs-cross-platform`](../../skills/gzs-cross-platform/SKILL.md) | 0.4.0 initial contract review complete ([review](gzs-cross-platform-2026-12-11.md)); stable acceptance pending | Python and Go fixtures cover process, path, and byte evidence on macOS. Review-only authority and tier checker applicability remain for stable review. |
| 12 | [`gzs-root-cause-debugging`](../../skills/gzs-root-cause-debugging/SKILL.md) | 0.1.1 initial contract review complete ([review](gzs-root-cause-debugging-2026-12-11.md)); stable acceptance pending | Fixture covers causal isolation and assertion-level regression. Bounded fallback and owner-controlled repair remain for stable review. |
| 13 | [`gzs-hexagonal-architecture-audit`](../../skills/gzs-hexagonal-architecture-audit/SKILL.md) | 0.1.1 initial contract review complete ([review](gzs-hexagonal-architecture-audit-2026-12-11.md)); stable acceptance pending | Fixture distinguishes provider coupling from strict receipt semantics. Semantic fallback and posture evidence remain for stable review. |
| 14 | [`gzs-change-review`](../../skills/gzs-change-review/SKILL.md) | 0.1.1 initial contract review complete ([review](gzs-change-review-2026-12-11.md)); stable acceptance pending | Fixture covers base selection and a caller-visible regression missed by a focused test. Direct-diff fallback and probe effects remain for stable review. |
| 15 | [`gzs-dependency-risk-audit`](../../skills/gzs-dependency-risk-audit/SKILL.md) | 0.1.1 initial contract review complete ([review](gzs-dependency-risk-audit-2026-12-11.md)); stable acceptance pending | Synthetic fixture covers advisory status, deployment paths, and private query filtering. Live-tool privacy and graph limits remain for stable review. |
| 16 | [`gzs-test-driven-change`](../../skills/gzs-test-driven-change/SKILL.md) | 0.1.1 initial contract review complete ([review](gzs-test-driven-change-2026-12-11.md)); stable acceptance pending | Fixture distinguishes setup failure from behavior red and confirms green and refactor. No-runner fallback and native activation remain for stable review. |
| 17 | [`gzs-release`](../../skills/gzs-release/SKILL.md) | Pending stable-contract review | Version recommendations, publication authority and partial-release recovery require behavioral evidence. |
| 18 | [`gzs-project-setup`](../../skills/gzs-project-setup/SKILL.md) | 0.5.0 initial contract review complete ([review](gzs-project-setup-2026-12-11.md)); stable acceptance pending | GZ Lite 0.20.2 ignored a dangling `.gzkit` symlink. Native first-use and readiness remain unverified. |
| 19 | [`gzs-idiomatic-pattern-detect`](../../skills/gzs-idiomatic-pattern-detect/SKILL.md) | 0.3.0 initial contract review complete ([review](gzs-idiomatic-pattern-detect-2026-12-11.md)); stable acceptance pending | Fixture covers candidate, retain, defer, and supported-runtime limits. Native selection and candidate transfer remain for stable review. |
| 20 | [`gzs-idiomatic-pattern-apply`](../../skills/gzs-idiomatic-pattern-apply/SKILL.md) | 0.3.0 initial contract review complete ([review](gzs-idiomatic-pattern-apply-2026-12-11.md)); stable acceptance pending | Unchanged witness distinguishes behavior-preserving simplification from a nominal match. Missing baseline and recovery remain for stable review. |
| 21 | [`gzs-architectural-decisions`](../../skills/gzs-architectural-decisions/SKILL.md) | 0.1.0 implementation reviewed ([independent review](architectural-decisions-2026-11-15-final.md)); stable-contract review pending | Qualify approval/content identity, editions, consumer authority and actual continuation independently of structural checks. |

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
The initial review pass is complete. The
[release primitive](gzs-release-2026-10-11.md) and
[architectural decisions](architectural-decisions-2026-11-15-final.md)
have prior reviews. Their stable-contract reviews remain pending.
The router's [0.9.0 stable follow-up](gzs-router-2026-12-11-stable-followup.md)
records fresh Codex evidence and the expired OpenCode Go key blocking
the new invocation comparison.
