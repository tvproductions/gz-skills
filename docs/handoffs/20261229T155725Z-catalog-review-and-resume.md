# Catalog review handoff · December 29, 2026

## Resume point

The [review queue](../review/README.md) now records the ADR approval results
and the remaining Codex selection problem. On resume, check `git status -sb`,
read [backlog item 1](../roadmap.md#current-backlog), and compare the host
with the [selection trials](../review/gzs-test-driven-change-2026-12-11.md#codex-selection-follow-up).
The expected baseline is the published 0.1.2 skill with implicit selection
enabled. A request for regression coverage alone leaves test order open.

If the host build or selection mechanism has changed and requalification is
in scope, rerun the two ordinary prompts in clean projects without the
[optional rule](../../README.md#choosing-test-first-work). Expect zero early
announcements or reads. Confirm that named and natural-language test-first
requests still select the skill and that the workflow reuses an accepted
failure. Keep standalone acceptance open if either side fails. With the
same host and inputs, use the recorded results and move to the
[assurance review](../review/lifecycle-fit-2026-11-14.md#1-review-assurance-roles-together-first)
when requested. This checkpoint grants no new implementation or release scope.

## Results to carry forward

- Across the paired ordinary prompts, Codex opened the skill in four of four
  baseline trials and zero of four with the final project instruction. All
  seven intended selections under that instruction succeeded. The rule is
  optional guidance. Requiring a named invocation lost natural-language
  test-first selection. The default remains available.
- [ADR 0.2.0 review](../review/architectural-decisions-2026-12-23.md#december-28-approval-review)
  accepted the tested contract after 23 explicit-invocation sessions. They
  separated exact approval, retirement and implementation permission.
  Automatic selection was outside these trials. The receipts contain the
  replay instructions. Disposable session traces are local-only.
- [GZ Lite 0.32.0](https://github.com/tvproductions/gzlite/blob/a998c92cf9d7939a66c45466be0aaefe2c99e5ff/bundle.json)
  now selects gz-skills 0.17.1. This supersedes the earlier local-only pin
  report. A consumer's active session still needs its own discovery check.

## Git and verification

At 2026-12-29 15:57:25 UTC, `main` and fetched `origin/main` matched at
`6b24f5ad24382d09ecafb78938393bc40a4a9a22`. The index was empty. The five
unstaged paths were the root README, review queue, roadmap and the two review
records linked above. This fresh handoff joins them in the same documentation
save point. Confirm the containing commit and remote alignment on resume.

The [published release](https://github.com/tvproductions/gz-skills/releases/tag/v0.17.1)
resolves to `5d0259cb12f13bad8dc31951e9e3b68cf0aa562e`. The skills, adapter,
entry point, version mirrors and changelog match the tag. These documentation
updates stay unreleased under the [packaging rules](../packaging.md#release-governance).
GZ Lite 0.31.1 returned `[]` from `gzlite catalog check --root .`.
Node 26.15.1 passed both cases in `node --test tests/opencode_adapter.test.mjs`.
The Agent Skills reference check, names, picker prompts, relative links,
activation review and whitespace checks passed before saving the handoff.
The verification environments were disposable. Use the
[publisher setup](../../README.md#validate) for a fresh checkout.

## Separate work

[Issue 4](https://github.com/tvproductions/gz-skills/issues/4) is open. Its
[design interview draft](https://github.com/tvproductions/gz-skills/tree/feat/design-interview/skills/gzs-design-interview)
was on `feat/design-interview` at `ab360c8` with no open pull request.
Check the latest maintainer direction and review the draft before acting.
It still needs a maintainer decision and a comparison using a real interview.
The local-only branch `handoff-board-and-addendum` at
`96e41a389a7431360b34d01c7a26fd799724e9f3` is outside this sync. Preserve it.
