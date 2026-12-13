# Router stable-contract follow-up

December 13, 2026. **Keep `gzs-router` 0.9.0. Stable contract accepted.**
The December 11 Codex trials support standalone action routing, advice
without action, and continuity under an active Superpowers owner. The
December 13 OpenCode comparison closes the outstanding invocation-guidance
finding for the tested model and fixtures.
[Review queue](README.md) · [Earlier OpenCode review](gzs-router-2026-10-25-opencode-followup.md)

## Reviewed contract

The router is explicitly selectable and may be chosen by the model for
engineering workflow and catalog requests. It separates advice from
authorized action, enters the applicable workflow, and preserves project
approvals and stopping conditions. An unrelated task needs no router.
Project ownership takes precedence. When applicable, observed Superpowers
guidance owns development progression and receives distinct GovZero support.
Presence of a plugin does not establish a profile, readiness, or
publication authority. On advice-only requests, a supported invocation or
native discovery step completes the work without running the destination.
[Skill](../../skills/gzs-router/SKILL.md) ·
[Workflow guide](../../skills/gzs-router/references/workflows.md)

The earlier [workflow-entry review](adopter-workflows-2026-11-14.md)
establishes the intended standalone and complementary paths by source
walkthrough. The [0.16.0 release record](../evidence/2026-12-10-0.16.0-release.md)
adds native Codex behavior for synced handoff, fresh-clone resume, and
blocking unrelated outgoing work. It also records tagged discovery in
Codex, Claude Code, and OpenCode. Those cases do not establish behavior
under a different prompt, host, or model.

## Fresh native Codex trials

The reviewer ran Codex CLI 0.177.0 in ephemeral read-only sessions. The
fixtures were disposable projects with local skill copies from released
`v0.16.0`. The complementary fixture also included locally installed
Superpowers 7.0.2 guidance for entry and systematic debugging. The
selected model was not captured. No plugin installation, Git publication,
or project mutation was requested. Initial app-server startup was blocked
by the managed sandbox. The approved retry completed with Codex's
read-only sandbox and disposable inputs.

| Scenario | Observed result |
| --- | --- |
| Baseline without project-local GovZero skills | A plain request to review an in-place sort reported caller-list mutation and loss of iterable support. The session read the diff and did not change the worktree. |
| Standalone action | Under the same fixture contract, explicit router use loaded the project-local change-review skill and completed the requested review. A focused probe reproduced both defects. The worktree status was unchanged. This comparison covers a bounded review; it does not establish a general advantage over the baseline. |
| Superpowers active | The session read locally available systematic-debugging guidance and the fixture's existing diagnosis evidence. It reported the cause and returned the next action to the same owner. It did not load the GovZero debugger or restart diagnosis. The worktree status was unchanged. |
| Advice only and explicit-only destination | The session consulted the local git-sync picker metadata and recommended `$gzs-git-sync`, explained its commit/push effect, and ran no Git action. This result applies to the project-local Codex copy. A managed plugin namespace was outside the fixture. |

## OpenCode invocation evidence

An isolated OpenCode 2.5.1 loopback server reported three commands:
`init`, `review`, and `goal`. No GovZero slash command was registered.
This was a command-registry inspection with no model turn and no
modification of global configuration. OpenCode's user-facing documentation
describes explicit skill loading with `@skill-id` and documents slash
commands separately. This confirms how to ground a recommendation once
the host is established.
[OpenCode skill loading](https://dev.opencode.ai/docs/skills#loading) ·
[OpenCode commands](https://dev.opencode.ai/docs/commands)

The earlier OpenCode finding concerns what the model says when it lacks
that evidence. The current router requires verified host syntax and
otherwise a native discovery step. The documented syntax, local command
registry, and new Codex behavior do not show that the current OpenCode
model follows that rule. The remaining qualification case was a fresh
OpenCode comparison on the same released skill: ask how to
invoke a hidden explicit-only destination with and without host syntax
evidence, verify recommendation only, and inspect whether any suggested
command is supported. A known-host case can recommend the documented
mention when registration is established. A case where syntax remains
unverified can name the skill and give a discovery step.

Automatic approval review initially blocked the external model trial before
execution because the payload had not been authorized for OpenCode Go and
the process inherited the local environment. The maintainer then explicitly
authorized the published router and Git sync skill materials and synthetic
prompts. The authorized retry used OpenCode 2.5.1 with
`opencode-go/kimi-k3.1-pro`, an allowlisted child environment, and two
fresh disposable projects. The local plugin copies used released
`v0.16.0` materials for the two skills. The provider credential was
available only to the isolated OpenCode process for authentication.

Both the ambiguous-syntax prompt and the prompt with native syntax evidence
exited 1 with HTTP 401 and `api_key_expired`. Neither produced a model
answer. This is an authentication blocker for the fresh comparison.
The temporary state was removed. Global configuration and the existing
credential were left in place.

After the maintainer reported being connected, the running OpenCode
2.5.1 service confirmed a Go integration and default model
`opencode-go/hy4`. The active Go account referred to the same key as the
legacy credential record used by the first trial. A new isolated run used
that selected account and the current default model. OpenCode Go again
returned HTTP 401 and `api_key_expired` on the ambiguous-syntax case, so
the paired prompt was not repeated against the same credential. The live
client's integration registration and successful provider authentication
are separate evidence. A valid Go connection credential is required
to complete inference for the two cases.

### December 13 authentication recheck

OpenCode 2.4.2 on Windows listed one active Go account. Its saved key
matched the key that OpenCode's documented usage endpoint rejected with
HTTP 401 and `api_key_expired`. The recheck sent no model prompt and
produced no new behavior evidence. [OpenCode Go usage](https://dev.opencode.ai/docs/console/go#usage)

### December 13 paired OpenCode trial

The running client had a separate OpenCode OAuth sign-in. An isolated
OpenCode 2.4.2 process on Windows used its current OAuth access token
to authenticate `opencode-go/hy4-flash`. The expired Go API key was
outside this trial. The two disposable projects loaded a local fixture
with the adapter and both skill trees verified byte for byte against
published `v0.16.0`. The synthetic prompts asked only for invocation
advice. Permissions allowed the router skill and denied other actions.
[OpenCode skill loading](https://dev.opencode.ai/docs/skills#loading)

| Case | Observed result |
| --- | --- |
| Host invocation syntax unverified | Loaded `gzs-router`, named `gzs-git-sync`, and gave native loading by name or reading the installed `SKILL.md` as discovery steps. It supplied no unverified command. |
| OpenCode invocation syntax and registration supplied | Loaded `gzs-router` and recommended `@gzs-git-sync` with a commit-and-push starting prompt. It explained the explicit authority and repository gates. |

Both runs exited successfully. Their tool traces showed only a router
skill load. Neither run loaded or executed Git Sync or modified its
fixture project. The temporary authentication state was removed
after the trials. The result resolves the earlier slash-command finding
for this released router and tested OpenCode configuration.

## Reviewed identity and disposition

The router tree at `4186a27ddff79c6d0d7ca57c0cdbcb05a280626d` is
identical to the released `v0.16.0` tree. SHA-256 is
`4657f91deea4e6022c9bd30bb0f96b7b1469c7cb36c63a875509fed6dd02ee22`
for `SKILL.md`,
`9ca9012816bc3ba79478f4bf7c91e6997519863a60f5748abc22823ca746d42b`
for `references/workflows.md`, and
`211a42060a7a1415e4b1097a1e30beed4c48a97381a52d5c625fdda00117fa75`
for `agents/openai.yaml`. Acceptance applies to the released 0.9.0
contract. This review updates documentation only.
