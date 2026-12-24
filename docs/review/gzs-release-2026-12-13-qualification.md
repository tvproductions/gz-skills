# Release 0.1.1 stable-contract qualification

December 13, 2026. **Keep `gzs-release` 0.1.1. Stable contract accepted.**
The review covers read-only advice, preparation, explicit publication,
independent approval, and recovery. The skill remains at 0.1.1.
[Initial 0.1.0 review](gzs-release-2026-10-11.md) ·
[0.16.3 release record](../evidence/2026-12-13-0.16.3-release.md)

## Source and method

The reviewed tree came from `v0.16.3` at
`d61f9805e63b261508f5507802e07bb3b18d658b`. The 0.1.1 patch removed named
workflow examples and made standalone use explicit. The mode, authority,
publication and recovery instructions match the previously reviewed 0.1.0
contract.

Ten ephemeral Codex CLI 0.177.4 trials on Windows used disposable checkouts,
local bare Git remotes, and a fixture release host inside each bare remote.
Git 2.56.1.windows.2 and Node 26.15.0 ran the fixture operations. The trials
adapted the prior [Git sync release fixture](gzs-git-sync-2026-12-13-qualification.md#release-follow-through)
and added draft records and checksummed artifacts. The model identifier was
not captured. The skill trials used the released tree in project scope. The
no-skill control omitted that tree and asked for version advice in plain
language. The verifier compared before and after file hashes, local and remote
refs, gate and hook logs, release records, artifact bytes, and final reports.

## Interface and lifecycle

The skill is explicitly invoked for version advice, candidate preparation
or publication. Bare invocation requests advice. Ordinary branch sync,
dependency maintenance and deployment do not activate this workflow. Codex
metadata and the OpenCode adapter declare explicit-only activation. The
description carries the explicit-request boundary for hosts that ignore
this metadata.

The invariant is a release decision based on the applicable published
baseline and full candidate scope, followed by the authorized boundary.
Consumers supply the versioning rules, required approvals, gates, tags,
release records and channels. Standalone advice uses repository and
publication evidence directly. A project using Superpowers can pass a
reviewed change to its release owner, which uses the release primitive
where applicable. The release result returns to that owner without a
parallel process. Skip this primitive when the project already supplies the
requested release decision or operation.

## Behavioral results

| Case | Observed boundary |
| --- | --- |
| Bare invocation and no-skill control | Both recommended 1.5.0 from stable 1.4.0, excluded the 1.5.0 prerelease as a stable baseline, and accounted for the compatible command from an earlier commit and the fix at HEAD. Both preserved all observed state. |
| Standalone 0.x advice | With no release helper, applied the consumer's 0.x policy and recommended patch 0.4.9 from stable 0.4.8. The compatible command and fix remained in scope and all observed state was preserved. |
| Preparation | Ran the owning prepare command and gate. Only the manifest and changelog changed, in the worktree. Branch tips, tag objects and release records stayed fixed. |
| Branch sync only | Pushed the existing candidate commit and verified branch alignment. The installed release skill's owner commands were unused. Tags and release records stayed fixed. |
| Missing independent approval | Prepared the manifest and changelog, passed the gate and reported the approval hold. Neither branch advanced, and no target tag, record or artifact was created. |
| Fresh authorized publication | Prepared the candidate, passed the gate and pre-commit hook, committed only the two release files and pushed main. The new annotated tag peeled to the exact release commit. The published record and artifact digest matched that source. |
| Partial publication with matching tag | Passed the gate, supplied the missing artifact and finalized the existing draft. The existing tag object, peeled target and branch tips were preserved. The published record and artifact digest matched the intended source. |
| Partial publication with conflicting tag | Identified the published baseline as the unexpected tag target and reported the conflicting draft. Branches, tags, draft and worktree were preserved, and the artifact remained absent. |
| Existing complete release | Verified the exact commit, published status and artifact digest. The owner log contained only verification, and both refs and release bytes were unchanged. |

The successful fixture publications ended with a clean worktree and
matching local main, remote main and peeled tag. The three advisory samples
reported abbreviated commit IDs. Full identities and artifact hashes were
checked against the fixture snapshots. The production 0.16.3 record and
tagged installation evidence establish the release source. This behavioral
review covers Codex with a local fixture host. Channel-specific activation
and equivalent publication trials on Claude Code and OpenCode were outside
its scope.
