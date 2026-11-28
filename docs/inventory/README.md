# Preserved skill inventory

This directory preserves the evidence behind the initial GovZero extraction.
The JSON files are snapshots, not live generated mirrors.

## Snapshots

- [`skill-inventory-2026-08-23.json`](skill-inventory-2026-08-23.json) records
  all 198 unique declared names found across 1,010 skill installations, with
  projects, surfaces, descriptions, and content-variant counts.
- [`user-skill-candidates-2026-08-23.json`](user-skill-candidates-2026-08-23.json)
  records 144 candidate user-authored names from canonical GovZero and
  project-local source surfaces after separating installed Matt Pocock and
  Superpowers copies.

The candidate label establishes likely ownership, not portability. Domain,
vendor, harness, thin-wrapper, and GovZero-runtime classification still applies.

## Extracted source mappings

| Portable skill | Source names represented |
| --- | --- |
| `gzs-agent-context-diet` | `gz-context-diet` |
| `gzs-cross-platform` | `cross-platform` |
| `gzs-git-sync` | `git-sync`, `gz-git-sync` |
| `gzs-intent-audit` | `gz-intent-trace` |
| `gzs-plan-audit` | `gz-plan-audit` |
| `gzs-quality-gate` | `gz-check`, `quality-gate`, `quality-check` |
| `gzs-repository-hygiene` | `gz-tidy`, `repo-hygiene`, `maintenance-qa` |
| `gzs-session-handoff` | `gz-session-handoff` |
| `gzs-router` | `gz-skill-router` |
| `gzs-tech-debt-review` | `gz-tech-debt-review` |
| `gzs-update-dependencies` | `gz-deps-upgrade`, `refresh-dependencies`, `hygiene` |

See [`../origins.md`](../origins.md) for source revisions and
[`../catalog-audit-2026-08-23.md`](../catalog-audit-2026-08-23.md) for the
admission decisions.

## Current inventory

Use `gzlite catalog inventory --root .` to list skills authored in this checkout.
The historical cross-project extraction had a different scope. Its [inventory script](https://github.com/tvproductions/gz-skills/blob/0cbd2359c64b473d6c109e1296118f2475057fbc/scripts/inventory_skills.py) is preserved with the released source. Keep dated snapshots intact unless a separate inventory refresh is authorized.
