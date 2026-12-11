# Repository hygiene review handoff

## Resume point

The initial review of `gzs-repository-hygiene` 0.1.1 is complete and
recorded. If the maintainer continues the review queue, the next initial
review is `gzs-session-handoff`. Read its skill, provenance, and the
review-queue entry before starting. A fresh request determines the review
scope; seek it when absent. The expected observable result is a review
record under `docs/review/` and an updated queue status.

[Review record](../review/gzs-repository-hygiene-2026-12-11.md) ·
[Review queue](../review/README.md) ·
[Skill](../../skills/gzs-session-handoff/SKILL.md) ·
[Provenance](../origins.md#gzs-session-handoff)

The hygiene review left two clarification findings for that skill's future
stable review: the undeclared quality-gate fallback and the
activation-to-authority relationship for "maintenance" requests. They are
recorded in the review and require no immediate action. The router's
invocation-guidance findings also remain open from earlier work.

## Observed state

- On December 11, 2026 at 07:43:32 UTC the worktree was on `main` at
  `184065ae65570b6d137779ca9ac5e4c5fe755cd3`, matching `origin/main` with
  zero outgoing commits. The review record and the queue/roadmap updates
  were uncommitted; this save point commits them together with this
  handoff. Locate it with
  `git log -1 -- docs/handoffs/20261211T074332Z-hygiene-review-handoff.md`.
- The catalog check returned `[]` using GZ Lite 0.20.2 from the published
  `v0.20.2` tag, and both OpenCode adapter tests passed on the same
  content before this save point. The paired-scenario fixture was
  disposable and was removed after the review.
- No bundle or skill version is pending. Per the standing policy, this
  documentation-only sync requires no release.
  [Versioning](../../AGENTS.md#versioning-and-provenance)

## Authority

The maintainer requested a fresh handoff and Git sync. The standing
repository sync policy authorizes the commit and push of this
save point; no release is due because no version change is pending.
[Repository instructions](../../AGENTS.md#session-continuity)
