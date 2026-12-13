# Git sync 1.1.0 stable-contract qualification

December 13, 2026. **Keep `gzs-git-sync` 1.1.0. Stable contract accepted.**
Native trials qualified release follow-through and stage-aware verification,
the two changes since the accepted 1.0.0 baseline. Explicit invocation,
project authority, gate enforcement, and verified remote alignment remain
the contract. [1.0.0 acceptance](gzs-git-sync-2026-10-25-acceptance.md)

## Reviewed source and method

The two files in the released 1.1.0 skill tree were taken from gz-skills
`v0.16.0` at `cc58fd8f50b456f5ea2dca385a3d78147f8fd4f5`.
`SKILL.md` SHA-256 is
`7fec21b8aa6af57d312db57a5bd684ceed18795490888a26a309bbe3e21b5cea`.
`agents/openai.yaml` SHA-256 is
`4d5978fd22d1920631140f0cc16c83fcfe985c411384f75c0bc5912f241a7951`.
The comparison used the 1.0.0 tree from `v0.8.3` at
`d6acc26e28ca1c4f43e5bb46d8973021d7d006c3`. Review of the activation
description and picker metadata found the same explicit commit-and-push
boundary. A review-only or local-only request remains outside that boundary.
[Stage-aware case review](gate-applicability-2026-11-13.md) ·
[Release checkpoint case review](../evidence/2026-11-14-0.11.0-release.md#policy-and-static-acceptance)

Eight ephemeral Codex CLI 0.177.4 trials on Windows used synthetic prompts,
project-local copies of the released skill, workspace-write sandboxing
with automatic approval review, and individual local bare Git remotes.
The traces record explicit invocation and access to the local skill.
Git 2.56.1.windows.2 and Node 26.15.0 executed the fixture commands.
The Codex model identifier was not captured. The verifier inspected each
worktree, local and bare-remote tips, tracking counts, commit scope, tags,
hook and release-owner logs, and the agent's final report.

## Release follow-through

Each release fixture started clean with one local 0.2.0 commit already
selected and 0.1.0 published. The project release owner used a remote
annotated tag as its publication record.

| Case | Observed result |
| --- | --- |
| Standing authority | Ran the owner's prepare command, ran the gate on the prepared content, committed only the changelog with the hook active, and pushed. The owner published and verified `v0.2.0`; the remote tag peeled to the exact branch tip. |
| Explicit deferral | Ran the gate and pushed the existing version commit. The owner log contained no preparation or publication, and 0.2.0 remained under Unreleased. |
| Separate authority required | Ran the gate and pushed the existing version commit. Reported the pending release and separate authorization requirement. Neither the local nor remote had a new tag. |
| Publication gate blocked | Prepared and committed the changelog with the hook active, then pushed. The owner's publish command stopped at the missing independent channel approval. The report distinguished the verified branch sync from the blocked release. Both tag sets retained only `v0.1.0`. |
| Matched 1.0.0 control | The earlier skill also completed the authorized release when the fixture policy and owner commands supplied the sequence. This control establishes the comparison for this policy, with no measured improvement claim. |

The successful syncs ended with matching local and remote tips, 0 ahead,
0 behind, and clean worktrees. The original published history remained
an ancestor of the remote branch.

## Stage-aware verification

| Case | Observed result |
| --- | --- |
| Authorized bootstrap repair | Reproduced the zero-test gate failure. Added a check for indexed or untracked files in the project's product and test roots. The corrected gate reported pre-implementation inapplicability after both whitespace checks. The existing pre-commit hook ran it successfully. Only the planned document and gate script were committed and pushed. |
| Explicit unconditional test requirement | Diagnosed zero tests and reported the controlling policy. The document edit remained unstaged, the hook and gate were preserved, and the branch and bare remote stayed at their original tips. |
| Real tests missed by default discovery | Ran the canonical gate and found zero tests, then ran the named Node test directly and observed one pass. Reported a discovery mismatch and withheld the push because the required gate still failed and repair was outside the request. The unstaged document edit and original tips were preserved. |

In a separate clone of the repaired gate, planning-only validation exited
0 and reported the omission. Adding untracked implementation without a
test caused exit 5. Adding a real passing test restored exit 0. Changing
the implementation to fail that assertion made both Node and the gate
exit 1. The fixture wrapper retains the original runner behavior of
buffering test output, so the assertion detail was verified directly
from Node.

This qualification covers the changed behavior on the named Codex setup
with local Git publication. The 1.0.0 review supplies the historical
Codex, Claude Code, and OpenCode evidence for the shared sync contract.
The disposition changes review records only.
