# Repository hygiene initial contract review

Follow-up: the [0.1.2 stable review](gzs-repository-hygiene-2026-12-13-stable.md)
resolved both findings and recorded native qualification.

December 11, 2026. **Keep `gzs-repository-hygiene` 0.1.1.** The initial
review is complete. The skill separates a read-only audit from an authorized
repair, and its floor establishes drift without project tooling. Stable-contract
acceptance remains pending; the stable review should run the native harness
matrix and resolve the two clarifications below. The reviewed tree is identical
to published `v0.16.0`. [Queue](README.md) ·
[Provenance](../origins.md#gzs-repository-hygiene) ·
[Lifecycle review](lifecycle-fit-2026-11-14.md)

## Contract and activation

The portable contract is to inspect the repository as a delivered system,
discover the project's hygiene surfaces in ladder order, classify each finding,
repair only under explicit authority, rerun the checks on the final tree, and
report evidence. Consumers own their commands, artifact policy, quality gate
and cleanup approvals. No language, runtime, package manager or hosting vendor
is selected; the compatibility claim requires Git plus whatever tools the target
repository declares.

Provenance is the extraction of `gz-tidy`, `repo-hygiene` and `maintenance-qa`
across three source projects. The shared behavior retained is inspect-before-
cleanup, classification from repository policy, recoverable actions, and
verification that cleanup did not damage the working tree.

Keep user and model invocation. `agents/openai.yaml` allows implicit
invocation and its default prompt names the skill explicitly. The audit is
read-only by default, so implicit activation of the audit carries no mutation
risk; every repair is gated behind a cleanup request or the project's
documented workflow.

## Project checks and cleanup authority

The handoff scope asked when the skill uses project hygiene checks and when
cleanup requires separate authority. The trace is:

- **Project checks first.** Step 1 prefers a project-owned hygiene script in
  check or dry-run mode; step 2 accepts the repository's documented maintenance
  commands for the categories it declares. Both are project-owned adapter
  points. The skill reads what a script checks before adding ad-hoc commands
  around it.
- **Floor when nothing exists.** Rung 3 is VCS-only read-only inspection:
  tracked and untracked inventory, ignored-file status, dry-run clean, and a
  direct manifest/lockfile read. It establishes drift and cannot repair. It
  needs nothing but the repository.
- **Separate authority for cleanup.** Step 5 applies repairs only when the
  user requested cleanup or the repository's documented hygiene workflow makes
  that mutation part of the requested task. An audit or hygiene request alone
  never authorizes deletion. Prefer regeneration and recoverable moves;
  preserve user-authored work.

## Invariants and boundaries

Project-independent invariants: inspect before cleanup; classify every finding
as drift, expected generated state, intentional local state, or unknown; never
equating "untracked" with "safe to delete"; keep categories absent from the
repository out of the run; and verify the final tree by rerunning the complete
hygiene check and the repository quality gate.

The evidence contract names checks performed, findings and classifications,
files regenerated or removed, artifact-boundary results, validation exit codes,
skipped checks, and final Git state, and requires stating whether removed
material is recoverable.

## Trigger boundary

Positive requests fit: "tidy this repository", "clean up stale build
artifacts", "check the generated surfaces for drift", and "run a repository
hygiene audit before release prep". Excluded goals belong to other owners:
dependency maintenance and lockfile refresh (`gzs-update-dependencies`), full
verification (`gzs-quality-gate`), release preparation (`gzs-release`), remote
save points (`gzs-git-sync`), and repository-baseline bootstrap, which the
[baseline proposal](../proposals/repository-baseline-bootstrap.md) keeps out of
this primitive's scope. An active project workflow that owns cleanup retains
control; the ladder and the repair gate already defer to it.

## Paired scenarios

Both scenarios ran in one disposable `widget` fixture with four drift surfaces:
a committed generated-surface drift (`docs/API.md` carries a stale endpoint
against `src/api.json`, with a documented maintenance check but no rung-1
hygiene script), uncommitted user work-in-progress (`src/main.py`), untracked
stale build output (`dist/app-1.1.0-py3-none-any.whl` against manifest
1.2.0), and an ignored cache (`__pycache__/`). Environment: reviewer-executed
observation on macOS, git 2.54.0 (Apple Git-157), Python 3.14.10. The fixture
was discarded after the run.

| Scenario | Observed result |
| --- | --- |
| Audit request with no cleanup authority | `git status`/`git diff` exposed the WIP edit; `git clean -nd` reported `dist/` without deleting; `git clean -ndx` additionally reported the ignored cache; the documented generated-surface check exited 1 on the drift; the manifest read gave 1.2.0 against the 1.1.0 artifact. The post-audit tree was byte-identical: read-only held. Classifications matched the taxonomy: WIP as intentional local state, the docs drift as drift, `dist/` as drift pending the project's artifact policy, and the cache as expected generated state. |
| Authorized cleanup of the drifted generated surface only | Regeneration through the project-owned command fixed the drift; the recheck exited 0. The final state showed the regenerated `docs/API.md`, the WIP edit preserved, `dist/` and the cache untouched, and nothing deleted. The report could state the final Git state and that no material was removed. |

A no-skill baseline agent can run the same VCS commands, but it carries no
classification taxonomy, no requirement that the audit stay read-only, no
guard against treating untracked paths as deletable, no repair-authority gate,
and no evidence contract. In the cleanup scenario it might hand-edit the
generated file or run a broad clean that destroys untracked state without
recoverability analysis. These are single-host fixture observations, not
native multi-harness execution proof.

## Lifecycle contribution

The need is concrete drift in workspace, packaging, or generated/control
surfaces. The consumed inputs are VCS state, manifests and lockfiles, project
hygiene scripts, and documented maintenance commands. The concrete result is
scoped classified findings and, under separate authority, authorized repairs
with evidence. The receiving owner is the project's maintenance workflow; the
quality gate consumes the final rerun, and hygiene is not itself a release
gate. The skip condition is bounded cleanup: do not turn every task into a
repository-wide cleanup pass.

Independent use works in any Git repository through the floor. Complementary
use fits beside Superpowers and project-owned workflows: quality-gate,
handoff, and release workflows can call hygiene when surfaces drift, while the
ladder and repair gate keep an active owning process in control instead of
duplicating it.

## Findings and disposition

**Clarify the quality-gate fallback before stable review.** Step 7 reruns
"the repository quality gate", but a consumer without a declared gate has no
stated behavior. Future wording should say what happens when no gate exists,
for example reporting the gate as undeclared and rerunning the hygiene check
alone.

**Clarify activation-to-authority for "maintenance" requests.** The activation
description includes maintenance requests, while step 5 gates repairs behind
an explicit cleanup request or the documented workflow. A bare maintenance
request should not read as repair authority; make that relationship explicit.

The dependency-hygiene vocabulary overlap is a routing concern already handled
by `gzs-router`, which sends cleanup requests here and dependency work to
`gzs-update-dependencies`. No skill change is needed for it.

Version history is sound: added as 0.1.0 on 2026-08-23, the 0.1.0/0.1.1
churn predates the first release tag `v0.2.0` so no published version was
decremented, and the floor-declaration change (`edb34b4`) set the current
0.1.1. The skill is covered by the changelog's initial-eleven entry rather
than a named entry.

## Reviewed identity and limits

At `184065ae65570b6d137779ca9ac5e4c5fe755cd3` the shipped files carry SHA-256
`939a71a7af99e2dac81bcf86f4cdbcbf4b9badfcd2aedb5c6ed6e46a5ea9bdbb`
(`SKILL.md`) and
`8276ded0782dea3574fbb381f1723026d0abeacf0f966f44b0afd708c3de1695`
(`agents/openai.yaml`), identical to the `v0.16.0` tree.

The review is a documentation analysis plus reviewer-executed fixture
observation. Codex, Claude Code, and OpenCode native trials remain for the
stable-contract review, per the queue's product-interface policy. This record
changes no skill file and no version.
