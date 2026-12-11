# Catalog review and router follow-up handoff

## Resume point

The initial review pass across all 21 skills is complete. The first open
stable-contract item is the router 0.9.0 OpenCode invocation comparison.
The running OpenCode 2.5.1 client showed Go connected and selected
`opencode-go/hy4`. The isolated retry with the selected Go account
returned HTTP 401 and `api_key_expired` before any model answer. The
previous paired Kimi trials returned the same authentication error.
[Review queue](../review/README.md) ·
[Router follow-up](../review/gzs-router-2026-12-11-stable-followup.md#opencode-invocation-evidence)

First verify the current Go connection if the maintainer has refreshed it.
Then run the two advice-only cases in disposable projects with the
released router and Git sync skill text, synthetic prompts, and a limited
environment. Compare the recommendation with and without native syntax
evidence. The expected evidence is a supported invocation or a native
discovery step, with no destination execution or project mutation. If Go
still rejects authentication, leave the model comparison unverified and
record the blocker. If the queue continues while this is blocked,
`gzs-git-sync` 1.1.0 has a separate reviewable qualification gap beyond
its accepted 1.0.0 baseline.
[Git sync baseline review](../review/gzs-git-sync-2026-10-25-acceptance.md)

## Observed state

- On December 11, 2026 at 10:49:50 UTC, `main` and fetched
  `origin/main` both pointed to
  `4186a27ddff79c6d0d7ca57c0cdbcb05a280626d`, with zero outgoing and
  incoming commits. The worktree contained the review documents, queue,
  and roadmap changes for this save point. The commit containing this
  handoff is discoverable with
  `git log -1 -- docs/handoffs/20261211T104950Z-catalog-review-and-router.md`.
- The new records complete the initial pass. The router follow-up adds
  fresh Codex evidence for standalone review, advice without Git
  mutation, and continuation under an active Superpowers owner. It keeps
  stable acceptance pending for OpenCode invocation guidance.
  [Roadmap](../roadmap.md#current-backlog) · [Router follow-up](../review/gzs-router-2026-12-11-stable-followup.md)
- The setup review found that GZ Lite 0.20.2 initialized settings alongside
  a dangling `.gzkit` symlink even though the portable manual procedure
  blocks any `.gzkit` entry. The discrepancy belongs to the GZ Lite tier
  command. It remains open and the settings contract is unchanged.
  [Setup review](../review/gzs-project-setup-2026-12-11.md#findings-before-stable-review)
- During the reviews, GZ Lite 0.20.2 returned `[]`, the two adapter tests
  passed with Node 26.15.0, and Agent Skills validator 0.1.1 accepted all
  21 skills. The publisher gates also apply to this save point.
- Published `v0.16.0` at
  `cc58fd8f50b456f5ea2dca385a3d78147f8fd4f5` is still the version
  baseline. The skills, version manifests, and changelog match it.
  This documentation sync has no pending release.
  [Release record](../evidence/2026-12-10-0.16.0-release.md)

## Authority

The maintainer requested a fresh handoff and Git sync. Earlier in this
session the maintainer authorized sending the published `v0.16.0` router
and Git sync materials and synthetic prompts to OpenCode Go in a scoped
environment for the comparison. The trial left global client state and
the Go credential in place. Use that scope when resuming the same
comparison. A credential update, a change to a shipped skill, or a
stable-contract decision is separate from this documentation sync.
[Repository instructions](../../AGENTS.md#session-continuity)
