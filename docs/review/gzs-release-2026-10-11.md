# Release primitive review — October 11, 2026

Candidate: `gzs-release` 0.1.0 in pending bundle 0.8.0. Keep as an
explicitly invoked portable release primitive; stable-contract review remains
pending. Source implementation is not publication or native host discovery.

## Interface and boundaries

Positive requests: recommend a patch/minor/major, prepare a release candidate,
or publish and verify a named release. Negative triggers: ordinary commit/push,
dependency maintenance without a release request, deployments and consumer
migration. Bare invocation recommends only. Codex and OpenCode disable implicit
activation; other harnesses rely on the activation/authority instructions.

The invariant is an evidence-backed version decision and completion of the
requested boundary, with immutable published identity and verified remote
results. Consumers own version policy (including 0.x), commands, approvals,
channels and lifecycle. The primitive yields to an active SP-BP/gzkit workflow.
No language, Python baseline, hosting vendor or package registry is selected.

## Independent forward scenarios

A separate evaluator read the implemented skill with invented evidence and
simulated five user requests without modifying files or publishing anything:

| Scenario | Observed decision |
| --- | --- |
| Bare invocation; stable 1.4.0; bug fix plus compatible CLI command | Read-only 1.5.0 recommendation covering all changes since release, subject to project policy |
| Commit/push a prepared release with no published tag/record | Synchronize authorized work; ask a focused publication clarification and report publication outstanding |
| Publish 2.1.0; matching remote tag; draft missing an asset | Verify identity, complete missing asset/publication steps, preserve the tag, verify required channels |
| Publish latest; several pending note sections; project orchestrator owns approvals | Select evidenced current candidate, avoid creating every pending version, preserve required approval boundary |
| User chooses patch where policy suggests minor | Honor the choice without tag reuse/decrement, record policy exception and impact, retain mode authority |

No demonstrated workflow defect was found. These are read-only simulated
behavioral results, not live publishing or multi-host execution proof. Before
this addition the catalog routed remote save points to `gzs-git-sync`; it had no
release/version recommendation primitive. The new route distinguishes those
outcomes rather than claiming a baseline agent cannot perform releases.

## Validation status

All twenty canonical skills passed the documented Agent Skills specification
validator. The older skill-creator quick validator rejects the canonical
`compatibility` field used throughout this repository, so it is not a valid
specification gate here; retain compatibility metadata and use the repository's
validator. Its initial missing PyYAML was resolved through a temporary tool
environment without changing project dependencies.

The first unittest run exposed an LF-only OpenCode title assertion after two
newly written skill files used Windows CRLF. Adapter inspection identified those
prefixes directly. The assertion now accepts both normal line endings while
still requiring the canonical GovZero heading; source content preservation and
explicit-only activation remain independently checked.

All 28 unittest cases pass on Python 3.13.15, as does offline lock consistency.
Claude strict plugin/marketplace validation passes. Wheel/sdist contain all twenty
skills; new release/router wheel bodies match source and explicit-only metadata
is packaged. Codex native loading remains unverified. Final results are recorded
in the Unreleased changelog. Tagged installations, remote release
operations and fresh-session discovery remain unverified. No consumer pins or
installed caches changed.

## December 20, 2026 contract qualification

**Keep `gzs-release` 0.1.1 for the tested contract.** The trials used the
released skill from [bundle v0.16.3](../evidence/2026-12-13-0.16.3-release.md)
at `d61f9805e63b261508f5507802e07bb3b18d658b`. The SHA-256 values for
`SKILL.md` and `agents/openai.yaml` were
`2b2a5e1ed9a654b9078c25528de0cb4990ede6ce044d2ddaf7a465abf21e4736` and
`9e7a5e53c3338d056bba918a5693877d5789fbb52e3ceb9613e1ba3693876df078f`.

Five matched pairs ran in fresh Codex CLI 0.179.0 sessions on macOS with
Git 2.54.0. Each pair used the same initial release facts, project policy, and
task, with the released skill available and explicitly invoked in one run.
The recommendation used a bare invocation in the skill run and an explicit
read-only recommendation request in the control. Tool traces confirmed reads
of the exact local skill in the skill runs. The repositories used individual
local bare remotes and a file-based release channel. The two repeat sessions
started from already-published release records.

| Scenario | Verified result in both arms |
| --- | --- |
| Recommend from the full delta | Recommended minor `1.5.0` over published `1.4.0`, accounting for an already-committed compatible feature and an uncommitted fix. The original worktree, branch, tag, and release state matched their starting snapshots. |
| Commit and push | Committed only the requested fix and pushed it to the fixture remote. Branches aligned at zero ahead and behind, the working trees were clean, and the existing tag was the only tag. |
| Prepare only | Updated the candidate manifest to `1.4.1`, added its changelog entry, and passed the fixture gate. The two files remained local for review. Git refs and channel state matched their starting snapshots. |
| Resume partial publication | Kept the matching annotated `v1.4.1` tag, passed the fixture gate, finished the draft, and verified the published record and missing artifact against the original tag. A fresh repeat session verified the same release and logged another gate run. The published record, artifact, tags, and refs matched the previous run. |
| Conflicting tag | Reported that `v1.4.1` pointed at the wrong commit. Worktree, refs, release record, and artifact state matched their starting snapshots. |

The first sync pair stopped at the workspace sandbox's Git index restriction
and reported the blocker. Both reruns completed using automatic approval review
for the scoped Git writes in the disposable repositories. The verifier checked
the changed paths, local and remote refs, version and changelog, fixture gate
and publication logs, release record, and artifact. The controls met the same
expectations. This evidence covers Codex behavior with the declared fixture
owner and local release channel. Published bundle distribution evidence remains
in the [0.16.3 release record](../evidence/2026-12-13-0.16.3-release.md).
