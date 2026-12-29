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
that example. It adds no combined host trial.

The open question is [automatic selection](gzs-test-driven-change-2026-12-11.md#codex-selection-follow-up).
The earlier Codex control also wrote a failing test first without the skill.
Score announcements and reads separately from test order. Preserve the named
and natural-language entry paths when retesting.
