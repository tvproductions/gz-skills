---
name: gzs-session-handoff
description: Use when the user types handoff or resume, explicitly asks for a fresh engineering handoff, or asks to checkpoint work for another session or agent.
compatibility: Designed for Git repositories that can store or reference a Markdown handoff; adapt GitHub issue and PR checks when another tracker is used.
metadata:
  govzero-version: "0.3.1"
  govzero-portability: "portable"
  govzero-origin: "gz-skills"
---

# GovZero Session Handoff

A handoff is an evidence-backed continuity artifact. It records where to resume;
the artifact itself does not authorize an action.

## Session prompts

- `handoff`, `handoff + git sync`, or an explicit request for a new handoff
  authorizes a fresh file followed automatically by ordinary Git sync under
  the project's current rules.
- `handoff only` or an explicit new handoff without sync creates a fresh local
  handoff.
  A checkpoint without a request for a new handoff or Git sync is local too.
- `resume` finds and verifies the latest applicable handoff in this session.
  `resume <path>` selects a particular handoff.

When a project workflow owns handoff, use its artifact and selection rules.
If the request calls for Git sync, run it after creation when the owner permits
it and has not already synced the artifact. Release publication follows the
project's separate release policy.

## Discovery and fallback

Prefer, in order:

1. The repository's handoff command, template, and canonical storage location,
   when a project workflow owns handoff.
2. The location the user names or the project's existing handoff directory.
   If neither exists, use `docs/handoffs/` under the repository root.
3. The complete handoff in the response itself.

The third rung is the floor and cannot fail, because it needs no filesystem at
all. State where the handoff lives whichever rung produced it, and never leave
a temporary file as its only copy.

## Create

1. Select the destination per the order in § Discovery and fallback, replacing
   no unrelated content. State where the handoff is available; never leave a
   temporary file as its only copy. If the user requests a fresh handoff, create
   a new artifact and preserve earlier handoffs. Use the project's filename
   convention or a filename with a UTC timestamp and a short topic.
2. Capture observed state before summarizing: observation time, Git branch,
   HEAD, worktree, verification already run, active plan or work item, and
   material artifact paths. Mark local-only state so a successor does not assume
   it is available in another workspace.
3. Reference existing specs, plans, GitHub issues and PRs, ADRs, commits, diffs,
   audit findings, and reports by path or URL. Summarize only context not already
   durable there; do not repeat a project's backlog or plan narrative.
4. Start with a short resume point: current objective; exact plan or work-item
   step and source link when one exists, otherwise the unfinished task; latest
   result and supporting evidence; first concrete permissible action; expected
   observable result; and the condition for stopping or seeking approval. Link
   the exact failed finding when it determines the next action. If work is
   blocked, name the prerequisite instead of implying execution can begin. Use
   any user-specified next-session focus to select the action.
5. Include the remaining context, combining sections when that is clearer:

   - Current state and last completed action
   - Important context and constraints
   - Decisions, distinguishing user rulings from agent choices; record the scope
     and source of standing authorization separately from pending approvals
   - Follow-on actions in order
   - Pending work, blockers, and open loops
   - Verification already run and verification still required
   - Evidence and artifact references
   - Suggested skills for the next session, when relevant

6. Redact credentials, tokens, authentication headers, private personal data,
   and sensitive captured output. Write Markdown as literal text. If using a
   shell here-document, quote its delimiter. Before staging or syncing, re-read
   the saved file and verify its Git state, resume point and paths. Mark any
   intentionally missing paths.
7. If the request calls for Git sync, follow [Sync the handoff](#sync-the-handoff)
   as soon as the durable handoff is saved. If a durable file cannot be saved,
   deliver the complete handoff in the response. Report the requested sync as
   incomplete and identify the blocker that prevented the file from being saved.
8. Report the handoff location, the sync result and the first advised action.

## Sync the handoff

Use the project's sync workflow or `gzs-git-sync`. If neither is available, use
the project's required checks and ordinary Git to sync the current branch.

Before committing or pushing for this handoff, fetch the configured remote.
Review the intended save point, including every existing commit that the push
would send. If any outgoing commit is outside the authorized scope, leave the
handoff local and report which commit blocks sync. Keep the branch, index and
unrelated work in place. Apply the same check after any reconciliation.

Run the required checks on the content to be pushed. Commit only the intended
save point with hooks enabled, reconcile without rewriting published history,
and push the current branch to its configured destination. Fetch again and
verify that local and remote branch tips match and that the remote contains the
handoff. If any step is blocked, preserve the handoff and report its path and
the blocker. Report an unaligned branch as incomplete sync.

## Resume

1. Use the handoff the user names or the project workflow selects. Otherwise
   look in the project handoff directory or `docs/handoffs/`. Select the latest
   handoff that fits the current branch and known work item. For tracked files,
   use the order in which the branch's first-parent history added the files
   that still exist at `HEAD`. For a newer local-only handoff, verify its recorded
   time, branch and starting commit before selecting it. If several candidates
   fit equally well, ask for the path. If none fits, report what is missing.
2. Read the selected handoff and the authoritative artifacts needed to verify
   its resume point. Treat its observations as dated evidence, not current truth.
3. Compare its Git branch, HEAD, worktree assumptions, relevant GitHub issue or
   PR state, and evidence paths with current state. Increase verification with
   age and drift.
4. Present the current state, stale assumptions, and next action. Continue work
   within the current request or standing authorization verified from its
   source, following any active project approval rules. Seek approval when
   authorization is absent, unclear, or no longer covers the action; do not
   request it again solely because the work crossed a session boundary.

Completion requires a successor to locate the exact resumption point and
distinguish settled decisions, observed state, authorized actions, and unresolved
uncertainty without reconstructing the previous conversation.
