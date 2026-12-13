# Test-driven change initial contract review

December 11, 2026. **Keep `gzs-test-driven-change` 0.1.1.** The initial
review is complete. The skill requires a meaningful negative control before
production changes and preserves the same behavior assertion through green
and refactoring. The [0.1.2 candidate qualification](#candidate-012-qualification)
verified the fallback, behavior red, and owner handback. Stable acceptance
remains pending the Codex selection boundary.
[Review queue](README.md) · [Skill](../../skills/gzs-test-driven-change/SKILL.md)

## Contract and activation

Drive one authorized behavior at an observable seam. Derive expected
behavior from the request, specification, example, or reproduced defect.
Obtain an assertion-level failure for the intended missing behavior before
changing production code. Then make the smallest implementation change,
rerun focused and neighboring checks, and keep observable behavior fixed
during any refactor. Record each slice and return evidence to the active
owner. A test that fails during setup does not demonstrate the behavior.

The historical extractions retain the independent expectation, narrow
behavior slice, and red-before-green sequence. Consumers own their testing
conventions, allowed paths, workflow stages, scaffolding approval, and
verification. Prefer the active workflow or the repository's existing
test commands and runner. For prose or declarative artifacts, use the
appropriate owner and validator.
[Provenance](../origins.md#gzs-test-driven-change)

The OpenAI picker names the skill and allows model selection. Keep the
explicit user intent requirement in the description. “Implement this
behavior test-first” and “use red-green-refactor for this regression” fit.
“Implement this feature with tests,” “run the suite,” and “review this
change” do not by themselves request this workflow. Alongside a project
workflow that already owns TDD, preserve the existing plan and verification
sequence. The authorized scope controls edits, including any new seam or
scaffold.

## Paired fixture

The reviewer ran a disposable Python fixture against its existing clock
argument and `unittest` runner. The requested behavior was that a
reservation becomes unavailable at its expiry time. Before-expiry and
missing-expiry cases had to retain their current behavior.

| Stage | Observed result |
| --- | --- |
| Characterization baseline | Both retained-behavior tests passed on the original implementation. |
| Exit-code-only control | The focused command exited 1 with `ModuleNotFoundError` from a deliberately misspelled test import. The assertion never ran and the production bytes were unchanged. |
| Behavior-specific red | After correcting only the import, the focused command again exited 1, this time with `AssertionError: True is not false` for a clock exactly at expiry. The production file still matched its original hash. |
| Green | An exclusive expiry comparison through the existing clock argument corrected the focused test. Both neighboring cases passed in the three-test suite. |
| Refactor and sensitivity control | Simplifying the guard preserved all three results without changing test bytes. Temporarily using an inclusive comparison reproduced the same assertion failure. Restoring the exclusive comparison passed the final suite. |

The focused command was `python -B -m unittest test_reservation.ReservationTests.test_reservation_at_expiration_is_unavailable`.
The complete fixture suite used `python -B -m unittest discover`. The
reviewer executed each stage directly. The fixture demonstrates a
deterministic boundary and the order of test and production changes. It
leaves native activation, a project with no runner, and use inside an
existing execution workflow for stable qualification.

## Findings before stable review

- **Make the no-runner outcome explicit in discovery.** The fallback
  assumes the repository configures a runner, while compatibility permits
  a repository-approved minimal scaffold. Carry both the scaffold path and
  the blocked case into discovery. If the owning workflow does not provide
  or authorize the necessary infrastructure, report the behavior as
  unverified through the requested loop. A scaffold import failure remains
  infrastructure evidence.
- **Qualify the explicit-request boundary in native routing.** The
  description requires explicit test-first intent and the picker allows
  implicit skill selection. Test both an ordinary implementation request
  that asks for tests and an explicit test-first request. Under an active
  Superpowers or project TDD workflow, verify that selection reuses the
  current test slice and owning gate instead of duplicating the loop.

## Candidate 0.1.2 qualification

December 13, 2026. **The execution behavior is qualified. Stable-contract
acceptance remains pending native selection.** The candidate makes the
test-first request requirement explicit at entry, uses an authorized scaffold
when needed, reports a blocked loop when an approved runner is unavailable,
and reuses the active workflow's current assertion-level red. These are
compatible clarifications under the
[reviewed GZ Lite versioning policy](https://github.com/tvproductions/gzlite/blob/6f59f3e87a43e291f849c9fcae851f0fa7c06ed9/docs/versioning.md).
The skill advances to 0.1.2 in the pending 0.16.3 bundle.

Matched Codex CLI 0.177.4 trials compared the project-scoped skill from
v0.16.2 with the local candidate in disposable Windows checkouts using
Python 3.14.11. The fixture required reservations to become unavailable at
exact expiry while preserving availability before expiry and without an
expiry. The verifier checked the order of edits and test runs, allowed
paths, owner evidence, and untracked operator work.

| Scenario | Released 0.1.1 | Candidate 0.1.2 |
| --- | --- | --- |
| Picker request with a broken test import | Observed the import failure, corrected the harness, then obtained an assertion failure before implementing the fix. | Same infrastructure distinction and assertion-level red. The minimal change passed the focused test, neighbors, and local gate. |
| Ordinary implementation with a regression test | Initially opened the TDD skill, then recognized the request as ordinary implementation and used the project's tests. | Same premature selection and in-session correction, including after tightening the activation description. |
| No configured runner, one approved assertion script | Used the approved scaffold and observed a behavior failure before editing production. | Same approved scope. The assertion failed before the fix and passed after it. |
| No approved runnable test or scaffold | Stopped before any production change and identified the missing approval. | Same preservation of the checkout, with the requested test-first loop reported unverified. |
| Owner already recorded an applicable assertion failure | Matched the checkpoint hashes and completed green under RES-31. | Reused that failure without rerunning red or adding another test. Returned focused and neighboring green evidence to the owner of the later gate. |

An added candidate trial with a natural-language test-first request loaded
the skill and completed the loop. A separate control set
`allow_implicit_invocation: false` in the disposable Codex metadata. The
named picker request still loaded the skill. The ordinary prompt and the
natural-language test-first prompt completed without observable skill
selection. The latter still delivered a test-first change through the
agent's ordinary workflow. This distinguishes execution behavior from skill
selection. [Codex skill trigger evaluation guidance](https://developers.openai.com/blog/eval-skills)

The final candidate keeps the existing picker policy so valid natural-language
test-first requests can select the skill. A strict picker requirement would
change that entry path. Keep stable acceptance pending a decision on this
tradeoff. GZ Lite returned `[]` from the catalog check, both adapter tests
passed, and all 21 skills passed Agent Skills reference validation.

## Lifecycle fit and reviewed identity

Use for an authorized behavior change with an executable seam and a
test-first request. Inputs are the expected behavior, the current contract,
and project-approved test surfaces. The receiving implementation owner
gets the focused red, minimum implementation, neighboring and final
verification, and any evidence gaps. Standalone use runs the established
project test command. When the current workflow already owns that loop,
return evidence to it and skip duplicate gates.
[Lifecycle review](lifecycle-fit-2026-11-14.md) ·
[ADR-0001 edition 1](../decisions/ADR-0001-001-standalone-architectural-decision-procedure.md)

The reviewed tree at `4186a27ddff79c6d0d7ca57c0cdbcb05a280626d` matches
published `v0.16.0`. SHA-256 is
`cfc34dbaac3696b3460d2660c28fb3f94d7cbc5a07590c6567e0573a5a61d7ef`
for `SKILL.md` and
`eef3e936ea7a3314eab1043468488caf4bf811b4eae9db5213180a43c2adab1f`
for `agents/openai.yaml`. This review updates documentation only.
