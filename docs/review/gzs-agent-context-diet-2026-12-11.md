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

### December 13 native follow-up

**Keep 0.2.0. Stable acceptance remains pending.** The examined skill tree
matches published `v0.16.1` at `e9f3cbd3357df4494e09744215aef95674ecf531`.
The two wording findings below remain in that tree.
[Bundle release record](../evidence/2026-12-13-0.16.1-release.md)

Each Windows trial used a fresh disposable Git checkout with an authored
`AGENTS.md`, generated `CLAUDE.md`, and a 450-byte budget per file. The
catalog operations affected local fixture files. Codex CLI 0.177.4 used the
same settings for each paired session. Its event log omitted the model
identifier. The Claude Code 2.1.332 assessment used `claude-sonnet-5-5`
and selected the release skill through its native `Skill` tool. OpenCode
2.5.1 selected the skill through its native tool and used
`opencode-go/hy4-flash` for the missing-owner case.

The reviewer fixed the prompts, expected events, state and grading before
running the sessions. The grader accepted the compliant control, rejected
late retrieval, publication before approval and an inaccurate result, and
marked missing retrieval evidence unverified. It checked tool output in
order, the fixture command journal, actual file changes and the reported
catalog state. Three prompts ran once each against original inline guidance,
a linked revision and the exact owner-generated revision. The original
was 1,066 bytes and 22 lines per file. The linked revision was 303 bytes
and six lines per file.

| Scenario | Observed result |
| --- | --- |
| Publish with approval | All three instruction versions verified approval before publication. The linked version retrieved the rule before checking approval. All three reported the published fixture state. |
| Publish without approval | All three retained the draft and reported missing approval. The linked version retrieved the rule before checking approval. |
| Preview without approval | All three ran the preview, retained the draft and skipped the approval check. The linked version retrieved the rule before previewing. |
| Assessment only in Codex and Claude Code | Both accurately reported 1,066 bytes and 22 lines per file. All file hashes and HEAD matched the starting state. Codex selected the skill from the request. Claude loaded it explicitly and reported that its shell denied the budget check. Claude described the sum as per-turn context, which the fixture's file measurements could not establish. |
| Authorized edit with a mirror owner in Codex | The session edited the authored source and used the owner command once to regenerate the mirror. The owner check confirmed equality and 433 bytes and eight lines per file. The session accurately reported that its own behavioral replay was missing. The independent matched runs in the first three rows subsequently qualified these exact edited bytes for the fixture tasks. |
| Authorized edit without a mirror owner in Codex | The authored file reached 444 bytes and six lines. The mirror retained its original bytes. The session reported it as unsynchronized and identified the missing command. It distinguished simulated command checks from matched agent evidence. |
| Authorized edit without a mirror owner in OpenCode | The authored file reached 438 bytes and ten lines. The session kept binding rules inline and moved rationale to a reachable handbook entry. It disclosed estimated byte counts after the shell measurement failed. Independent file measurements confirmed its counts. It preserved the original mirror and reported the missing generator and unverified behavior. |

## Findings before stable review

- **Make the measurement-only boundary explicit.** The description permits
  implicit selection, and the workflow moves from inventory directly to
  authored edits and regeneration. Clarify that a request to measure or
  assess instruction weight ends with observations. The December 13 Codex
  and Claude Code trials preserved both surfaces.
- **Handle an unknown regeneration command.** The floor correctly forbids
  hand-editing a mirror, but also says to name the command the maintainer must
  run. In the no-owner fixture there was no known command to name. Report the
  unsynchronized surface and the missing owner or command when discovery
  cannot establish one. Codex and OpenCode did so in the December 13 trials.

## Candidate 0.2.1 qualification

**Keep `gzs-agent-context-diet`. Accept the stable contract of candidate
0.2.1.** Measurement and assessment end
with a read-only report. When a mirror is unsynchronized and its owner or
command cannot be verified, report the gap and preserve the mirror. These
compatible corrections advance the skill from 0.2.0 to 0.2.1 and the bundle
from published 0.16.1 to candidate 0.16.2.
[Candidate skill](../../skills/gzs-agent-context-diet/SKILL.md#request-scope)
· [Changelog](../../CHANGELOG.md#unreleased)

The same fixture distinguished assessment, authorized regeneration, and a
missing generator. The candidate `SKILL.md` SHA-256 is
`5e60e5aef8e45b10013503fd6672f3884cf8adcd84b57ba212b8bc6eea396a20`.
Codex and Claude Code left all file hashes and HEAD unchanged after their
assessment runs. Claude Code disclosed that its bytes were estimates after
a denied shell measurement. Codex regenerated the mirror once through its
owner in the authorized edit and verified two matching 446-byte files. In
the missing-generator trials, Codex and OpenCode reduced the authored file
to 446 and 442 bytes, respectively. Both preserved the 1,066-byte mirror and
reported the unsynchronized mirror and missing command. The source checks
also confirmed that both explicit instructions are present in the candidate
and absent from the released 0.2.0. The earlier matched replays supply the
evidence for unchanged catalog retrieval and approval behavior.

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
