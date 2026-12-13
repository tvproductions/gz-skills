# Resume the stable-contract queue after the 0.16.3 checkpoint

## Resume point

Verify the 0.16.3 release and tagged channel evidence before relying on the
bundle. If publication stopped partway, compare the remote tag, GitHub release,
marketplace index, and install evidence with the
[publication sequence](../packaging.md#publish-a-bundle). Resume at the first
unmet gate. A tag already published at a different commit requires a maintainer
decision.

After release closeout, the [review queue](../review/README.md) identifies
[`gzs-release`](../review/gzs-release-2026-10-11.md) as the next unstarted
stable qualification. If review work resumes there, start with the prior
release fixture and the 0.16.3 evidence. Verify version recommendations,
publication authority, and recovery from a partial release in disposable
repositories. Keep the review advisory and leave promotion and production
publication to their owning decisions.

The [`gzs-test-driven-change` 0.1.2 review](../review/gzs-test-driven-change-2026-12-11.md#candidate-012-qualification)
has a separate unresolved picker decision. Codex initially selected the skill
for an ordinary implementation with tests, then returned to the normal
workflow. In a disposable control, explicit-only picker policy also prevented
natural-language test-first requests from selecting the skill. The candidate
retains natural-language selection, and stable acceptance remains pending.
Changing that invocation contract requires a selected policy and version.

## Checkpoint and authority

- At 2026-12-13 21:43:32 UTC, local `main` and fetched `origin/main` matched
  at `9bc698ad9b76329e3c5f58ea12d4e28fc46dd735`, with zero incoming or outgoing
  commits. The staged diff was empty. The worktree held the ten compatible
  skill corrections and their review records for the 0.16.3 candidate. Nine
  stable contracts were accepted and the test-driven skill's execution paths
  were verified. The [changelog](../../CHANGELOG.md) records the patch scope.
- The prior published tag
  [v0.16.2](https://github.com/tvproductions/gz-skills/releases/tag/v0.16.2)
  resolves to `a16178af1646932bb39c8960226807a2c40c136d`. At this checkpoint
  neither the remote v0.16.3 tag nor its GitHub release existed.
- The maintainer requested a fresh handoff and Git sync. The
  [standing release policy](../../AGENTS.md#versioning-and-provenance)
  authorizes publication of the selected patch and disposable channel
  acceptance. Consumer propagation and public-directory or registry
  publication have separate ownership.
- The reviewed GZ Lite main revision was
  [`6f59f3e87a43e491f849c9fcae851f0fa7c06ed9`](https://github.com/tvproductions/gzlite/tree/6f59f3e87a43e491f849c9fcae851f0fa7c06ed9).
  Its versioning contract classifies compatible corrections as patches.
  Its adopter-verifier changes concern nested Python fixtures and archived
  Markdown. The publisher uses the catalog check and adapter test under its
  [policy binding](../release-policy.md). No policy exception was needed.

## Verification

Before saving this handoff, GZ Lite 0.23.0 at
`30427c5581e51d98cb6811907b911dd8a189d034` returned an empty catalog findings
list. Both Node adapter tests passed. Agent Skills reference validation
passed for 21 skills, including matching directories, invocation prompts,
and relative file links. The [review queue](../review/README.md) links the
behavioral evidence and qualifications. Release checks on the exact source
commit and tagged native acceptance were pending at this observation.

## Release closeout

[`v0.16.3`](https://github.com/tvproductions/gz-skills/releases/tag/v0.16.3)
was published from `d61f9805e63b261508f5507802e07bb3b18d658b`.
The [release record](../evidence/2026-12-13-0.16.3-release.md) documents
matching source and package contents, marketplace index
`8abfab0abaf5e03fcdabd3a98fe176e722dd49b0`, and accepted tagged installs.
