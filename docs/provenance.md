# Skill provenance

Native plugin consumers record the marketplace or Git source, published tag and resolved full commit SHA. Verify that the project enables the intended source and that a fresh session discovers its skills. The harness manages its installed cache.

## Consumer-owned snapshots

GZ Lite 0.14.0 reads the existing `gz-skills.lock.json` format. Each entry records the canonical skill name and version, repository, revision, source path, installed path and SHA-256 of the complete skill tree. Commit the reviewed lock alongside the installed source. See the [vendor commands](../README.md#vendor-snapshots-with-gz-lite) and the [historical lock schema](https://github.com/tvproductions/gz-skills/blob/0cbd2359c64b473d6c109e1296118f2475057fbc/schemas/skill-lock.schema.json).

Inspect the current lock and preview an update against the intended immutable source revision. Changed or missing locked installations block apply during preflight. Preserve edits and obtain an explicit reconciliation decision. If a former skill name is unavailable upstream, an apply may update other clean entries and still return a blocked result. Review the resulting lock and every reported outcome.

For each rename, identify the old path and lock entry, preserve any project changes, and review removal of the old entry and copy with their owner. Install the replacement by its new canonical name at the selected revision, verify the tree and update any saved invocations. Keep one copy per discovery scope.
