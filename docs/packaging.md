# Packaging contracts

The publisher ships a single canonical skill tree as native plugins for Codex, Claude Code and OpenCode 2.x. Install into the authorized project scope and verify the exact revision and fresh-session skill discovery for each supported host. GZ Lite owns consumer snapshot vendoring and lock reconciliation. See the [installation guide](../README.md#install-a-released-native-plugin) and [provenance](provenance.md).

The [Codex marketplace](../.agents/plugins/marketplace.json) and [Claude Code marketplace](../.claude-plugin/marketplace.json) have distinct schemas. Both point to the same published Git tag. OpenCode resolves the tagged Git package named in the consuming project's configuration.

## Native managed plugins

- [`.codex-plugin/plugin.json`](../.codex-plugin/plugin.json) exposes the flat
  canonical `skills/` directory. Validate the candidate with the Codex plugin validator.
- [`.claude-plugin/plugin.json`](../.claude-plugin/plugin.json) explicitly lists
  all promoted skills. Validate its repository marketplace with
  `claude plugin validate . --strict`.
- [`package.json`](../package.json) exposes the package-local
  [OpenCode v2 adapter](../adapters/opencode/gz-skills.js). OpenCode's managed
  runtime loads the adapter, which registers every canonical `SKILL.md` through
  its skill transform. The package has no Node dependency or project toolchain
  requirement.

Claude's `disable-model-invocation` frontmatter and Codex's explicit-invocation
metadata are not mutually accepted by the Codex plugin validator. The canonical
tree therefore uses `agents/openai.yaml` for Codex policy.

The `v0.2.0` Claude package deliberately ships that canonical Agent Skills tree
unchanged. It does not build a Claude-specific transformed copy. Explicit-only
intent remains part of each affected skill's activation description and
authority boundary, while Codex additionally enforces its invocation policy
through `agents/openai.yaml`. This is a documented 0.x harness limitation, not
permission for an implicitly selected skill to perform a remote mutation.

## Release identity

The OpenCode package manifest and both native plugin manifests carry the same
bundle version. Each skill records its own version. The validated immutable tag
identifies the published tree. Stable promotion requires the individual skill
and [catalog reviews](review/README.md).

## Release governance

Read [the repository release-policy binding](release-policy.md) and its canonical
starter source before preparing a release. The starter owns shared policy;
this document owns gz-skills publication details. Complete the source consistency
check and record applicable differences before claiming alignment. Every future
bundle or independently versioned skill major, including 1.0.0, requires a newly
written PRD under that policy as well as the existing stable-contract review.
Select coherent minor-release bundles; compatible patches add no new baseline
obligations. Published versions and historical evidence remain unchanged.

A version in `main` is a candidate, not a release. The remote immutable tag
identifies the released catalog. A plugin cache or a manifest's version string
does not prove that a release exists. Check each harness's publication and
installation state separately.

### Follow version changes through publication

Git sync checks pending version changes against the last published release,
including changes already committed on `main`. This repository's standing
publication authority is recorded in [AGENTS.md](../AGENTS.md): sync requests
covering such changes continue through the release procedure below unless the
user explicitly defers publication. Report Git alignment and release completion
separately. A blocked release remains outstanding; a version bump or successful
push cannot close it. The portable Git sync skill discovers this policy and
keeps the release workflow as the owner of publication.

### Decide versions from the last released tag

Compare each changed skill with its version at the last release tag. The skill
contract includes its invocation, activation, workflow, output, safety, and
authorization behavior. Version the bundle separately for changes to its catalog
membership and native plugin distribution contract. A packaged skill change
also advances the bundle even if catalog membership stays the same. Record the
reason and consumer impact in `CHANGELOG.md`; the highest applicable change sets
each next version.

While a bundle or skill is in the 0.x development series, advance its minor
version for a new capability or a changed contract, including an incompatible
change. Advance its patch version for a compatible correction. Call out breaking
behavior and any migration in the changelog. An individual skill reaches 1.0.0
only after its one-by-one review accepts a stable public contract; the bundle
reaches 1.0.0 only after the catalog review is complete. Once an identity is
stable, use major for incompatible contracts, minor for compatible capabilities,
and patch for compatible fixes. Repository-only tests and documentation do not
advance skill versions. Pending versions can be amended before publication;
released versions and tags are immutable.

### Publish a bundle

1. Compare the candidate against the last published tag. Reconcile the selected scope, independent skill versions, three manifest versions, changelog and migration instructions.
2. Run the README catalog and adapter gates, validate the skill trees and both native manifests, and rehearse discovery in disposable project scope. Record outcomes, exact source and host versions. Resolve findings before release.
3. Once authorized, date the changelog, create the release commit and tag it immutably. Verify the remote tag resolves to the validated commit. Publish the corresponding GitHub Release and verify its source identity.
4. Advance both repository marketplace entries to the published tag in a separate change and update installation examples. Verify the marketplace sources and exact installed revisions in disposable Codex and Claude Code projects. Verify OpenCode 2.x loads the tagged Git package and its skills. Record fresh-session results and remaining channel gaps.

Consumer updates, public-directory submission and tier pin propagation have their own owners and authorization.
