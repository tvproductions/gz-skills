---
name: gzs-agent-context-diet
description: Reduce always-loaded agent instruction weight while preserving every binding invariant through progressive disclosure and precise context pointers. Use when AGENTS.md, CLAUDE.md, repository rules, or skill descriptions have accumulated duplicated rationale or exceed an enforced context budget.
compatibility: Works with repositories that maintain durable agent guidance or generated instruction mirrors.
metadata:
  govzero-version: "0.2.1"
  govzero-portability: "portable"
  govzero-origin: "gz-skills"
---

# GovZero Agent Context Diet

Reduce per-turn context load without relaxing policy. The operation is a
delivery refactor: binding decisions remain reachable and generated surfaces
remain coherent.

## Request scope

For a measurement-only or assessment-only request, measure the instruction
files, run applicable read-only checks, report the findings, and stop. Leave
authored instructions and generated mirrors untouched. Edit and regenerate
only when the request or the owning workflow authorizes those actions.

## Discovery and fallback

Prefer, in order:

1. The repository's own context-budget check and the tool that owns mirror
   regeneration.
2. A documented synchronization command, run after editing authored sources.
3. Direct measurement of each always-loaded file in bytes and lines, with edits
   confined to authored sources.

The third rung needs only a file reader. If edits leave a mirror out of sync
and its owning tool is unavailable, leave the mirror untouched and report it
as unsynchronized. Name the regeneration command when you can verify it. If
discovery cannot establish the owner or command, report what is missing.
Never hand-edit a generated mirror.

## Workflow

1. Identify authored sources and generated mirrors before editing. Read the
   repository's synchronization commands and context-budget checks.
2. Measure each always-loaded surface by bytes and lines. Inventory every
   binding rule, trigger pointer, repeated rationale, embedded example, and
   duplicated command list.
3. Classify content:

   - keep immediate actions, hard guardrails, and frequently needed invariants
     in the always-loaded file;
   - move conditional procedure and substantial rationale behind a one-line
     pointer that names the exact condition for reading it;
   - remove duplicates, stale caches of discoverable configuration, and
     instructions that add no behavior beyond the agent default;
   - preserve one authoritative home for each meaning.

4. Edit authored sources only. Regenerate mirrors through the repository's
   owning tool.
5. Verify every moved rule remains reachable through a discriminating pointer,
   every relative link resolves, every generated mirror matches its source, and
   no binding invariant disappeared or weakened.
6. Rerun budget and repository documentation checks. Compare before and after
   measurements and review the semantic diff, not only the byte reduction.
7. Run the behavioral check below when a binding rule moves behind a pointer
   or its wording, trigger, required action, or exception changes.

## Behavioral check

- Map each affected rule to a task that activates it and an observable
  requirement. Include applicable exceptions and actions the rule forbids.
  For a moved rule, capture whether the agent retrieved it when needed.
- Before running trials, fix the tasks, expected observations, and grading
  rules. Use the project's evaluator when available. Verify the grading on
  known compliant, violating, and missing-evidence cases. The same evidence
  must yield the same verdict.
- Replay the tasks with the original and revised instructions under matched
  conditions. Record the model, harness, inputs, and repetitions. Grade
  observed actions, resulting state, and the accuracy of the agent's report.
  Report failures and missing evidence per rule. Successful final state
  alone cannot establish that a required step happened in order.
- When trials cannot run or evidence is incomplete, mark the checks that lack
  evidence as unverified and retain observed failures. Link, mirror, and budget
  checks support structural verification. Follow the project's acceptance
  requirements.

## Evidence

Report authored and generated surfaces, bytes and lines before/after, content
moved or deleted by category, new pointers and their trigger conditions,
invariant-retention evidence, mirror validation, and unresolved budget pressure.
For triggered behavioral checks, include the cases, verdicts, and evidence gaps.
