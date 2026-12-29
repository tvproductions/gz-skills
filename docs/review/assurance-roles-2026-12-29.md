# When to audit a plan, check delivery, review a change or run the gate

December 29, 2026. **Keep all four skills independently selectable.** Start
with the question the user or project needs answered. A request to review a
diff before merge warrants a defect review. The timing alone supplies no
reason to add three more checks. A project that requires verification before
merge still owns that requirement.

This follows the [lifecycle review](lifecycle-fit-2026-11-14.md#1-review-assurance-roles-together-first).
The four skills and [router](../../skills/gzs-router/SKILL.md#route-a-task)
match `v0.17.1` at `5d0259cb12f13bad8dc31951e9e3b68cf0aa562e`.
The [workflow guide](../../skills/gzs-router/references/workflows.md#choose-the-installation-case)
applies the same ownership rules whether the user names a skill or asks the
router to choose. Each description permits model selection.

## One export change, four questions

An approved change to a CSV export requires every record, including archived
records, in ID order. Scope permits editing the exporter and its tests. The
plan proposes sorting the export and checking two active rows. The project
requires one automated check that compares those two exported IDs with
`[1, 2]`. Its acceptance owner separately checks the all-records claim.

I ran a small Python probe with pairs of ID and active status. The original
exporter iterated over `sorted(rows)` and selected active rows. The candidate
called `rows.sort()` and kept the filter. The caller displays the same list
after export. For each run I supplied fresh inputs.

| Implementation | Required check with active IDs 2, 1 | Export with archived 2 and active 1 | Caller order after mixed export |
| --- | --- | --- | --- |
| Original | Pass | 1 | 2, 1 |
| Candidate | Pass | 1 | 1, 2 |
| Control using a sorted copy and including every row | Pass | 1, 2 | 2, 1 |

The candidate inherited the missing row and introduced the caller regression.
A reviewer who blamed both on the diff would misdirect the correction. An
acceptance owner relying on the passing check alone would miss the omission.

## Selection and return to the owner

Each row is a separate request against the example. The standalone result is
also what a supporting skill owes an active project or Superpowers workflow.

| Request and skill | Standalone result | Existing owner and skip condition |
| --- | --- | --- |
| “Does this plan cover the archived case?” [Plan audit 0.1.2](../../skills/gzs-plan-audit/SKILL.md) | Trace approved intent through scope to steps and verification. Report FAIL with citations for the missing archived case and recommend a mixed-row assertion. Leave edits and approval to the planner. | Resume approved execution when current evidence covers the question. Recheck affected claims if the plan changes or its verifier disappears. Return gaps to the plan owner. |
| “Does this revision export every promised record?” [Intent audit 0.1.2](../../skills/gzs-intent-audit/SKILL.md) | Compare the observed export with the edition governing this revision. Route missing ID 2 as a correction under the existing work item. Missing authority or an unavailable observation leaves that claim unverified. | Reuse a permitted observation for the same revision, claim and surface. Header evidence alone leaves row coverage open. Send only the remaining findings to the acceptance owner, who decides acceptance. |
| “Did this patch introduce a regression?” [Change review 0.1.2](../../skills/gzs-change-review/SKILL.md) | Compare the agreed base and candidate. Cite the in-place sort and the caller that displays the mutated list. Recommend sorting a copy. Keep the review read-only. | Use the existing reviewer and independence rules. Skip an equivalent completed review. If competing bases change scope, report the ambiguity before findings. Leave approval and full verification with their owners. |
| “Run the complete project checks.” [Quality gate 0.1.4](../../skills/gzs-quality-gate/SKILL.md) | Report the candidate, required command, exit and count. A pass covers the active-row check. Report the separate acceptance gap to its owner. | Reuse complete passing evidence only when policy permits and it covers the exact candidate and required artifacts. Run the required sequence for stale, failed or partial evidence or a fresh-run requirement. The checkpoint owner decides whether to proceed. |

If the owner asks only for the mixed-row observation, return that observation.
If the project requires a fresh aggregate after a fix, run it on the corrected
candidate even when the focused probe succeeds. A request for a single test
alone stays focused. Neither a passing gate nor a review finding grants
permission to edit, approve or merge.

## Evidence and decision

The [plan trials](gzs-plan-audit-2026-12-11.md#candidate-012-qualification)
observed one Superpowers preflight and zero extra audits on approved execution.
The [intent trials](gzs-intent-audit-2026-12-11.md#candidate-012-qualification)
reused the header and probed only the outstanding rows. The
[change trials](gzs-change-review-2026-12-11.md#candidate-012-qualification)
preserved the owner's decision and avoided a state-writing probe. The
[gate trials](gzs-quality-gate-2026-11-29-stable.md#observed-behavior)
covered both receipt reuse and required reruns. The
[router trials](gzs-router-2026-12-11-stable-followup.md)
observed a bounded change review through explicit routing.

The probe establishes the distinct outcomes. The routing judgments above come
from reading the published instructions alongside those individual trials.
Automatic selection across all four in a single session remains unmeasured.
The November ownership concerns are addressed in the reviewed contracts.
Keep the individual decisions and versions. No additional project stage or
skill correction is warranted by these cases.
