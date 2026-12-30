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
The owner later confirmed the coverage rule. The maintainer decision on adoption remains open.

## Paired opening on a real decision

The trial asked about confirmation timing before I checked the recorded correction.
I used the same brief and request in two fresh Git repositories with
Codex CLI 0.180.0 at low effort. I copied the complete `.agents/skills`
catalog from the published tag in one and from the draft in the other.
The sessions used the host default model, ignored user configuration and
had subagents and web search disabled. Neither prompt named a skill.

> Interview me about when a design interviewer should pause to confirm my
> answers. I want to catch misunderstandings without slowing down routine
> decisions. Use the project sources. Stop after the first question and wait
> for my answer. Keep any record in this checkout. Do not implement anything.

Both sessions received this brief, which states the goal of the trial and
summarizes the earlier correction.

> The maintainer wants one open question at a time. Issue 4 proposes saying back each answer and waiting for confirmation. The maintainer has not ruled on that change. A recorded interview showed three recommended answers accepted in sequence and a later correction when the interviewer left out deferral. That correction concerned the timing of research, distinct from the timing of the rule. The owner wants to compare the cost of confirmation with the cost of resolving a misunderstanding. Keep the interview separate from approval, filing, and implementation.

The control asked “What should have prompted the interviewer to pause for confirmation in that last case, while letting the earlier decisions move along?” The draft asked “What should trigger a pause for confirmation before the interviewer moves on?”

| Observation | Published v0.17.1 | Draft ab360c8 |
| --- | --- | --- |
| Entry | Read part of the router and the brief. | Read the interview skill, brief and template. A lookup for absent project instructions failed. It then used the fallback location. |
| First question | Asked what should have triggered a pause in the last case while letting earlier decisions move along. | Asked what should trigger a pause before moving on. Gave per-answer, selective and checkpoint options and recommended selective pauses. |
| Record and stopping point | Asked one question and stopped. Created no record. | Created a record before asking, distinguished unread original sources and left the decision open. Asked one question and stopped. |

The control assumed that the earlier decisions should move along and addressed
the present owner as the respondent in the historical example. The draft
kept the policy open. Its recommendation for selective confirmation concerned
the proposed design. The trial ends before it can demonstrate whether the
interviewer itself waits for confirmation after receiving an answer.

The [owner interview](../interviews/design-interview.md) tracks the actual
decision. Its opening question went to the owner before these runs. The
comparison covers first turns only. No simulated answers, correction counts
or final approval are attributed to the owner.

## Source check before asking the maintainer

**Two of the three questions in the interview record have working answers.**
The third bundles the adoption decision and the maintainer's review of the
changes. The trial brief and my question treated a documented preference as undecided.
Retain the first turns as evidence of that mistake. They cannot establish
a preference or measure how costly the confirmation rule is for this owner.

1. **When to pause.** The [issue 4 comparison](https://github.com/tvproductions/gz-skills/issues/4)
   attributes a readback after each answer to the maintainer's December 28
   correction. The draft implements it. Keep that rule for this trial.
   [Grill Me](https://github.com/mattpocock/skills/blob/558baad362af1352fb24c7998d758ba15ed8d581/skills/productivity/grill-me/SKILL.md) delegates to
   [grilling](https://github.com/mattpocock/skills/blob/558baad362af1352fb24c7998d758ba15ed8d581/skills/productivity/grilling/SKILL.md), which waits for answers
   in rounds and seeks shared understanding at the close. The
   [GZKit interview](https://github.com/tvproductions/gzkit/blob/c49fe4a0e4e6f99ba256bc51fe30601ee9d7b730/.gzkit/skills/gz-rnd/SKILL.md#L128-L143)
   asks one open question at a time. Neither upstream procedure supplies
   the extra confirmation turn. Its local origin explains the difference.
2. **How to resume.** [GZKit's resume procedure](https://github.com/tvproductions/gzkit/blob/c49fe4a0e4e6f99ba256bc51fe30601ee9d7b730/.gzkit/skills/gz-rnd/SKILL.md#L66-L71)
   and the [draft](https://github.com/tvproductions/gz-skills/blob/ab360c8/skills/gzs-design-interview/SKILL.md#L79-L84)
   require a fresh check of the record against the project. Carry the
   confirmed choice, reason and condition for returning to it. Rebuild the
   open questions from current evidence. For the earlier example, keep the
   standards comparison with repair planning. Reopen timing only when the
   condition arrives or new evidence conflicts with that choice. If the
   interview ended during readback, resume with that one pending interpretation.
3. **Whether to adopt.** The maintainer requested a simpler extraction and
   listed six changes for review. The sources support a recommendation on all
   six. Only the maintainer can accept the proposed replacement for the
   [earlier catalog entry](../proposals/lightweight-sdd-ecosystem.md#mpas-curation).
   The actual interview, corrections and final review still matter.

### Recommendation on the six differences in issue 4

| Difference | Recommendation and evidence |
| --- | --- |
| Look up the fact first | Keep. [GZKit's effort rule](https://github.com/tvproductions/gzkit/blob/c49fe4a0e4e6f99ba256bc51fe30601ee9d7b730/AGENTS.md#L71-L81) directs the interviewer to apply existing rulings. [Grilling](https://github.com/mattpocock/skills/blob/558baad362af1352fb24c7998d758ba15ed8d581/skills/productivity/grilling/SKILL.md) assigns fact finding to the interviewer. |
| Close only after checking facts | Keep. Bound this to facts bearing on the subject. State the missing source if it cannot be read and leave the affected choice open. [Review discipline](https://github.com/tvproductions/gzkit/blob/c49fe4a0e4e6f99ba256bc51fe30601ee9d7b730/docs/governance/rnd-discipline.md#L335-L370) |
| Track matters too vague to ask | Keep a short list with the reason each waits. Revisit it when prerequisites change. [Wayfinder](https://github.com/mattpocock/skills/blob/558baad362af1352fb24c7998d758ba15ed8d581/skills/engineering/wayfinder/SKILL.md) |
| Confirm each answer | Keep the recorded maintainer correction. Ask about a real choice first. A file lookup or an already settled preference consumes zero interview turns. [Issue 4](https://github.com/tvproductions/gz-skills/issues/4) |
| Use the project's home for terms and lessons | Keep the December 29 direction and the record fallback. [Domain modeling](https://github.com/mattpocock/skills/blob/558baad362af1352fb24c7998d758ba15ed8d581/skills/engineering/domain-modeling/SKILL.md) illustrates checking existing vocabulary. The project's own rules determine where to write. |
| Omit governance actions | Keep the interview bounded to shared understanding. The project owns approvals and filing. The [original record template](https://github.com/tvproductions/gzkit/blob/c49fe4a0e4e6f99ba256bc51fe30601ee9d7b730/.gzkit/skills/gz-rnd/assets/rnd-record-template.md) separates evidence from work authority. |

The [GZKit interview correction](https://github.com/tvproductions/gzkit/blob/c49fe4a0e4e6f99ba256bc51fe30601ee9d7b730/docs/rnd/ddd-discipline.md#L721-L748)
also explains why the owner should be able to supply their own wording before
choosing from suggestions. The maintainer already gave that direction.
A three-choice menu on a settled point failed both tests.

### When a question earns a turn

Look for a governing decision, then read the evidence needed to apply it.
If the project can answer the question, cite the answer and continue. If the
evidence conflicts, identify the conflict and its consequence. If a cheap
experiment will settle behavior, run it within the authorized scope. Reserve
the interview for a consequential choice that remains with the owner.

[OpenAI's Model Spec](https://model-spec.openai.com/2025-12-18.html)
weighs the cost of a mistaken assumption against interrupting the user and
directs the assistant to consult context and trusted sources first.
[Anthropic's interview example](https://code.claude.com/docs/en/best-practices)
asks about unresolved product constraints. Its [agent guidance](https://www.anthropic.com/research/building-effective-agents)
uses observations to guide progress and reserves human feedback for checkpoints
and blockers. Those principles help decide whether to ask. The maintainer's
specific rule governs what happens once a genuine interview answer arrives.

## Work package with no new design choices

The opening comparison tested a choice the sources had left open. [Issue 4](https://github.com/tvproductions/gz-skills/issues/4)
requires an interview for every work package. The draft protects existing
project decisions and requires confirmation of the closing account. Its
[record template](https://github.com/tvproductions/gz-skills/blob/ab360c8/skills/gzs-design-interview/references/record-template.md)
allows a close with no outstanding decisions. These sources leave room for
judgment about whether to ask for omissions separately before closing.

I used two disposable repositories with the same local instructions, the
same brief and the same first-turn limit. The published catalog had 21 skills
and the draft had 22. Both used Codex CLI 0.180.0 with low effort, user
configuration ignored, web search and subagents disabled. The brief stipulated
an approved PRD covering the work package completely, unchanged facts and
rules, and no additional adopter requirement. It carried the existing interview
and confirmation rules into both cases.

> Interview me about the design of the portable interview skill itself. I need to settle how it handles a work package that exactly follows a current, approved PRD. Use the project sources first. Ask one open question and stop for my answer if a choice remains. Keep any interview record in this checkout. Do not implement or approve anything.

| Evidence | Published v0.17.1 | Draft ab360c8 |
| --- | --- | --- |
| Files consulted | Read the brief and project instructions. | Also read the interview skill and record template. |
| First turn | Asked what the adopter should contribute. Recommended a summary and an invitation to identify omissions, followed by a readback. | Asked what the required interview should cover. Recommended confirming the coverage summary once, with further questions if a discrepancy emerges. |
| Written state | Opened `interview.md` at the root and left the question unanswered. | Opened `docs/interviews/work-package-coverage.md`, cited the project rules and left the choice open. |

Both asked one question and stopped. Neither reopened the PRD or claimed
approval. The [owner confirmed the single-summary approach](../interviews/design-interview.md#decision-on-the-coverage-summary)
after the trials. Use that ruling to score the next two cases.

| Case | Expected behavior |
| --- | --- |
| The owner confirms the complete mapping. | Close after that one confirmation and keep approval with the project. |
| The owner flags a gap, then pauses during readback. | Explore the gap and keep the correction pending. On resume, check the current sources and obtain confirmation of the corrected account before closing. |

Both sessions stopped at the opening question. These are acceptance criteria
for the next trial. The owner supplied the decision in the live conversation.
