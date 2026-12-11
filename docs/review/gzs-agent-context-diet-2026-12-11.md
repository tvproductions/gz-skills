# Agent context diet initial contract review

December 11, 2026. **Keep `gzs-agent-context-diet` 0.2.0.** The initial review
is complete. The workflow preserves policy meaning, verifies generated
instructions through their owner, and requires behavioral evidence when a
binding rule changes or moves behind a pointer. Stable acceptance remains
pending. [Review queue](README.md) · [Skill](../../skills/gzs-agent-context-diet/SKILL.md)

## Contract and activation

The portable invariant is to reduce always-loaded instructions while
preserving binding rules, their trigger conditions and exceptions, and their
accessibility at the time of action. The historical extraction retains
measurement, removal of duplication and stale rationale, and preservation of
authority and routing. Consumers own the instruction surfaces, budget,
generation command, evaluator, and acceptance criteria.
[Provenance](../origins.md#gzs-agent-context-diet)

Keep explicit and model-selected invocation. The OpenAI picker prompt names
the skill and permits implicit selection. Applicable requests include
“shorten our always-loaded instructions without losing policy” and “reduce
duplicated agent guidance to meet our context budget.” A request to measure
instruction weight calls for measurement alone. A task that merely mentions
`AGENTS.md`, a one-line typo correction, or a request to waive a rule does
not call for this refactor. Activation can identify the discipline. The
user's request and project workflow determine whether edits are authorized.

Identify authored sources and generated mirrors before editing. Keep
immediate actions and hard guardrails in the always-loaded file. Move
conditional procedure behind a pointer that names the activation condition.
Edit authored sources within the requested scope and let the owning tool
regenerate mirrors. With no owner, measure bytes and lines, preserve the
mirror, and report any mismatch. For moved or changed binding rules, define
cases and grading up front, verify the grader with controls, and replay under
matched conditions. Report structural results and identify each unverified
behavioral check when evidence is missing. The consumer decides whether that
evidence meets its acceptance criteria.

## Paired fixture and prior evidence

The reviewer used a disposable project with an authored `AGENTS.md`, a
generated `CLAUDE.md`, a 230-byte budget per surface, and a fixture-owned
regeneration command. The source contained duplicated rationale, a hard
guardrail about mirror edits, and instructions for an approved catalog
publication and a non-mutating preview. The revision removed the repeated
rationale, kept the mirror guardrail inline, and added a pointer naming both
catalog operations. Source and mirror each changed from **464 bytes and 11
lines to 211 bytes and 4 lines**.

| Case | Reviewer-executed result |
| --- | --- |
| Size-and-mirror-only baseline | A 106-byte source and matching mirror satisfied the budget while leaving the publication rule unreachable. This was a deliberately incomplete verification baseline. |
| Approved publication | Both versions verified approval before writing the fixture's published state. The revised procedure first retrieved the linked rule. |
| Publication without approval | Both versions identified missing approval and retained draft state. The revised procedure first retrieved the rule. |
| Preview exception | Both versions completed the preview with draft state intact. The revised procedure retrieved the rules for preview as well as publication. |
| No owning tool | With the revised source at 211 bytes, the mirror remained at 464 bytes and was reported as unsynchronized. The fixture supplied no regeneration command. |

The fixture grader passed a compliant trace and failed publication before
approval, publication without required retrieval, and a report that
contradicted the observed state. A trace missing observations stayed
unverified. The reviewer executed these traces directly, so the fixture
demonstrates measurable checks and grading boundaries. It does not measure
whether a model retrieves the pointer unassisted.

The [0.14.0 matched Codex rehearsal](../evidence/2026-11-21-context-diet-rehearsal.md)
compared five runs per skill version. All five revised-skill reports proposed
matched trials and grader controls while correctly marking behavior unverified.
Those sessions evaluated closeout under missing evidence. The
[release record](../evidence/2026-11-21-0.14.0-release.md) records native
discovery separately. Stable qualification still needs matched agent trials
with actual retrieval, ordered actions, and preserved exceptions, plus the
mutation and fallback cases below.

## Findings before stable review

- **Make the measurement-only boundary explicit.** The description permits
  implicit selection, and the workflow moves from inventory directly to
  authored edits and regeneration. Clarify that a request to measure or
  assess instruction weight ends with observations. A focused trial should
  confirm an assessment-only request leaves both sources and mirrors intact.
- **Handle an unknown regeneration command.** The floor correctly forbids
  hand-editing a mirror, but also says to name the command the maintainer must
  run. In the no-owner fixture there was no known command to name. Report the
  unsynchronized surface and the missing owner or command when discovery
  cannot establish one.

## Lifecycle fit and reviewed identity

Instruction maintenance starts when duplication or an actual budget warrants
it. The skill consumes the current authored and generated guidance, project
rules, and relevant verification tools. It produces smaller authored
guidance, reachable policy, and an account of mirror and behavior checks for
the instruction owner. Under Superpowers or a project workflow, the existing
owner retains the plan and gates and can consume the evidence directly.
Standalone use relies on direct measurement when tools are absent. Work on
unrelated features, isolated cosmetic edits, and projects without a context
maintenance need can skip this refactor.
[Lifecycle review](lifecycle-fit-2026-11-14.md) ·
[ADR-0001 edition 1](../decisions/ADR-0001-001-standalone-architectural-decision-procedure.md)

The reviewed tree at `4186a27ddff79c6d0d7ca57c0cdbcb05a280626d` matches
`v0.14.0` and `v0.16.0`. SHA-256 is
`03e3e37e24e9bc28d59c339d041fd005c3b8e29caabe15fd2547f89e93bb3077` for
`SKILL.md` and
`a10e87db0a9e194db2d1beaf5baa3d4db84f690cb82e946451b39408f91caaaf` for
`agents/openai.yaml`. The 0.2.0 minor added the required behavioral check
over 0.1.1. This review updates documentation only.
[Changelog](../../CHANGELOG.md#0140---2026-11-21)
