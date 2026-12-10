# Install gz-skills for OpenCode v2

In the adopting project's `opencode.jsonc`, select the published v0.16.0 Git package by its immutable tag.

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": [
    "git+https://github.com/tvproductions/gz-skills.git#v0.16.0"
  ]
}
```

OpenCode loads the package's adapter and registers the canonical `skills/`
tree. Invoke `gzs-router` to choose a workflow. For session continuity, the
router handles the `handoff` and `resume` prompts. It selects the explicit-only
`gzs-session-handoff` and `gzs-git-sync` skills as applicable.

OpenCode owns installation and updates for this project. Change the pinned
tag in that repository when deliberately updating. Avoid installing a
second vendored copy of the same skills in its discovery scope.

Start a fresh project session and inspect the installed package revision and native skill list. Confirm the router resolves from the selected package.
