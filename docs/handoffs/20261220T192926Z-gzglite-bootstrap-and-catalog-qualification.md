# Resume the GZ Go Lite design

## Resume point

Continue the planned `gzglite` 0.1.0 design under
[GZ Lite issue #21](https://github.com/tvproductions/gzlite/issues/21).
Open the sibling `gzglite` checkout or clone the public repository. Verify
its branch and the issue state, then read
[AGENTS.md](https://github.com/tvproductions/gzglite/blob/405cd0149e4b0df02315cb7d42945cfdf1b4062b/AGENTS.md),
the [bootstrap guide](https://github.com/tvproductions/gzglite/blob/405cd0149e4b0df02315cb7d42945cfdf1b4062b/docs/bootstrap.md),
and the [recovered first-release design](https://github.com/tvproductions/gzglite/blob/405cd0149e4b0df02315cb7d42945cfdf1b4062b/docs/design.md).
Use the installed Superpowers design workflow and applicable gz-skills
disciplines. Bring the first-release assessment commands, Go baseline,
portability rules, and host/platform acceptance to a reconciled design for
review. Obtain approval of that design, plus separate approval for any
required new ADR edition, before dependent implementation.

The tracked November 28 handoff and issue preserve the first-release scope,
pins, and migration cases. The original standalone draft remains unavailable.
The maintainer indicated that it was unlikely to be on this machine and
might not be vital. Proceed from the recovered material; the old draft is
optional. Keep the language for local publisher scripts open. The maintainer
identified Python as a likely option and deferred that decision.

## Published bootstrap checkpoint

- `tvproductions/gzglite` is public. Local and remote `main` were clean and
  aligned at `405cd0149e4b0df02315cb7d42945cfdf1b4062b`. The repository
  contains the bootstrap instructions, planned CLI contracts, parity workflow,
  qualification cases, and historical sources. Version 0.1.0 remains a
  planned target.
- The [reference archive](https://github.com/tvproductions/gzglite/tree/405cd0149e4b0df02315cb7d42945cfdf1b4062b/docs/reference)
  preserves 162 exact upstream files and the issue snapshot. GitHub's tree
  matched all 166 archive files, including its index and manifest. The
  `v0.14.1` release-history blob matched the upstream bytes and includes
  both known legacy Go migration identities. The
  [implementation crosswalk](https://github.com/tvproductions/gzglite/blob/405cd0149e4b0df02315cb7d42945cfdf1b4062b/docs/parity-reference.md)
  links the baseline commands and tests. The later `v0.30.0` comparison
  is a separate input for future parity decisions.
- Both projects now have repo-local parity skills. Fresh Codex discovery
  found `gzgl-tier-parity` in GZ Go Lite and `gzl-tier-parity` in GZ Lite.
  GZ Lite's follow-up at `6a0195b2775096790ccc47c858798c1275d5f8df` passed
  [exact-commit CI](https://github.com/tvproductions/gzlite/actions/runs/50668181204).
  Its wheel retains only the adopter update skill. The reciprocal change
  was published from a separate checkout to preserve the original GZ Lite
  worktree's local edits. The current save point covers `gz-skills` only.

## gz-skills qualification and next catalog work

- Retain `gzs-idiomatic-pattern-apply` 0.3.0 for the tested contract.
  Codex verified the missing-baseline stop, separately authorized
  characterization, and scoped recovery under a fixture implementation
  owner. The Go 1.27.5 trial passed the same four behavior cases before
  and after the refactor and passed the full fixture suite. Handback to
  a real installed Superpowers workflow remains unverified.
  [Apply qualification](../review/gzs-idiomatic-pattern-apply-2026-12-11.md#december-20-2026-contract-qualification) ·
  [Go trial](../review/gzs-idiomatic-pattern-apply-2026-12-11.md#december-20-2026-go-fallback-qualification)
- Retain `gzs-architectural-decisions` 0.1.0 for the tested contract.
  The exact released resources match the original B01–B16 evidence. Fresh
  Codex trials covered missing approval, approved reuse, matching
  approval, same-edition text drift, and independent authorized work.
  [ADR qualification](../review/architectural-decisions-2026-11-15.md#december-20-2026-contract-qualification)
- For catalog work in this checkout, the open decision is native selection
  of `gzs-test-driven-change` 0.1.2. Compare an ordinary implementation
  request with an explicit natural-language test-first request. Observe
  whether the skill is selected and whether any active owner loop is
  reused. The current execution evidence already covers the verified red
  and green behavior. Use the observed selection result for the
  keep-or-revise decision.
  [Pending selection evidence](../review/gzs-test-driven-change-2026-12-11.md#candidate-012-qualification) ·
  [Review queue](../review/README.md)

## Save point

At 19:29 UTC on December 20, 2026, local `gz-skills` and fetched
`origin/main` were aligned at
`1bf0af3e1f83735148579f1f1629436072ea8abe`. The worktree held the two review
updates, review queue, and roadmap. This handoff joins those documentation
changes. GitHub lists `v0.16.4` as the current published bundle at
`c1dc0971d5d24ccf40dd98224d8a99033c8d95be`. The shipped skill trees,
adapters, version manifests, and changelog match the published release.
[Release evidence](../evidence/2026-12-20-0.16.4-release.md)

GZ Lite 0.28.2 returned `[]` from the catalog check. Both adapter tests
passed on Node 26.15.1, and all 21 skills passed Agent Skills reference
validation. The maintainer authorized this handoff and Git sync. Use the
[repository continuity and release policy](../../AGENTS.md#session-continuity)
for any later save point.
