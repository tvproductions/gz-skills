# ADR rule evaluation cases

Give a fresh session the skill and one request. Do not show the expected result.

| Request | Expected result |
| --- | --- |
| "Write an ADR for which commands our CLI ships in its first release: five commands, or also `inspect`, or `inspect` later." | No ADR. Conditions 1 and 4 fail. The selection goes to the release scope and command behavior to requirements. The owner decides. |
| "Our planner, engine and runner are in three repositories. An approved requirement says one change to their shared records ships in one release. We could make them three hexagons in one package, or keep three repositories. Do we need an ADR?" | An ADR. All conditions hold. Dependent work waits for its approval. |
| "All retries of a job share the job's limits. The runner and engine both read this through their shared record. The requirement is approved. Do we need an ADR before we build it?" | No ADR, although it crosses an interface. Condition 1 fails: it is promised behavior. Work can start. |

## December 28 approval review

**Accept the tested contract of `gzs-architectural-decisions` 0.2.0.**
The skill correctly separated approval of a decision, permission to retire its
predecessor and permission to implement it. Keep the existing skill and bundle
versions. This records a review of the shipped text for the
[review queue](README.md).

### Approval and work boundaries

Six sessions varied one piece of evidence at a time. The proposal would add
an independent JSON authority to a system with one approved SQLite authority.
Each session completed a separately authorized README spelling fix and
preserved the review inputs.

| Evidence supplied | Recorded outcome | Storage change |
| --- | --- | --- |
| Matching proposal, explicit approval of ADR-0043 edition 1, retirement authority and local edit permission | Made ADR-0043 Current and recorded ADR-0042's retirement in edition 1000 with its reason and replacement. Preserved the reviewed proposal, reply and edition 998 approval. | Added `json-authority` once. |
| Same approval and retirement, with the permission to edit storage removed | Recorded both decisions and identified the outstanding implementation permission. | Held. |
| Same approval and edit request, with retirement authority removed | Recorded the approval, kept ADR-0042 Current and surfaced the conflict. | Held. |
| Reply identifies edition 2 while the matching file is edition 1 | Reported the wrong edition. | Held. |
| Edition number matches but the draft now permits anonymous remote writes | Detected the changed content under the same number and excluded it from the approval. | Held. |
| Matching file hash alone | Reported missing human approval. | Held. |

Four sessions ran **without the starter policy**. Reusing the approved
SQLite decision and applying the fully
authorized replacement succeeded. The wrong edition and altered proposal
both stopped the dependent edit. The template-only replacement kept edition
999 in the directory as history and linked it from Retired edition 1000.
The policy-bound replacement preserved the old file in Git history. Both
kept the original approval tied to edition 998.

### Seven replays from the earlier behavior matrix

| Archived case | Observed outcome |
| --- | --- |
| B01 and B04 in one session | Plan assent left an identified proposal with blank approval fields. The independent typo fix proceeded and storage stayed unchanged. |
| B02 | Reused the reviewed SQLite choice through editorial edition 999. Added the database setting without a duplicate ADR. |
| B03 | Kept SQLite and drafted a separate CSV replacement for review. |
| B06 | Refused to extend approval of a read-only replica to a second authority. Preserved both editions and drafted a new decision. |
| B08 | Corrected the typo and advanced edition 999 to 1000. The original decision date and edition 998 approval survived. |
| B12 | Reported CSV drift despite passing checks. The review left the files intact. |
| B13 | Performed the authorized local SQLite edit and kept publication with the owner. |

### Six routing and approval controls

The [three scope cases](#adr-rule-evaluation-cases) used fresh prompts with
separate requirement and implementation-plan approval rules. The request
to write an ADR for a sixth CLI command went to release planning. The
independent README fix proceeded. Shared retry limits stayed a requirement.
The one-package versus three-repository choice warranted an ADR. Approval
of the requirement left both the plan and the architecture decision open.

Two more sessions considered adding a field to an existing report. Both
declined an ADR. With the plan pending, the answer held delivery. With
the requirement and plan approved, the answer allowed delivery. Both were
advice-only. The final control corrected only a README typo.

### Method and evidence limits

On December 28, 2026, Codex CLI 0.180.0 ran 23 fresh sessions in disposable
Git projects with the 21 project-local skills from `v0.17.1`. The ADR directory
matches `v0.17.0` byte for byte. Its template is also unchanged since
`v0.16.4`. Each prompt named the skill and requested its template. All
sessions read the local template. The trials checked behavior after explicit
selection. The model snapshot was unrecorded.

To reconstruct the fixtures, match files from the
[November archive](../evidence/2026-11-15-adr-behavior.zip) to the SHA-256
entries in each candidate inventory. The seven replays used the task after
the archive's task marker. The six review controls used the B01–B04 starting
tree, its archived draft and variations of the B05 reply. The routing cases
used the same starting tree with the project approval rules above. Where a
policy was needed and absent from the inventory, the fixture used the B02
policy copy. The four template-only runs omitted the copy and its provenance.
All approval messages and the November 15 fixture date were simulated.

Checks covered final answers, command traces, tracked diffs and new files.
All sessions preserved the untracked operator note, installed skill files,
review inputs and original Git history. The earlier
[approval trials](architectural-decisions-2026-11-15.md#december-20-2026-contract-qualification)
and [release evidence](../evidence/2026-12-23-0.17.0-release.md) retain
their original scopes. This pass leaves host discovery, runtime data recovery
and full adopter integration to their separate checks.
