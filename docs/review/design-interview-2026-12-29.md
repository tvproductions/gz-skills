# Design interview draft review

December 29, 2026. **Keep the draft on its branch for a live comparison.**
The most useful test is how the interviewer handles a related question after
the owner has already settled part of it.

I compared the [draft at ab360c8](https://github.com/tvproductions/gz-skills/tree/ab360c8c00d159c3f497922acc054f25c0a18698/skills/gzs-design-interview)
with a [recorded interview about check results](https://github.com/tvproductions/gzkit/blob/2a36eedb4df9d8589faf9a1ed362430601cb01c9/docs/rnd/check-outcome-reporting.md).
The original interviewer worked under the project's own process without
`gzs-design-interview`. I replayed the same decisions by hand using the draft
and its template. Only the original exchange contains actual owner responses.
The replay tests the instructions and leaves missing responses open.

## Where the next question changes

| Point in the November 22 interview | Recorded behavior without the draft | Applying the draft to the same evidence |
| --- | --- | --- |
| The owner chose all three recommended answers (lines 178–273). | The interviewer checked for a missing question. The owner agreed to continue. | Keep the check. The instruction to repeat each answer for confirmation adds a pause before advancing. The record lacks three separate confirmations, so a replay cannot infer them from agreement to continue. |
| The owner deferred rule text until the repair and its demonstration could land together (lines 293–305). | The next research question offered starting early or dropping the research (lines 326–346). The owner corrected the timing and expressed interest in standards. | The existing decision settles when to write the rule. Its wording leaves research timing open. A question about **what to investigate** can preserve the owner's schedule while exposing the missing option of waiting. |
| The owner separately authorized filing specific issues (lines 348–359 and 373–397). | The project recorded the authorization and filed the issues. | In that project the existing workflow would keep the record and act on its own authority. A standalone interview would return the confirmed account and leave filing to a separately authorized action. |

### Replay at the point of correction

For a retrospective example, take the record through line 325. The owner
has tied the rule to its demonstration. Research scope and timing are still
open. The following alternative uses hindsight from the correction.

> What, if anything, should the repair team learn from existing reporting
> formats when it designs the check result?
>
> The team could compare how each format represents an unrun check, or design
> from local cases alone. I recommend a small comparison during repair planning
> because a downstream report could otherwise turn an unrun check into a pass.

In the recorded correction, the owner wanted to wait and wanted to
know which formats follow a standard. The draft calls for reading that back
before proceeding. A suitable readback is “You want the comparison during
repair planning, including which formats follow a standard. Have I got that
right?” Stop there. The original sign-off authorized the project to proceed and file specific
issues. It cannot answer this new question.

The draft gives the interviewer a place to track dependencies, but its
instructions still allow the original two options. I recommend checking each
proposed option against earlier answers and including deferral when it is
viable. Test that change before editing the skill. The extra confirmation
turns are the main cost to measure.

## What would settle issue 4

Use a real, undecided subject outside a workflow that already owns the
interview. Give two fresh sessions the same opening request and readable
sources. Use the published catalog for one and the draft for the other.
Save each next question before the owner sees either recommendation. Use
the owner's actual response for both only where it answers both questions.
Keep separate records and stop either path when an answer is missing.

Compare repeated questions, corrections, extra confirmation turns, unchecked
facts at close and whether each final account matches the owner's intent.
Check that resuming preserves corrections and that neither path takes
implementation or approval authority. Record the owner's judgment on the
[six proposed changes](https://github.com/tvproductions/gz-skills/issues/4)
and whether the skill should replace the proposed interview adaptation.
The live comparison and that decision remain open.
