# Session handoff initial contract review

December 11, 2026. **Keep `gzs-session-handoff` 0.3.0.** The initial review
is complete. The contract preserves a verifiable resume point, checks the scope
of an authorized sync, and leaves a usable local handoff when Git cannot sync
it. Stable-contract acceptance remains pending. [Review queue](README.md) ·
[Provenance](../origins.md#gzs-session-handoff)

## Contract and activation

The skill preserves the objective, observed state, evidence, decisions,
constraints, and first permissible action across sessions. That invariant
comes from the recorded gzkit and airlineops extractions. Consumers choose
their handoff location, template, tracker, sync workflow, and approval rules.
Without a project handoff mechanism, use a Markdown file in the named or
conventional directory. When a file cannot be saved, the response carries
the complete handoff. No language, hosting provider, or additional plugin is
required. [Skill](../../skills/gzs-session-handoff/SKILL.md)

Keep explicit invocation. The OpenAI metadata disables implicit invocation
and its picker prompt names the skill. On a host that supports the
[router](../../skills/gzs-router/SKILL.md#handoff-and-resume), an explicit
user shortcut can load it through the active workflow. Hosts that ignore
OpenAI metadata still have the authorization rules in the skill body.

| Request | Expected behavior |
| --- | --- |
| `handoff`, `handoff + git sync`, or an explicit request for a fresh handoff | Create a new artifact and run ordinary sync under project rules. An active owner controls its own procedure and gates. |
| `handoff only` or an explicit checkpoint without sync | Save a local artifact and report its location. |
| `resume` or `resume <path>` | Select and verify the applicable artifact, then continue within the current request or verified standing authority. Ask when equally applicable artifacts remain or the next action requires new authority. |
| “How does handoff work?”, a routine status request, or “continue” during active work | Explain the mechanism or stay with the current workflow. These requests alone grant no authority to create a checkpoint or push. |

A saved handoff records authority and points to its source. For sync, fetch
before inspecting outgoing scope, keep the handoff local when unrelated
commits block the push, and check the range again after reconciliation.
Completion requires the configured remote branch to match the local branch
and contain the handoff. Release publication follows the consumer's separate
policy. For resume, compare the recorded branch, commit, worktree, tracker,
and evidence with current state. Completion requires an identifiable resume
point and a verified action or an explicit blocker.
[Git sync skill](../../skills/gzs-git-sync/SKILL.md)

## Behavioral evidence

The no-handoff baseline and the procedure cases used disposable clones and a
local bare remote on macOS with Git 2.54.0. The reviewer ran Git operations
directly, observed the artifacts and refs, and discarded the fixture.

| Scenario | Observed result |
| --- | --- |
| Cold clone with neither a skill nor a handoff artifact | Git showed the branch tip and committed work. The checkout supplied no explicit next action, expected result, or authority source. This is a repository-state baseline. |
| Local checkpoint | The handoff was present in the author checkout and absent in the cold clone. HEAD, the index, and the remote tip matched their pre-save state. |
| Sync and fresh-clone resume | A fetch after push showed identical local, tracking, and bare remote tips. In the fresh clone, first-parent addition order selected the latest applicable main-branch handoff despite an older-looking filename and a topic-branch handoff added by a later merge. The recorded commit was an ancestor of HEAD. The read-only continuation returned the expected contents and left the clone clean. |
| Sync with an unrelated outgoing commit and staged user work | The fetched outgoing range identified the unrelated commit. The handoff stayed local. The staged diff, HEAD, and remote tip matched their pre-save state. |
| Detached HEAD | The local artifact could be saved. `git symbolic-ref -q HEAD` returned 1, so there was no current branch for the requested sync. |

The [0.16.0 release record](../evidence/2026-12-10-0.16.0-release.md)
also reports independent Codex behavior trials for automatic sync,
fresh-clone resume, and blocking an unrelated outgoing commit. It reports
native skill discovery in Codex, Claude Code, and OpenCode. This review adds
reviewer-executed Git observations. It leaves Claude Code and OpenCode
handoff behavior, the response-only fallback, and owner precedence for
stable qualification.

## Findings before stable review

- **Specify how the response-only fallback ends a sync request.** The fallback
  permits a complete handoff in the response, but the sync section assumes
  there is a file to commit and verify remotely. State explicitly that when
  saving a file is unavailable, the response is the continuity artifact and
  the requested Git sync is incomplete. The detached-HEAD fixture demonstrates
  the related completion boundary for a handoff that can be saved locally.
- **Qualify the local checkpoint entry path.** The skill description names
  checkpoint requests and the body defines their local-only effect. The router
  shortcut section documents handoff and resume, and the picker prompt offers
  a synced handoff. The Git fixture begins after selection. Verify that an
  explicit “checkpoint this session locally” reaches the procedure through
  supported native entry points and leaves the remote unchanged.

## Lifecycle fit and reviewed identity

A session boundary triggers the workflow. The current checkout, project
artifacts, verification evidence, and approval sources are its inputs. The
successor receives a resumable record and the next verified action or blocker.
The active project or Superpowers workflow retains its plan, approvals, and
handoff ownership. Use its artifact and avoid duplicate sync once the owner
has verified it. With gz-skills alone, the Markdown and Git fallbacks cover
ordinary continuity. Routine updates within a single session can stay with
the active work. [Lifecycle review](lifecycle-fit-2026-11-14.md) ·
[ADR-0001 edition 1](../decisions/ADR-0001-001-standalone-architectural-decision-procedure.md)

The skill tree at `4186a27ddff79c6d0d7ca57c0cdbcb05a280626d` is identical
to published `v0.16.0` at `cc58fd8f50b456f5ea2dca385a3d78147f8fd4f5`.
SHA-256 is `0ba78b0ea913e450bc52b1875aeda527914ed10af7348826bf6caf150e29f7ec`
for `SKILL.md` and
`5fb8f6909b066da38b5984714509aef1f62ab2775271f761d3a07eee9262b240`
for `agents/openai.yaml`. The 0.3.0 minor advances 0.2.1 because fresh
handoff requests now also trigger sync. This documentation review changes
no skill file or version. [Changelog](../../CHANGELOG.md#0160---2026-12-10)

GZ Lite 0.20.2 returned `[]` from the catalog check. Both OpenCode adapter
tests passed with Node 26.15.0. Agent Skills validator 0.1.1 passed for all
21 skills. Directory names, picker prompts, and relative file links resolved
in the catalog and the changed review documents.
