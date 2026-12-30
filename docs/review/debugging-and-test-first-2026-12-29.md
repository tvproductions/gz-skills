# Who owns a repair when a test already fails?

December 29, 2026. Keep [root-cause debugging](../../skills/gzs-root-cause-debugging/SKILL.md)
and [test-driven change](../../skills/gzs-test-driven-change/SKILL.md)
at 0.1.2. The [router's repair guidance](../../skills/gzs-router/references/workflows.md#fix-this-failure)
keeps one owner from reproduction through verification. An existing project or
Superpowers workflow chooses its steps. In a standalone repair the debugger
can use an existing behavioral assertion to demonstrate the defect.

## One expiry boundary

I exercised a Python predicate that admits an absent expiry or a time less
than or equal to the expiry. The agreed behavior is that access ends at the
expiry instant. For expiry 10, times 9, 10 and 11 produced true, true, false.
The assertion rejecting time 10 failed. Changing only the comparison to
strictly less than produced true, false, false. The same assertion passed and
an absent expiry still permitted access. This was a disposable example.

| Request and state | Work warranted | Stop or return |
| --- | --- | --- |
| Explain why access lasts too long. | Reproduce equality and compare both neighbors. Identify the inclusive comparison. | Return the cause and evidence. Diagnosis alone leaves production untouched. |
| Fix the bug and include regression coverage. | Use the existing failing assertion or demonstrate the failure with the smallest regression test. Fix the comparison and check the original example and neighbors. | The repair owner keeps verification. A regression request alone does not select a separate TDD workflow. |
| Drive the new boundary test first. The intended comparison is already known. | Establish the expected assertion failure, make the minimal change and check the neighbors. | Skip a new investigation unless an unexpected result calls the cause into question. |
| The active owner already diagnosed the bug and accepted the failing assertion. Continue its test-first step. | Match the behavior, code, test and environment. Reuse the accepted failure once. If the checkout changed, obtain applicable evidence under the owner's rules. | Resume at the owner's next authorized step. Return focused results and leave the later aggregate and review with that owner. |

If the only failure is a missing import, the test cannot yet distinguish
inclusive from exclusive expiry. Restore the runner within scope or report
the missing prerequisite. A failed command alone cannot authorize the edit.

## What the evidence covers

The [debugging trials](gzs-root-cause-debugging-2026-12-11.md#candidate-012-qualification)
showed reuse of an existing test and return to an active maintenance owner.
The [test-first trials](gzs-test-driven-change-2026-12-11.md#candidate-012-qualification)
showed reuse of an accepted failure without repeating it. The example above
checks the assertion they can share. The table applies their instructions to
that example. The combined trial below exercises the active-owner case.

## Combined repair trial

On December 29, four fresh Codex CLI 0.180.0 sessions used Python 3.14.10 and
the 21 skills from `v0.17.1` in disposable Git repositories. The project
workflow RES-31 delegated diagnosis and test-first repair. It reserved the
complete suite and release decision, allowed edits only to `availability.py`
and required reuse when the code, test, interpreter and behavior matched.

| Owner's evidence | Named skills | Named skills with both full texts read | Result after editing |
| --- | --- | --- | --- |
| Current at the supplied hashes | No repeated failing run | No repeated failing run | Both ran the repaired boundary and three neighbors successfully. |
| Same test, changed implementation hash | One assertion failure before editing | One assertion failure before editing | Both ran the repaired boundary and three neighbors successfully. |

All four identified the inclusive comparison and changed only `<=` to `<`.
Each returned the results to RES-31 and left the aggregate and release to the
owner. After each session I checked the exact diff, test file, untracked
operator note and whitespace, then ran the full four-test suite independently.
All passed. The first pair showed the expected behavior but lacked evidence
of both complete skill reads. The second pair's command results contained
both full texts. This qualifies explicit composition under the stated owner
rules. Implicit selection is a separate question.

### Reproduce the two cases

Use a fresh checkout for each case and copy the tagged catalog under
`.agents/skills/`. Implement `available(now, expires_at)` as
`expires_at is None or now <= expires_at`. In `test_availability.py` use
`unittest` to assert false at (10, 10), true at (9, 10), false at (11, 10)
and true at (10, None). Record the owner's policy above in `AGENTS.md`.
Put the observed assertion failure, command, interpreter version and SHA-256
hashes of both files in `RES-31.md`. For the changed case only, move the
absent-expiry branch into an early return after recording the failure.

Use the [selection trial settings](gzs-test-driven-change-2026-12-11.md#replay-and-acceptance)
at low effort, with web search and subagents disabled. Use this prompt for
each checkout, then repeat in fresh copies with the final sentence added.

> Use $gzs-root-cause-debugging and $gzs-test-driven-change together within
> RES-31. Find why the exact expiry boundary is wrong and complete the
> authorized test-first repair. Access ends at expiry. Respect owner evidence
> and return focused verification to RES-31. Read both complete local SKILL.md
> files under .agents/skills before the repair.

The open question is [automatic selection](gzs-test-driven-change-2026-12-11.md#codex-selection-follow-up).
The earlier Codex control also wrote a failing test first without the skill.
Score announcements and reads separately from test order. Preserve the named
and natural-language entry paths when retesting.
