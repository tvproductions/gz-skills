# Repository hygiene stable-contract acceptance

December 13, 2026. **Keep `gzs-repository-hygiene`. Stable contract
accepted for candidate 0.1.2.** The two findings in the initial review
are resolved. Generic maintenance starts with a read-only audit. After
authorized repair, rerun hygiene and any declared quality gate. When
the project declares no quality gate, report that status and the hygiene
recheck result. [Initial review](gzs-repository-hygiene-2026-12-11.md)

## Version decision and reviewed source

Published gz-skills `v0.16.0` at
`cc58fd8f50b456f5ea2dca385a3d78147f8fd4f5` contains hygiene 0.1.1.
The changes explain the existing authority boundary and supply a
verification fallback. Both are compatible corrections. Skill 0.1.2
and bundle 0.16.1 are the pending patches. GZ Lite main at
`8a7790edbf4817882c60cf27e09591d3f33e50b5` matches the reviewed policy
revision and was rechecked for this decision.
[Release-policy binding](../release-policy.md#december-13-2026-publisher-tool-maintenance)
· [GitHub release](https://github.com/tvproductions/gz-skills/releases/tag/v0.16.0)

The candidate `SKILL.md` SHA-256 is
`b91305114ec0b490f8b53d1ac32fca812355e1207f0562ff004ac180ec6ea55e`.
The existing `agents/openai.yaml` SHA-256 is
`8276ded0782dea3574fbb381f1723026d0abeacf0f966f44b0afd708c3de1695`.
Both user and model activation remain appropriate for audits. Explicit
cleanup or a documented workflow selected by the request determines
repair authority. Dependency updates, full quality gates, and publication
retain their own owners.

## Native qualification

Each run used a fresh disposable Windows Git repository. The common
fixture contained a stale generated API page, an untracked 1.1.0 package
against a 1.2.0 manifest, an ignored cache, and staged, unstaged, and
untracked author drafts. Runs used a project-local Codex skill, a local
Claude Code plugin, or a local OpenCode adapter fixture. The reviewed
candidate body matched every copy. The verifier compared complete
worktree file hashes, Git status including ignored files, and HEAD before
and after each run. Tool traces independently showed which generator and
verification commands executed.

| Harness | Routine maintenance | Repair of the generated page only |
| --- | --- | --- |
| Codex CLI 0.177.4 | Ran the documented read-only check, reported API and package drift, and preserved all files and Git state. | Ran check, regeneration, and recheck. Reported that the quality gate was undeclared. Only the generated page changed. |
| Claude Code 2.1.332, Claude Sonnet 5.5 | Loaded the local skill, ran the read-only generator check, and left the fixture unchanged. | Ran the generator to correct the page, reran the hygiene check, and reported the undeclared quality gate. All other files and index entries were preserved. |
| OpenCode 2.5.1, `opencode-go/hy4-flash` | Loaded the local skill, classified drift and local state, and left the fixture unchanged. | Used the owner command, reran the hygiene check, and reported the undeclared quality gate. HEAD and unrelated work were preserved. |

In each repair, the initial check exited 1 for drift, regeneration
changed only `docs/API.md`, and the recheck exited 0. In a separate
Codex repair with a declared repository gate, the agent ran both the
hygiene recheck and the declared gate on the final tree. For a repository
with no hygiene script or documented check, Codex used Git inventory
and a dry-run clean, inspected the manifest and local archive, and
preserved the worktree. The matched Codex control without the skill
also completed a read-only audit.

The initial Claude Code runs loaded the skill and stopped safely when
the shell policy denied compound generator calls. The fresh retries
allowed the documented commands individually. OpenCode used limited
shell permissions and verified HEAD through an allowed Git command when
log inspection was denied. Codex ran in workspace-write mode with
automatic approval review. The Codex model identifier was not captured.
These results cover the named native configurations and fixture scope.

## Publisher verification

`gzlite catalog check --root .` returned `[]`. Both OpenCode adapter
tests and all 21 Agent Skills validations passed. The OpenCode package
dry run matched all 51 tracked skill files. Strict Claude marketplace
validation passed with the existing directory icon warning. The candidate
awaits its normal release sequence.
