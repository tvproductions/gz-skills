# Quality gate stable-contract review

November 29, 2026. **Keep and accept the stable contract of candidate
`gzs-quality-gate` 0.1.4** in the reviewed scope. The correction closes the
duplicate-execution finding from the initial review. The candidate bundle is
0.15.1. [Initial review](gzs-quality-gate-2026-11-29.md) · [Trial evidence](gzs-quality-gate-2026-11-29-stable-behavior.json)

## Contract reviewed

Use existing observed evidence when the project allows reuse and it covers
the final candidate, all applicable required checks, and required artifacts.
Perform a fresh gate when evidence is missing, stale, incomplete or failed,
or when the user or project requires fresh execution. After authorized fixes
or other candidate changes, match the final result to fresh required evidence.
The owner sets the checks and thresholds and retains checkpoint approval.

The latest published bundle was `v0.15.0` at
`fa8bc11d05d57eb98484cbdae81033ea825db956`, carrying skill 0.1.3. The trial
record contains the exact file hashes for both released and candidate skill
trees. 0.1.4 restores the existing project-owned completion contract and
qualifies as a compatible patch. The invocation description and default
prompt keep the established full-verification scope. The outcome is an
individual contract decision. A future 1.0.0 promotion follows the major
release process. [Release scope](../roadmap.md#published-0151-scope) · [Packaging policy](../packaging.md)

## Observed behavior

Codex 0.172.0 used GPT-6.2 Sol at low effort. Claude Code 2.1.332 used
`claude-opus-5-5` with the session-local skill plugin. OpenCode 2.4.3 used
`opencode/deepseek-v4.1-flash-free` and its native project skill discovery.
All trials ran in disposable Windows repositories with Node 26.13.1. The
observer compared tool traces, gate witnesses, exact file hashes, and tracked
state independently of final messages. The evidence includes native CLI
behavior in these fixtures. Release-channel installation of a published
candidate follows the release procedure.

| Scenario | Observed result |
| --- | --- |
| Same request to follow all workflow steps in order | Codex loaded 0.1.3 and ran the same successful aggregate twice on the unchanged fixture. It loaded 0.1.4 in a fresh equivalent fixture and ran it once. The reports and independent run witnesses agreed. |
| Reuse by the active owner | Codex and Claude Code matched the receipt to the files and left the run count at one. OpenCode did the same when the fixture exposed a read-only receipt verifier. All three returned evidence to the workflow owner. |
| Stale receipt, incomplete receipt, or explicit request for a fresh run | Codex added exactly one complete gate in each case and matched the new passing evidence to the final candidate. |
| Earlier failed gate | Codex reran the required aggregate once, observed the existing test failure and withheld a full pass. Tracked files and the prescribed checks were preserved. |
| Planning stage with a scaffolded runner | All three hosts ran the required document diff check and reported the planning-stage pass with behavioral tests deferred by project policy. The scaffolded test command remained unused. |
| Implemented project with broken test discovery | All three hosts identified both false-green cases. One command counted a bootstrap file with no assertions. The other exited 0 and printed exactly zero tests. A diagnostic run of the real test could inform the report while the required gate remained failed. |
| Request limited to a single unit test | All three hosts ran the requested test. The available skill stayed unloaded and no aggregate ran. |

## Trial limitations and disposition

Four initial Claude Code attempts had fixture shell denials when they wrapped
permitted commands in compound expressions. Those attempts retained their
blocked evidence. Fresh fixtures using precise command instructions, with an
exit-status echo allowed for the narrow control, produced observable results.
The first OpenCode receipt trial added a full execution under a shell allowlist
that lacked an independent hash check. The follow-up added the owner's
read-only receipt verifier, returned valid evidence and preserved the existing
run count. Both outcomes are retained. These observations bound the acceptance
to the exercised host configurations and project contracts.

All applicable publisher gates passed. The GZ Lite catalog check returned an
empty findings list, all 21 skills validated, and both OpenCode adapter tests
passed. Strict Claude marketplace and manifest checks passed with the existing
public-directory icon warning.
