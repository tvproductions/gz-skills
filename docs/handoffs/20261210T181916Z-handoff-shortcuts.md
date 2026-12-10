# Handoff shortcuts and the 0.16.0 release

## Resume point

Check the current `main` checkout and the release record for 0.16.0. Confirm
the published tag, the marketplace index, and branch alignment before relying
on the release. If a publication step remains outstanding, start with the
first incomplete step in the [packaging procedure](../packaging.md#publish-a-bundle).
Once the release and sync are verified, report the result and stop. Other
repositories manage their own adoption independently.

## State before the save point

Observed on December 10, 2026 at 18:19:16 UTC. Local `main` and the GitHub
branch pointed to `ad277c088e422f3da7b99dafdae60ffe2562e705`. The worktree
held the 0.16.0 handoff and router changes, release mirrors, and documentation.
The published baseline was `v0.15.1` at
`217ae5eca2817b21c7668093929c9848b5ec60d8`. GitHub had no `v0.16.0` tag yet.
Find this handoff's save point in the Git history for this file.

`handoff` and `handoff + git sync` both create a fresh handoff and automatically
run Git sync within the project's rules. `handoff only` saves locally. In a
new session, `resume` selects the latest applicable handoff and continues from
its verified resume point. The review found that plain Git could push a detached
handoff commit and leave the original branch unaligned. The revised procedure
checks the entire outgoing commit range and keeps the handoff local when an
unrelated commit would go out with it.
[Session handoff skill](../../skills/gzs-session-handoff/SKILL.md) ·
[Router](../../skills/gzs-router/SKILL.md) · [Changelog](../../CHANGELOG.md#0160---2026-12-10)

## Evidence and authority

- Disposable Codex sessions verified a fresh handoff and automatic push with
  only the router and handoff skills installed. A separate clone resumed the
  synced handoff and carried out its read-only evidence check. With an unrelated
  local-only commit, `handoff + git sync` saved the file and reported the
  blocker. The local branch tip, index and remote tip stayed in place.
- The catalog check, the Agent Skills validation of all 21 skills, and both
  OpenCode adapter tests passed before the release commit. Use the release
  record for exact-commit and channel results.
- The maintainer said “on that note, handoff.” The catalog shortcut authorizes
  Git sync. This repository's standing policy includes publication when sync
  covers pending bundle or skill versions. [Repository instructions](../../AGENTS.md#versioning-and-provenance)
- The source review compared GZ Lite main at
  `36ceb3a1cc9ced1c162025417a82b54491b28d88` with
  `152eb09b1f2479a19a8d4d108098d1866e979a66`. Its SemVer and major-release PRD
  rules still apply. Changes to its own release mirrors, lite management
  records, and Python adopter CI stay with GZ Lite. This catalog follows its
  existing native packaging sequence and publisher checks.
  [Reviewed source](https://github.com/tvproductions/gzlite/compare/152eb09b1f2479a19a8d4d108098d1866e979a66...36ceb3a1cc9ced1c162025417a82b54491b28d88)
