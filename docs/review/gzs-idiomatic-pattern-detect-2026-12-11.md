# Idiomatic pattern detection initial contract review

December 11, 2026. **Keep `gzs-idiomatic-pattern-detect` 0.3.0.** The
initial review is complete. The skill distinguishes concrete simplifications
from abstractions that preserve caller contracts. Stable acceptance remains
pending qualification of native selection and the handoff of candidate
evidence. [Review queue](README.md) ·
[Skill](../../skills/gzs-idiomatic-pattern-detect/SKILL.md)

## Contract and activation

Resolve a bounded code surface, its language and supported runtime, then
inspect a pattern through its construction, callers, state, variation,
and effects. For potential simplifications, name a supported idiom and the
contracts it must preserve. Record a refactor candidate, defer when evidence
or policy is missing, or retain an abstraction that serves an actual role.
Scanner hits are leads. Direct inspection of source and callers is available
when a scanner or external example corpus is absent.

The historical Python extraction retains role mapping, a concrete
alternative, and an evidenced disposition. The generalized 0.3.0
skill preserves that invariant and ships a Python reference. The consuming
project owns its runtime, language conventions, scanners, and workflow.
Use its supported documentation and the shared review for other languages
until a packaged reference is available.
[Provenance](../origins.md#gzs-pythonic-pattern-detect-and-gzs-pythonic-pattern-apply) ·
[Changelog](../../CHANGELOG.md#0150---2026-11-28)

Keep explicit and model-selected invocation. The OpenAI picker names the
skill and permits implicit selection. “Which wrappers in this module can
be replaced by callables?” and “review this dispatcher for concrete
language-native alternatives” fit. An ordinary diff review, broad debt
inventory, or request to implement a selected refactor belongs with its
own workflow. Detection reports candidates and missing evidence without
editing code or creating work items.

## Paired fixture

The reviewer inspected a disposable Python fixture with three apparent
single-method formatter classes. The project's declared support included
Python 3.9, while its development pin was 3.14. A local static shape
comparison found all three classes. The semantic review examined their
callers and observable behavior without using a project scanner.

| Case | Observed result |
| --- | --- |
| Refactor candidate | `labels.py:1–7` instantiated a private stateless class at its single call site. The public function's results matched a direct string operation on padded text, empty text, and a non-ASCII example. Recommend simplifying the private wrapper and preserving the public function and its existing result and error behavior. The three examples are a focused proposed verification seam. |
| Retain | `plugins.py:1–9` enforced a subclass boundary, and `plugins.py:12–18` supplied a stateful implementation. Registration and repeated calls returned `1:A` and `2:B`. Substituting a bare callable raised a type error at registration. The shape was a false positive for a callable substitution. |
| Defer | `dispatch.py:1–6` indicated that deployment selected the class outside the repository. The required constructor or extension contract could not be established with the available source. |
| Runtime constraint | The development interpreter parsed structural matching and its Python 3.9 grammar model rejected it. The project's declared support excluded that proposal despite its newer local pin. This check used a grammar model rather than an actual Python 3.9 runtime. [Python 3.10 documentation](https://docs.python.org/3.10/whatsnew/3.10.html#pep-634-structural-pattern-matching) |

All fixture file hashes matched before and after inspection and the focused
probes. The reviewer executed the cases directly. They establish the
dispositions for this fixture. Native activation, multi-language routing,
and inter-skill continuation remain unverified.

## Findings before stable review

- **Qualify activation from the observed code shape.** The activation
  description refers to patterns imported from another language, while the
  procedure judges the pattern by observable roles. Native trials should
  confirm that a concrete simplification request works when the origin of
  the pattern is unknown, and that a broad style request does not turn into
  a rewrite. Select the relevant language per reviewed surface in a project
  with more than one implementation language.
- **Qualify candidate transfer to the implementation owner.** The output
  names location, role, target, risks, and a verification seam. Verify that
  these reach the receiving workflow with the reviewed scope and current
  caller evidence intact. If intervening edits change the role, support
  range, or extension contract, revalidate the candidate before an
  authorized refactor. A detection report itself conveys no edit authority.

## Lifecycle fit and reviewed identity

Use for a specific code shape whose maintenance cost and replacement
are in question. The design or maintenance owner receives a supported
candidate and the smallest useful verification seam, or a justified
retain or defer decision. The standalone review works from source.
Alongside Superpowers or an active project workflow, return the finding
to its owner and skip equivalent diagnosis already completed there.
[Lifecycle review](lifecycle-fit-2026-11-14.md) ·
[ADR-0001 edition 1](../decisions/ADR-0001-001-standalone-architectural-decision-procedure.md)

The skill tree at `4186a27ddff79c6d0d7ca57c0cdbcb05a280626d` matches
`v0.15.0` and `v0.16.0`. SHA-256 is
`62ca5f4ee1d0be717d89bc14bdd80f46dfd92c745c9e72b3d43e4f09f95215d6`
for `SKILL.md`,
`3548b6b6673dd73945f10b6f2e69a83ad79d571ab64cc4933e8aaa8dc73b85d3`
for `agents/openai.yaml`, and
`f617a4b47b9fc9b8772d0a20d824c0343e3f9d3a572a7592a3a509e6c4aa020e`
for `references/python.md`. This review updates documentation only.
