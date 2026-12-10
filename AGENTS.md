# gz-skills agent guidance

Build this repository as the canonical, vendor-neutral library of portable
GovZero skills.

## Source and boundary

- Author skills only under `skills/<skill-name>/`.
- Keep project-specific commands, paths, versions, branch names, and governance
  ceremonies in the consuming project.
- Preserve the invariant and completion criteria shared by proven project
  implementations.
- Treat `.agents/skills`, `.claude/skills`, `.codex/skills`, and `.github/skills`
  as consumer installation surfaces. Do not add generated mirrors here.
- This is a lightweight alternative/cousin to `gzkit`, not an integration layer.
  Do not design interoperability, adapters, installation surfaces or command
  dependencies for `gzkit`. Historical extraction provenance is not integration.
  Preserve the setup guard that prevents mixing the ecosystems in one project.
- Prefer portable primitives beneath project orchestrators. This repository owns
  standalone horizontal disciplines; adopting project workflows own
  lifecycle stages, governance state, gates, receipts, locks, and attestation.
- Each `gzs-*` skill works standalone. When an adopting project workflow is
  already active, the portable skill must respect it rather than duplicate,
  bypass, or create parallel lifecycle state. This general precedence rule
  establishes no interoperability contract with another ecosystem.

## Adopting-project ecosystem direction

- Teach both capability cases: gz-skills independently present, and gz-skills
  complementing installed Superpowers. Select from actual installed guidance;
  do not equate plugin presence with a lite/heavy choice or integrated readiness.
  Route authorized action into its owner and continue to completion. Preserve
  advice-only requests and existing approvals; avoid duplicate development
  processes, verification, tracking or handoffs.
- Read `docs/proposals/lightweight-sdd-ecosystem.md` before work on the lite or
  heavy project profiles or their integration. It records the candidate design,
  ownership boundaries, and unresolved proof work; do not describe it as shipped.
- Keep Superpowers feature workflows and Superpowers Backplane's issue graph,
  traceability, derived views, and releases in their owning repositories. Curate
  the four proposed MPAS adaptations here with attribution, not as a required
  fourth installed plugin.
- SP-BP is a Python project: its catalog, reconciliation, trace and V&V, views,
  release logic, CLI/helpers, and tests belong in Python. Keep host adapters
  minimal and delegated to that core. Do not infer Go from the vendor-neutral
  skill boundary. SP-BP owns its exact Python runtime and packaging policy.
- Carry the approved heavy profile's constitution, PRD, architecture, ADR, TDD,
  BDD, DDD and proportionate hexagonal preferences into adopting-project guidance
  under Backplane's mode authority. Do not impose those architecture/workflow
  preferences on this skill library or require blanket rewrites. This repository
  separately adopts the starter's major-release PRD requirement through its
  release-policy binding.
- Use `docs/guides/heavy-python-environment.md` to resolve each consumer's
  governing policy, including its adopted starter revision. Setup and dependency
  maintenance follow that authority; keep no competing runtime/tool/package
  baseline in portable skills. Missing or unavailable authority stays unresolved.
- Preserve the project settings file's narrow `schema_version` and `profile`
  contract until a schema extension and migration are designed and tested.

## Template policy alignment

- The maintainer's authoritative engineering and release policy source is
  [GZ Lite](https://github.com/tvproductions/gzlite).
  Follow this repository's binding in [docs/release-policy.md](docs/release-policy.md).
  Check the source before release preparation, at scoped policy/tooling maintenance,
  and when notified of relevant changes; record the reviewed revision, decisions,
  gaps and approved exceptions. Local summaries do not supersede that source.
- Adopt its SemVer, coherent minor-release bundling and prospective new-PRD rule
  for every bundle or independently versioned skill major, including 1.0.0.
  Preserve historical releases and the additional individual/catalog review gates.
- Backplane owns requirements tracking, labels, backlog/release monitoring,
  handoffs and lite/heavy mode definitions. Refer to its mode authority; keep
  the existing setup settings contract and explicit profile choices intact.
- This is repository governance, not formal template adoption. Do not bootstrap
  the starter bundle here or impose these policies on unrelated skill consumers.
  Portable skills continue to discover and obey each consumer's policy.

## Skill contract

- Follow the open Agent Skills directory and frontmatter specification.
- Prefix public skill names with `gzs-` to identify the `gz-skills` release
  contract and avoid collisions with project-local `gz-*` skills.
- Apply `gzs-` to the skill directory, frontmatter `name`, and invocation token.
  Keep headings and UI display names human-readable; prefer the established
  `GovZero ...` labels rather than exposing a raw identifier as display copy.
- Keep each skill focused on one user goal.
- Put branch-specific detail in `references/` and place deterministic operations in the owning tier package.
- Store GovZero-specific string metadata under `metadata` keys prefixed with
  `govzero-`.
- Use `agents/openai.yaml` only for OpenAI UI metadata or invocation policy; the
  workflow must remain usable when a harness ignores that file.
- Remote-mutating skills default to explicit invocation where the harness
  supports it.

## Versioning and provenance

- Follow Semantic Versioning 2.0.0 for both the bundle and each skill. With
  every shipped skill or bundle change, compare against the last released tag,
  maintain the correct pending version and `CHANGELOG.md` entry in the same
  change, and record the reason.
  Follow the release gates in `docs/packaging.md`. An unreleased version may be
  corrected; never decrement, change, or reuse a published version.
- Keep the bundle version synchronized across
  `.codex-plugin/plugin.json`, `.claude-plugin/plugin.json`, and `package.json`.
  During 0.x development, use minor for new or incompatible bundle capability
  and patch for compatible corrections. Promote the bundle to 1.0.0 only after
  the catalog review. Thereafter use major for incompatible native distribution or
  bundle contracts; minor for compatible capability; and patch for fixes.
  Any changed released skill tree also advances the bundle version.
- Version each skill independently with `metadata.govzero-version`. During 0.x
  development, use minor for new or incompatible skill capability and patch for
  compatible corrections. Promote a skill to 1.0.0 only after its individual
  review accepts a stable contract. Thereafter use major for incompatible
  invocation, workflow, safety, or authorization changes; minor for compatible
  capability; and patch for fixes, prompts, activation metadata, or resources.
  Repository-only tests and documentation do not change a skill version.
- Classify every addition, removal, or edit under `skills/`, including
  behavior-preserving refactors and packaged resources. Start a new skill at
  0.1.0. Raise the version of a changed released skill by at least a patch;
  multiple pending edits may share one version if it covers the highest change
  since release. Record skill removals and migration in the changelog and
  advance the bundle version.
- Record every user-visible bundle or skill change under `Unreleased` in
  `CHANGELOG.md`. At release, rename that section to the released bundle version
  and ISO date, then create a fresh `Unreleased` section.
- Publish the catalog through native plugins for Codex, Claude Code and OpenCode 2.x.
  Use an immutable tag, retain project-scoped settings and verify the installed revision
  and fresh-session skill discovery separately. Consumer-owned vendoring belongs to
  the tier's vendor command. Preserve local edits during reviewed lock reconciliation.
- Treat versions on `main` as candidates. A release requires the validated
  immutable tag and channel-specific publication and install evidence. Keep the
  Codex and Claude marketplace manifests separately pinned to the same
  released tag. Validate each harness schema and install from that tag before
  claiming availability. Do not call a Codex, Claude Code, or OpenCode plugin
  published based on a manifest or local cache.
  Do not install both a managed plugin and vendored copy into one discovery scope.
- In this repository, a Git sync request covering unpublished bundle or skill
  version changes also authorizes publication of the selected coherent bundle
  through `docs/packaging.md`. Include already committed pending changes when
  comparing with the last published release. Complete release preparation,
  ordinary release commits/pushes, immutable tagging, GitHub publication and
  disposable channel acceptance without another permission round. An explicit
  no-release, prepare-only or deferral instruction controls. Without a pending
  version change, sync requires no new release. Preserve all release gates and
  report blocked or partial publication honestly; consumer propagation and public-directory or
  registry publication remain separate. This standing authority is local to
  gz-skills and does not become a portable skill default.

## Publisher tooling

Publish the canonical prose skills and their references. The OpenCode ESM entry
point and adapter are the only shipped executable code. Keep the adapter test.
Use direct Git and GitHub commands for authorized repository operations.
The publisher gate uses GZ Lite for catalog checks and Node for its adapter test.
The consuming project owns its runtime, dependencies, settings and tool policy.
Direct invocation of `gzs-update-dependencies` requests completed maintenance.
Review only for an explicit check, assessment or no-changes request. Preserve
runtime-family policy and separate approvals, including when using older skill copies.

## Session continuity

Use the [catalog's handoff and resume workflow](skills/gzs-router/SKILL.md#handoff-and-resume).
Store this repository's handoffs in `docs/handoffs/`. Apply the standing release
policy above when Git sync covers unpublished version changes.

## Validation

Before handoff, run `gzlite catalog check --root .` and expect `[]`. Run
`node --test tests/opencode_adapter.test.mjs` and verify all adapter cases pass.
Then complete the skill review.

1. Validate every `skills/*/SKILL.md` against the Agent Skills specification.
2. Confirm the frontmatter name matches its parent directory.
3. Confirm every relative file link resolves.
4. Confirm each `agents/openai.yaml` default prompt names its skill explicitly.
5. Review activation descriptions for both intended and unintended triggers.

Preserve user changes. Do not commit or push unless explicitly requested.

## Architectural decisions

During design, execution and review, follow the immutable selected
[architectural-decision policy](https://github.com/tvproductions/gz-starter/blob/f42e6f186f062493c09fc2c2dc935e9a64310e33/docs/engineering/architectural-decisions.md),
reuse approved records in `docs/decisions/`, and read the canonical
[portable procedure](skills/gzs-architectural-decisions/SKILL.md).
Require separate explicit human approval of an identified new/replacement edition
before dependent implementation. Preserve actual approval and reviewed content;
continue independent authorized work. This publisher binding adds no consumer
runtime, release or lifecycle requirement. Qualification remains explicit in the
owning design/plan and release evidence; a binding alone proves no availability.
