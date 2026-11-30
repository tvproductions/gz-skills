# Quality gate patch release handoff

Observed November 30, 2026 at 01:22:09 UTC on `main` in the gz-skills
publisher checkout. Before the receipt commit, local and remote `main`
pointed to marketplace index `75372b73f8c8aaf840310755984b8b8c525e2a91`.
Locate the save point with `git log -1 -- docs/handoffs/20261130T012209Z-quality-gate-patch-release.md`.

## Resume point

`gzs-repository-hygiene` is next for an initial review. Read its skill,
provenance, and review-queue entry. Trace when the skill uses project hygiene
checks and when cleanup requires separate authority. Record intended and
excluded triggers, a paired scenario, and observable preservation of
user-owned files and local changes. A future review or promotion takes its
authority from the maintainer's request.
[Skill](../../skills/gzs-repository-hygiene/SKILL.md)
· [Provenance](../origins.md#gzs-repository-hygiene)
· [Review queue](../review/README.md)

## Completed state

The maintainer requested the 0.15.1 publication, this handoff and Git sync.
`v0.15.1` was published at `217ae5eca2817b21c7668093929c9848b5ec60d8`. The
exact-source gates passed. Codex, Claude Code, OpenCode, and GZ Lite each
verified the release source in a disposable fixture. The release record
holds the annotated tag, source archive, index commit and installation
evidence. [Release record](../evidence/2026-11-29-0.15.1-release.md)

The quality-gate 0.1.4 and dependency-update 0.5.1 stable-contract decisions
are recorded in their reviews. A future 1.0.0 promotion follows the major
release process. GitHub listed zero open issues and zero open PRs at the
release check. The roadmap tracks the remaining work.
[Quality gate review](../review/gzs-quality-gate-2026-11-29-stable.md)
· [Dependency update review](../review/gzs-update-dependencies-2026-11-29-native.md)
· [Backlog](../roadmap.md#current-backlog)

Publisher verification uses GZ Lite 0.14.1. That tier release selects
gz-skills v0.15.0 for its adopter bundle. Selection of v0.15.1 by the tier or
existing consumer projects is a separate owner decision. [GZ Lite release](https://github.com/tvproductions/gzlite/releases/tag/v0.14.1)
