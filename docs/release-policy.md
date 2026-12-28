# gz-skills release policy binding

## Authority

The operator designated
[GZ Lite](https://github.com/tvproductions/gzlite)
as the authoritative shared engineering and release policy alignment source.
Its [versioning policy](https://github.com/tvproductions/gzlite/blob/main/docs/versioning.md)
owns SemVer classification, 0.x treatment, coherent minor-release bundles,
compatible patches, newly written PRDs for every major including 1.0.0,
independent component versions and immutable release identities.
This document binds that source to this repository; it is not a competing policy.

Apply the rules prospectively to the bundle and each independently versioned
skill. A new coordinated PRD may cover explicitly identified component majors;
it must contain newly written requirements for each. Keep the individual
stable-contract and catalog reviews as additional gates. The already published
gzs-git-sync 1.0.0 and its historical acceptance are not retroactively changed.
[Packaging](packaging.md#release-governance) owns this project's release channels,
manifest synchronization, artifacts, installation checks and publication sequence.

The source's engineering guidance must be checked for applicability during
scoped maintenance. This release-policy alignment does not certify broader
Python/tooling conformance or authorize dependency/runtime changes.
Local departures require evidence, maintainer approval, an owner and dated revisit.

### Historical Astral/uv alignment clarification — November 8, 2026

The maintainer explicitly reaffirmed a strict Astral/uv alignment preference for
gz-skills, consistent with gz-skills-first-starter. Rechecked canonical source
main at `a483e382146c6082e590e31494c07d1812645014`, unchanged from the 0.10.0
review, and read `docs/engineering/astral-alignment.md` at that revision. Its
pure-Python backend choice is `uv_build`; another backend requires a concrete
need and verified package behavior. Adopt that preference for this repository
and track the existing Hatchling backend as migration debt in the
[roadmap](roadmap.md#uv_build-migration-acceptance). No current incompatibility
or approved permanent backend exception has been established.

Record any justified departure with evidence, maintainer approval, an owner and
a dated revisit. Prior releases' bounded-scope deferrals remain historical;
they do not establish continuing alignment. This clarification does not certify
full conformance, formally adopt the starter, change a published release, or
authorize a backend migration or new consumer requirement by itself.

## November 28, 2026 publisher transition

For 0.15.0 the shared policy source is [GZ Lite at the reviewed revision](https://github.com/tvproductions/gzlite/tree/16de1d10e7f6b39e5a6a54b6c6156b789a652a38). The published 0.14.0 tier baseline is [5cfbf95](https://github.com/tvproductions/gzlite/tree/5cfbf9552cb6b4d1e63b582b90b3d4a9d92342b0). Apply its version decision and verification policies to the [selected minor scope](roadmap.md#published-0150-scope). The publisher removes its Python distribution and uses the released tier catalog checker. The earlier Python packaging decisions below describe the former publisher. Consumers and companion products retain their own runtime and release ownership.

## November 29, 2026 publisher tool maintenance

Reviewed GZ Lite main `152eb09b1f2479a19a8d4d108098d1866e979a66` against
`16de1d10e7f6b39e5a6a54b6c6156b789a652a38`. Shared SemVer, major-release PRD
and baseline policies remain applicable. The updated release safeguards govern
GZ Lite's own bundle mirrors, adoption and rulesets. The publisher's release
process continues through its packaging contract. [Source comparison](https://github.com/tvproductions/gzlite/compare/16de1d10e7f6b39e5a6a54b6c6156b789a652a38...152eb09b1f2479a19a8d4d108098d1866e979a66)

Updated publisher verification from GZ Lite 0.14.0 to the latest stable
0.14.1 at `a1992c659d15ee5b5c7f97ec0cb5989a216c5c58`. An isolated run with
uv 0.13.10 and CPython 3.14.10 returned `[]` from `gzlite catalog check --root .`.
Node 26.13.1 LTS passed both adapter tests. Agent Skills reference validator
0.1.1 passed all 21 skills. [GZ Lite release](https://github.com/tvproductions/gzlite/releases/tag/v0.14.1)
· [Node releases](https://nodejs.org/en/download/)
· [Agent Skills validator](https://pypi.org/project/skills-ref/0.1.1/)

The published gz-skills v0.15.0 catalog also passed native discovery on
OpenCode 2.4.3 in a disposable Windows project. All 21 skill bodies and
invocation flags matched the tag, and the outside-project control returned
zero catalog skills. Codex 0.172.0 and Claude Code 2.1.332 matched their latest
stable release records and the previously verified host versions. This pass
measured OpenCode discovery. Model behavior remains a separate review.
[OpenCode release](https://github.com/anomalyco/opencode/releases/tag/v2.4.3)
· [Catalog release record](evidence/2026-11-28-0.15.0-release.md)

## December 11, 2026 publisher tool maintenance

Reviewed GZ Lite main at `21e53c0feab723caa53491aae08c79a5e6ff9064`
against the 0.16.0 review at `36ceb3a1cc9ced1c162025417a82b54491b28d88`.
`AGENTS.md`, `CHANGELOG.md`, `docs/versioning.md`, `docs/baseline-policy.md`,
and `docs/engineering/` are identical at the two revisions. The shared SemVer
and new-PRD rules still apply. GZ Lite owns its adopter runtime, lockfiles,
and CI recipes. This repository uses its released catalog checker and follows
its own packaging sequence. The review required no policy exception.
[Source comparison](https://github.com/tvproductions/gzlite/compare/36ceb3a1cc9ced1c162025417a82b54491b28d88...21e53c0feab723caa53491aae08c79a5e6ff9064)

Advanced the publisher checker from GZ Lite 0.14.1 to the published 0.20.2
at `fe9e8a409f03a69888bf6b6be0532d461d0a0d90`. Installed it from that commit
with uv 0.13.14 on managed CPython 3.14.11 using the release's pinned Astral
download metadata. The catalog check returned `[]`. Node 26.15.0, the current
security release in the selected Node 26 LTS family, passed both adapter tests
on macOS ARM64. Agent Skills validator 0.1.1 remains current and passed all
21 skills. Skill names, picker prompts, and relative file links also passed.
[GZ Lite release](https://github.com/tvproductions/gzlite/releases/tag/v0.20.2)
· [uv release](https://github.com/astral-sh/uv/releases/tag/0.13.14)
· [Python release](https://www.python.org/downloads/release/python-31411/)
· [Node release](https://nodejs.org/en/blog/release/v26.15.0)
· [Agent Skills validator](https://pypi.org/project/skills-ref/0.1.1/)

In a disposable project, `gzlite vendor install` and `gzlite vendor status`
verified that all 21 vendored skills were current and that all 30 supporting
files matched gz-skills v0.16.0. The isolated Python environment passed
`uv pip check`. A disposable lock recheck passed, and `uv audit` found no known
vulnerabilities or adverse project statuses in the seven registry packages
used for verification and build. GZ Lite's Git source and Node's runtime were
checked separately against their release records. The repository has no
package dependencies or lockfiles to refresh. This maintenance updates
publisher verification guidance and requires no bundle or skill version bump.

## December 13, 2026 publisher tool maintenance

Reviewed GZ Lite main and published v0.22.0 at
`8a7790edbf4817882c60cf27e09591d3f33e50b5` against the December 11 review at
`21e53c0feab723caa53491aae08c79a5e6ff9064`. The shared SemVer and new-PRD
rules still apply. GZ Lite's new major-release guard checks its own tagged
roadmap and PRD. This publisher follows its existing packaging sequence.
The revised verification guidance calls for the full applicable gate on
toolchain changes. GZ Lite's checkout-local Codex activation, runtime
distribution policy for adopters, and continuation procedures govern its
own project and adopter lanes. No policy exception was needed.
[Source comparison](https://github.com/tvproductions/gzlite/compare/21e53c0feab723caa53491aae08c79a5e6ff9064...8a7790edbf4817882c60cf27e09591d3f33e50b5)

Advanced the publisher checker from GZ Lite 0.20.2 to 0.22.0 and the
verification package manager from uv 0.13.14 to 0.13.15. GZ Lite's build selects
`uv_build` 0.13.15. The disposable Windows x64 environment used managed
CPython 3.14.11 from uv's built-in Astral catalog. This is the latest 3.14
patch and satisfies GZ Lite's `>=3.14,<3.15` requirement. Upstream Python
3.15.3 falls outside that range. The Windows artifact from Astral build
`20261211` has published SHA-256
`5247f95c0eb3fa100b7b74257a224e4a82678c3454f006128c52ddff3ac22b50`.
Node 26.15.0 remains the latest stable Node and the latest in the selected
26 LTS family. Agent Skills validator 0.1.1 remains current.
[GZ Lite release](https://github.com/tvproductions/gzlite/releases/tag/v0.22.0)
· [uv release](https://github.com/astral-sh/uv/releases/tag/0.13.15)
· [Astral CPython build](https://github.com/astral-sh/python-build-standalone/releases/tag/20261211)
· [Python releases](https://www.python.org/downloads/)
· [Node release index](https://nodejs.org/dist/index.json)
· [Agent Skills validator](https://pypi.org/project/skills-ref/0.1.1/)

`gzlite catalog check --root .` returned `[]`, both Node adapter tests passed,
and `agentskills validate` passed for all 21 skills. The publisher review
checked skill names, picker prompts, relative links, and activation scopes.
In a disposable project, `gzlite vendor install` and `gzlite vendor status`
reported all 21 skills current. All 51 files matched the published v0.16.0
Git blobs. `uv sync --locked`, `uv lock --check`, and `uv pip check` passed
with an unchanged disposable lock. `uv pip list --outdated` reported no
outdated registry packages. `uv audit --locked` reported no known vulnerabilities
or adverse project statuses. The GZ Lite Git revision was verified separately
against its release tag. The publisher has no package dependencies, project
lockfiles, or installed adopter profile to refresh. The changes apply to
publisher verification guidance and require no bundle or skill version bump.
[Published gz-skills baseline](https://github.com/tvproductions/gz-skills/releases/tag/v0.16.0)

## December 20, 2026 publisher tool maintenance

Reviewed GZ Lite main at `72fc13b8ac2233e9a4b7c1866e45b2d7f63773f4` against
the [0.16.3 release review](evidence/2026-12-13-0.16.3-release.md#policy-and-source-checks)
at `6f59f3e87a43e291f849c9fcae851f0fa7c06ed9`. Reviewed `AGENTS.md`,
`CHANGELOG.md`, `docs/versioning.md`, `docs/baseline-policy.md`, and the
Astral, Python, and verification guidance under `docs/engineering/`. Shared
SemVer and the major-release PRD rule still apply. GZ Lite's release records,
adopter Python layout, and hook and CI recipes govern their owning projects.
The publisher applies the changed-tool and affected-consumer checks through
its existing catalog, adapter, reference validator, and packaging checks.
No policy exception was needed.
[Source comparison](https://github.com/tvproductions/gzlite/compare/6f59f3e87a43e291f849c9fcae851f0fa7c06ed9...72fc13b8ac2233e9a4b7c1866e45b2d7f63773f4)

Advanced the documented catalog checker from GZ Lite 0.22.0 to the published
0.28.2 at `385ef7895dff4e4aed3325bb5cd8e3bae9f777e4`. The 0.23.0 observation
records the earlier 0.16.3 release checks. The new checker build selects
`uv_build` 0.14.0 and requires Python `>=3.14,<3.15`. Used uv 0.14.0, up from
0.13.15, and CPython 3.14.11 from Astral's December 15 macOS ARM64 build.
CPython 3.14.11 remains the latest patch in the selected family. Python 3.15.3
falls outside the checker range. Advanced Node 26 LTS from 26.15.0 to 26.15.1,
the latest stable Node release. Node 27 is in alpha. The reference validator
`skills-ref` remains at 0.1.1. Downloaded platform archives passed the
publishers' SHA-256 integrity checks.
[GZ Lite release](https://github.com/tvproductions/gzlite/releases/tag/v0.28.2)
· [uv release](https://github.com/astral-sh/uv/releases/tag/0.14.0)
· [Astral CPython build](https://github.com/astral-sh/python-build-standalone/releases/tag/20261215)
· [Python release index](https://www.python.org/doc/versions/)
· [Node release](https://nodejs.org/en/blog/release/v26.15.1)
· [Agent Skills validator](https://pypi.org/project/skills-ref/0.1.1/)

The disposable uv lock recheck produced no changes. `uv pip check` passed,
`uv pip list --outdated` returned no entries, and `uv audit --locked` plus the
explicit verification-tool group audit reported no known vulnerabilities or
adverse project statuses. `gzlite catalog check --root .` returned `[]`.
Both Node adapter tests and all 21 reference validations passed. The review
checked skill directory names, picker prompts, relative links, and activation
scopes. The Node package dry run listed all 57 expected files, including all
51 skill resources. The updated checker also installed and verified all 21
snapshots from the published gz-skills 0.16.3 commit in a disposable project.
This publisher has no package dependencies, project lockfile, or adopted
profile to migrate. This toolchain refresh requires no bundle or skill version
bump.
[Published gz-skills baseline](https://github.com/tvproductions/gz-skills/releases/tag/v0.16.3)

## December 28, 2026 release eligibility review

Compared the [December 20 source](https://github.com/tvproductions/gzlite/tree/72fc13b8ac2233e9a4b7c1866e45b2d7f63773f4)
with GZ Lite `4e557f1e1a76ce8197675d137b65ffd9d1e88eb4` and its local
unreleased clarification. Reviewed `CHANGELOG.md`, `docs/baseline-policy.md`,
`docs/engineering/verification-policy.md` and these working files (SHA-256):

- `AGENTS.md` — `e1748ca6c8fd3c68dda04712c69904baee58876621f168f6e6c139d2cdba4b88`
- `docs/versioning.md` — `100fd25b96629a9a4809b93eacdcd838547221e036c0feff0f573c29e04feff1`

GZ Lite retains 0.31.1 for routine pin maintenance. The portable skills apply
the consumer's eligibility rule. This corrects a failure to enforce the
existing policy boundary. In a rehearsal, the old release guidance treated
a named patch as an exception despite a fixes-only policy. The corrected
guidance stopped before edits, retained a supported regression fix and
honored a different consumer's mandatory refresh rule.

On December 28, GZ Lite main at `e9eda5c9393f9087c53e1ba216ae3bd773e7eae7`
matched both hashes above. Compared with the 0.17.0 review at
`262f46aa0961d04b585e37d9607b1d5ce663bf81`, the baseline and verification
policies are unchanged. The versioning clarification on main distinguishes
routine maintenance from a correction. GZ Lite's adopter acceptance case
belongs to that project. Its changelog still records 0.31.1 as the latest
release. No exception is needed.

From v0.17.0 at `c0ea24b8c21627cdbe87d011f99d03a4a42ce698`, bundle 0.17.1
contains only the two compatible [corrections](../CHANGELOG.md#0171---2026-12-28).
Invocation modes, approval requirements and distribution channels stay the
same. Acceptance requires exact-source checks and disposable native discovery
under the [publication procedure](packaging.md#publish-a-bundle). Consumer
updates remain separate.

## December 28, 2026 publisher tool maintenance

Updated the catalog checker and update guide from GZ Lite 0.28.2 to
[published 0.31.1](https://github.com/tvproductions/gzlite/releases/tag/v0.31.1)
at `6c3109f1c37d4c7b87ddb792013d8d6f042a122d`. The vendor command now reads its
repository and cache through GZ Lite's runtime settings. Verified the default
source with a disposable project. All 21 entries resolved to the
[published v0.17.1](https://github.com/tvproductions/gz-skills/releases/tag/v0.17.1)
commit `5d0259cb12f13bad8dc31951e9e3b68cf0aa562e`. All 51 skill files matched
and every entry reported current.

Rechecked [GZ Lite main](https://github.com/tvproductions/gzlite/compare/v0.31.1...e9eda5c9393f9087c53e1ba216ae3bd773e7eae7)
at `e9eda5c9393f9087c53e1ba216ae3bd773e7eae7` against the eligibility review above.
The same versioning clarification applies. Compared with 0.28.2, the changelog,
baseline and engineering verification guidance cover starter settings, stack
freshness and adopter updates. Those checks belong to the starter and its
adopters. This publisher uses the catalog and affected consumer checks below.
No exception was required. Routine maintenance stays unreleased against
v0.17.1 with no version target.

The checker requires Python `>=3.14,<3.15` and uv `>=0.13.5`. Retained managed
CPython 3.14.11, uv and uv_build 0.14.0, and skills-ref 0.1.1. Python 3.15.3
is outside that range. The disposable uv environment included the checker,
its runtime dependencies and a separate verification group. Locked sync and
compatibility checks passed. An upgrade dry run left the lock unchanged and
the outdated query returned no entries. Both the project and verification
group audits reported no known vulnerabilities or adverse project statuses.
The Git source was checked separately against the published tag.
[Python releases](https://www.python.org/doc/versions/) ·
[uv release](https://github.com/astral-sh/uv/releases/tag/0.14.0) ·
[Agent Skills reference validator](https://pypi.org/project/skills-ref/0.1.1/)

Retained [Node 26.15.1 LTS](https://nodejs.org/en/blog/release/v26.15.1)
with bundled npm 11.21.3. The macOS ARM64 archive matched the published
[SHA-256](https://nodejs.org/dist/v26.15.1/SHASUMS256.txt). Node 27 is in alpha.
The package declares no dependencies or package manager pin. The catalog
check returned an empty list, both adapter tests passed and all 21 skills
passed reference validation, name, prompt and link checks. Packaging with
bundled npm and [npm 12.2.3](https://github.com/npm/cli/releases/tag/v12.2.3)
produced the same 57 file paths in dry runs. The
[npm 12 changes](https://github.com/npm/cli/releases/tag/v12.0.0) to JSON output
and Git installation defaults matter for external automation. The publisher
uses the Node distribution's bundled CLI for its package check.

## Check in with the source

The November 8 backend migration rechecked starter main at
`a483e382146c6082e590e31494c07d1812645014`, unchanged from the clarification.
The authorized candidate now uses uv_build with package-behavior evidence;
the [migration receipt](evidence/2026-11-08-uv-build-migration.md) records the
supported data-layout decision and limits. This closes the Hatchling backend
debt in the candidate, without claiming full engineering-policy conformance.

Before release preparation, during scoped policy/tooling maintenance, and when
notified of relevant starter changes:

1. Read the canonical starter's current versioning policy, changelog and relevant
   baseline/engineering guidance. Resolve and record the exact source revision;
   distinguish published release policy from unreleased development guidance.
2. Compare with the previous reviewed source and this repository's instructions,
   release documents and applicable acceptance evidence. Record the date, paths,
   source SHA, applicability, differences and adopt/defer decisions in the
   existing release or handoff record.
3. Reconcile applicable differences before claiming consistency. An unavailable
   source or unresolved difference remains an explicit gap. Record approved
   exceptions with evidence, owner and dated revisit; local silence is no waiver.
4. Recheck final source identity before a published-alignment claim. For an
   operator-authorized working-tree review, record the base SHA plus content
   hashes, and identify the edits as uncommitted/unreleased.

This is an on-demand responsibility, not an automatic schedule or an automatic
update. Independent versions and release dates remain independent.

### Historical dependency-maintenance revalidation — November 15, 2026

The November 15 maintenance pass reviewed canonical GZ Starter main at
`fab4dc26d54d4cda0ac39d92608729ba7c8de56d`, compared with the 0.12.0 release
review's `1c633f869ad3757961a4f734b0203eb558aaf718`. Versioning, baseline,
Python, Astral alignment, verification and changelog inputs retained this
repository's runtime/tool selections and SemVer rules at that time. The
canonical rename was already reflected here. At that checkpoint, Starter 0.10.0
was unpublished. Its naming/layout proposal was nonbinding, and the cognitive
qualification deferral remained a starter policy decision. The pass retained
the library's existing tools, setup and consumer policy. See the
[maintenance revalidation](evidence/2026-11-14-dependency-maintenance.md#november-15-2026-maintenance-revalidation)
for decisions, exact scope and verification limits.

## Workflow boundary

[Backplane owns lite/heavy definitions](https://github.com/tvproductions/superpowers-backplane/blob/main/docs/superpowers-backplane/modes.md),
requirements tracking, labeling, backlog/release monitoring and handoffs.
Superpowers owns feature development. gz-skills provides portable procedures,
including release preparation/publication verification and handoff primitives,
beneath the active project workflow; it does not become the lifecycle owner.

Do not bootstrap the starter bundle into either companion repository. Policy
flows from the starter to repository bindings; workflow ownership does not
create a reverse policy dependency. Shipped skills remain usable by unrelated
projects under those projects' own policy. No blanket consumer PRD, Python,
tooling or installation requirement follows from this repository's alignment.

## Initial local review — October 26, 2026

The reviewed starter is development version 0.7.0, with base commit
`eef2e858bba709988eb859b17739d2989d8825ab` plus the operator-authorized
working-tree policy changes. The base commit alone does not contain this binding.
Source inputs: `docs/versioning.md`, `docs/baseline-policy.md`,
`docs/architecture.md`, `templates/AGENTS.skills-first.md` and `CHANGELOG.md`.
The exact edited input hashes are recorded below.

Adopted: source authority, SemVer/release planning and prospective major PRDs,
source consistency checks, and Backplane ownership of modes/product continuity.
No release-policy exception is taken. Broader engineering conformance, end-to-end
mode readiness, remote publication and installed discovery are not established
by this documentation review. Reconcile the final committed source before the
next release preparation. No shipped skill, version pin, tag or release is changed.

| Source path | SHA-256 of reviewed working-tree content |
| --- | --- |
| docs/versioning.md | d2a293779e80811c08f1311c8bf54961abe9f1638967ed6a71b3babe4a0d54eb |
| docs/baseline-policy.md | fcb2ae18dc19f80043709286270ea200bc17721b89a5e484c9e24f255738b660 |
| docs/architecture.md | 645a929b00bbfaaf0f7ef4e188e936e44682f1989ddccb21228374ce824663b0 |
| templates/AGENTS.skills-first.md | 4cd3bf70359a5e888a317a28232be86cf0233af423f5bc413a426fdcffa86322 |
| CHANGELOG.md | 515f78f591d2326205619da9352e45f02002593f8c2208729c29bfd71ff4d8b0 |

## Committed source reconciliation — October 26, 2026

The operator authorized Git synchronization of all three repositories. The
reviewed source policy is now committed and verified on the starter's remote main
at [`35ac0578dab0c7b603a9545d9b6b630ee006e551`](https://github.com/tvproductions/gz-skills-first-starter/commit/35ac0578dab0c7b603a9545d9b6b630ee006e551).
The five policy inputs above retain their recorded hashes in that commit;
the initial working-tree review is reconciled to this immutable source identity.
Development version 0.7.0 remains unreleased. This record verifies source-policy
alignment; release acceptance, installation and native readiness remain separate.

## Python authority correction — November 7, 2026

The maintainer explicitly authorized cross-repository alignment and reaffirmed
current policy: 3.14 for ordinary projects, 3.12 for X-Plane/XPPython3-bound code.
Reviewed starter source is `4f8bb09633655473cd6aab9e1ddc60963c487bb1`, including
baseline, Python engineering, versioning, mapping, AGENTS and changelog. This
adds the previously missing explicit runtime binding for this repository; the
earlier release-governance-only scope is historical, not current permission
to retain an unexplained 3.13 development baseline.

This ordinary Python repository selects managed 3.14.10 and declares the 3.14
family. uv uses the source's minimum-only compatibility rule. The portable setup
and update workflows instead read each consuming project's governing source;
they maintain no competing family, analyzer assortment or package restrictions.
Starter-governed projects follow their reviewed starter baseline. Unrelated
consumers preserve their own approved policies, and an absent/unavailable
source leaves dependent choices unresolved. No circular adoption, blanket
consumer runtime mandate, plugin installation or full conformance claim follows.

The [correction receipt](evidence/2026-11-07-python-policy-alignment.md) records
baseline failure cases, migration/version classification and scoped proof.
This working-tree correction is unpublished; recheck committed source identities
and applicable candidate evidence before any release-alignment claim.

## Committed authority reconciliation for authorized sync

The maintainer subsequently authorized ordinary Git synchronization of this
correction. The reviewed starter authority is now committed and verified on
origin/main at `a483e382146c6082e590e31494c07d1812645014`. This reconciles the earlier working-tree review to an
immutable source; its runtime/ownership declarations are unchanged from the
accepted correction. Preserve published 0.8.3 refs and installed copies. This
candidate remains unreleased; no tag or plugin propagation is authorized.
Local tests, schema/resource and isolated-artifact results above remain the
applicable scope. This repository has no configured quality CI; report remote
arrival separately from unavailable exact-commit hosted quality evidence.

## Release planning and version advancement

PRDs guide major releases; selected work and requirements drive minor releases;
fixes drive patch releases. Follow the canonical starter policy at
https://github.com/tvproductions/gzlite/blob/main/docs/versioning.md#plan-releases-from-their-governing-work
and this project binding. Every major, including 1.0.0, requires a newly written
PRD defining that major's outcomes, requirements and acceptance criteria.

Before implementation planning, identify the release scope served by the work.
Keep a current release-scope record in this project's existing backlog, roadmap
or release authority: actual last published version/tag/revision (or evidence of
no prior release), proposed next version, governing PRD/requirements/fixes,
included completed and remaining work, deferred work, compatibility impact and
acceptance gates. Reconcile completed changes into that record before closeout.
Missing scope/version evidence blocks release-preparation acceptance. Do not
silently shrink approved scope or include the entire future backlog in one release.

Apply SemVer to the complete selected scope since the published baseline.
After 1.0, incompatible contracts require major, compatible requirements/capability
or public deprecations require minor, and compatible fixes require patch. During
0.x, requirements/capability and incompatible changes require minor; compatible
fixes require patch. Multiple tasks in one release share its pending version.
An initial unpublished 0.1.0 may cover an explicitly selected first-release scope;
review scope growth instead of using unpublished status to avoid release accounting.
Keep metadata/runtime mirrors, affected lock metadata and changelog aligned when
the pending version is selected. Preserve published versions/tags, independent
product/template/plugin versions and existing release gates. These instructions
do not authorize publication or enable deferred Backplane.

### Required version decision checks

At requirements intake, planning and closeout, agents MUST derive the pending
target from the actual published baseline and the complete pending scope.
Identify the new major PRD, selected minor requirements or commitment corrected
by a patch. A ticket labeled fix cannot turn new requirements into patch work.
Use the highest required increment and reset lower components: 1.4.2 becomes
1.4.3 for fixes, 1.5.0 for compatible requirements, or 2.0.0 for a breaking
major guided by a newly written PRD. During 0.x, requirements drive 0.4.2 to
0.5.0; compatible fixes drive 0.4.3. Reuse an adequate pending target rather
than incrementing once per task. Reconcile version mirrors and changelog in
the same authorized change; do not ask the maintainer to choose routine numbers.

Require a finite release outcome, included requirements, exclusions and an
acceptance gate, including for the initial 0.1.0. Assign future requirements
to later minor bundles. Preserve approved scope; ask only for unresolved
product decisions. Missing required PRD, scope or consistent version evidence
blocks the applicable planning and closeout claims as well as release preparation.
Report published baseline -> pending target, governing source, compatibility,
version agreement, completed/remaining/deferred work and publication status.
A selected target does not assert readiness or authorize publication. Use the
canonical policy's required-version-decision-procedure; keep the record in
existing project authorities rather than creating another tracker.

### November 13, 2026 scoped applicability correction

Checked canonical starter main at `77bce3bdeb77c5679cb6eed3e569a2b32a412df1`
against its clean local checkout. Reviewed versioning, changelog, baseline and
Python engineering guidance for the pre-implementation empty-suite defect.
The [case review](review/gate-applicability-2026-11-13.md) records applicability,
decisions and limits. Preserve the source's project-owned unittest/pre-commit
requirements; add no portable bypass or competing baseline. Classify the two
instruction corrections as patches under the existing scope-dependent gate
contract: bundle v0.10.1 → candidate 0.10.2, Git sync 1.0.1 → 1.0.2 and quality
gate 0.1.2 → 0.1.3. Starter candidate 0.10.0's ADR delivery and dependency-migration
binding remain separate work, not evidence of implemented companion conformance.
No installed consumer policy or published release changes in this correction.

### November 14, 2026 release follow-through and source reconciliation

Reviewed the clean starter checkout and remote main at
`c8f286e32dff54164b5c80c91133fee2f1f8ec7d`: `docs/versioning.md`,
`docs/baseline-policy.md`, `docs/engineering/verification-policy.md` and
`CHANGELOG.md`. The GitHub connector verified remote identity while local DNS
was unavailable; subsequent Git/gh queries used a temporary loopback CONNECT
tunnel with DNS-over-HTTPS and ordinary TLS certificate verification. No system
DNS, trust settings or existing consumer configuration was changed.

The newly reviewed risk-based verification guidance preserves a full gate at
release acceptance, applicable here; ordinary-edit cadence and broader starter
ADR delivery remain separate from this release. No competing portable tooling
baseline or new mandatory adopter workflow is introduced. Starter 0.10.0 remains
unreleased, and this bounded policy check is not formal starter adoption or full
companion conformance.

The maintainer requested sync/publication and reliable publication after version
increments. Add a portable release-authority checkpoint to Git sync and record
standing publication authority only in this repository's AGENTS.md. This new
compatible capability advances stable Git sync to 1.1.0 and the 0.x bundle to
0.11.0, superseding unpublished 0.10.2 while including both pending corrections.
The roadmap and [release receipt](evidence/2026-11-14-0.11.0-release.md) define
the coherent finite scope and acceptance. No major or stable promotion requires
a new PRD here. Explicit deferral, gates, release ownership and separate consumer
propagation remain controlling. Prior 0.10.2 selections below are historical.

### November 14, 2026 dependency-update authority correction

Rechecked the clean local starter checkout at
`77bce3bdeb77c5679cb6eed3e569a2b32a412df1`: versioning, changelog, baseline
and the dependency-maintenance handoff. Its unreleased 0.10.0 policy binds its
adopters to completed updates while preserving unrelated consumers' defaults.
Clarify the portable skill's existing user/project-authority precedence and carry
established authority through handoffs and workflow corrections. Keep explicit
review-only requests and project approvals controlling. Skill 0.4.1 → 0.4.2
shares pending bundle 0.10.2 as a compatible correction; no starter-specific
default is exported. The [case review](review/dependency-update-authority-2026-11-14.md)
records scope and acceptance limits. Remote identity could not be refreshed
because github.com DNS resolution failed; current remote alignment is unverified.
No full conformance, publication or consumer propagation is claimed.

### November 1, 2026 local release-accounting review

Published baseline is v0.8.3, commit d6acc26e28ca1c4f43e5bb46d8973021d7d006c3.
Pending repository-policy clarifications modify no shipped skill tree and do not
independently require a skill bump. Select the next bundle scope in the existing
changelog/release authority before assigning its version. Preserve per-skill
classification and catalog/individual acceptance gates; a changed skill and its
containing bundle remain independently classified.

Reviewed source: starter base commit
`8d090f88bf45b9a755808a62c1445beeb005daff` plus the authorized, uncommitted
0.8.1 clarification. This is development guidance, not a published template
upgrade. Reviewed `docs/versioning.md` SHA-256:
`960cc4052cb87696980be23a393553079f254ac8105240dbcbac5244a52c4460`;
`templates/AGENTS.skills-first.md` SHA-256:
`0383bc3330756600b2d9e0ae2393af0143836b7e6bc3b5b8d407e39f361b51b4`.
No adoption lock, component pin, plugin activation or product version is changed.


### November 14, 2026 direct update invocation and tool maintenance

The maintainer explicitly rejected stopping after a version table: the imperative
`gzs-update-dependencies` invocation requests completed updates. Bind that
behavior locally, including when an older installed skill supplies a review
fallback, and update the portable direct-invocation contract. Explicit review
requests and consumer project constraints remain controlling. Reviewed starter
remote main and clean source `0d60d0dc6b6a4a695135a9e1bbcc4e7830171dd2`:
baseline maintenance, Python, Astral alignment, verification, versioning and
changelog guidance. No formal starter/heavy adoption is introduced.

Select 0.12.0 from published v0.11.0 and dependency skill 0.5.0 from 0.4.2;
the new invocation default requires a minor during 0.x. Include the current-tool
refresh and project-owned locked development checks in that finite scope.
Preserve Python 3.14.10 and uv >=0.13.5 compatibility. See the
[maintenance receipt](evidence/2026-11-14-dependency-maintenance.md) for targets,
compatibility, verification and exclusions. No commit, publication or installed
consumer propagation follows from this maintenance request.

### November 15, 2026 architectural-decision contribution

Reviewed current starter `e18c06448ad411668c33777eb7e5e49df4c97ff9` against
selected governing source `f42e6f186f062493c09fc2c2dc935e9a64310e33`.
Versioning, baseline selection and architectural-decision policy are unchanged.
Retain the deliberately selected immutable policy and exact-companion qualification
boundary. Finite scope and 0.12.0 -> 0.13.0 decision are in the existing roadmap;
new skill 0.1.0 and router 0.7.0 add capability. Current seven locked registry
packages, uv/uv_build 0.13.8 and approved-family Python 3.14.10 need no update;
see the candidate-specific [freshness receipt](evidence/2026-11-15-0.13.0-freshness.json).
No universal consumer runtime, release lifecycle or CLI is added. Final review,
package/publication/channel gates and starter propagation stay explicit in the
[implementation checkpoint](review/architectural-decisions-2026-11-15.md).
