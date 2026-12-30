# Design interview handoff

## Resume with the two closing cases

Start at [backlog item 1](../roadmap.md#current-backlog). The owner
[confirmed the coverage rule](../interviews/design-interview.md#decision-on-the-coverage-summary).
Use the [work package trial](../review/design-interview-2026-12-29.md#work-package-with-no-new-design-choices)
to compare the published catalog with the [draft at `ab360c8`](https://github.com/tvproductions/gz-skills/tree/ab360c8c00d159c3f497922acc054f25c0a18698/skills/gzs-design-interview)
in fresh disposable checkouts. Read the current [issue 4](https://github.com/tvproductions/gz-skills/issues/4),
draft, template and adopter rules first. Check for changes to the draft before
using the pinned comparison. The earlier paired sessions stopped after asking
the opening question.

1. Give both versions the same approved PRD and an unchanged package that
   covers it. Check that the interviewer shows which requirements the package
   covers and closes when the owner confirms that summary once.
2. Repeat with an owner correction. Pause before confirming the readback.
   Resume from the written record, recheck the sources and verify the gap stays
   open until the owner confirms the corrected account. Preserve the project's
   approval authority throughout.
3. Record the questions, turns, corrections and record state at the pause and
   after resumption. Label scripted controls separately from owner responses.
   Report any premature close or repeated settled question with its trace.
   Return the comparison and [six recommendations](../review/design-interview-2026-12-29.md#recommendation-on-the-six-differences-in-issue-4)
   to the maintainer for a ruling on the draft and proposed replacement.

The maintainer challenged an earlier question about when to confirm. Apply
the documented readback rule and check project decisions and primary sources
before asking for a choice. The [interview record](../interviews/design-interview.md)
preserves that correction. Stop for the maintainer's decision before adopting
the draft. The ruling on coverage settles this case only.

## Other results and limits

The [combined debugging and test-first trial](../review/debugging-and-test-first-2026-12-29.md#combined-repair-trial)
passed four repairs. Both current cases reused the owner's accepted failure.
Both changed cases obtained one fresh assertion failure. All four left the
final gate with the owner. Temporary checkouts and traces are local only.
The reviews contain the replay instructions.

[Automatic test-first selection](../review/gzs-test-driven-change-2026-12-11.md#codex-selection-follow-up)
remains open on Codex CLI 0.180.0. Recheck after a build or routing change
using the published inputs. The combined trial explicitly named both skills.

## Save point

Observed 2026-12-30 at 03:11:23 UTC.
After fetching, `main` and `origin/main` matched at `0ef84e1df7450a6dd02b7872664d8df1186806b9`
with an empty index. The two reviews above and `docs/roadmap.md` had local
edits. The new interview record and this handoff join them in one documentation
commit. On resume, fetch and check the containing commit against the remote.

Issue 4 was open. The draft branch `feat/design-interview` was at
`ab360c8c00d159c3f497922acc054f25c0a18698` with no open pull request.
Keep the separate local `handoff-board-and-addendum` branch intact.

GitHub reported [v0.17.1](https://github.com/tvproductions/gz-skills/releases/tag/v0.17.1)
as the latest publication. The shipped catalog and bundle versions match it.
The requested handoff and Git sync cover this documentation save point.
The [packaging rules](../packaging.md) call for a version change when shipped
content changes. Draft adoption, integration and publication remain separate.

Before writing this file the catalog check returned `[]`, both adapter tests
passed, and all 21 published skill directories passed reference validation and
name, prompt and link checks. Recheck the full save point under
[repository validation](../../AGENTS.md#validation) before pushing and verify
the fetched remote contains this file.
