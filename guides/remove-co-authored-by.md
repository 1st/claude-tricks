---
title: Commit without Co-Authored-By
nav_order: 3
---

# Claude Code: commit without the "Co-Authored-By: Claude" line

How to stop Claude Code from adding its attribution to your commits and pull requests.

[← All tricks](../README.md)

## The problem

By default, Claude Code adds attribution to the commits and pull requests it creates. Every commit message ends with:

```
Co-Authored-By: Claude <noreply@anthropic.com>
```

and PR descriptions end with a "🤖 Generated with Claude Code" line. If you want your commits to contain only your own name, turn this off.

## The solution

### The setting

Add this `attribution` block to a Claude settings file:

```json
{
  "attribution": {
    "commit": "",
    "pr": "",
    "sessionUrl": false
  }
}
```

- `"commit": ""` removes the `Co-Authored-By` line from commit messages.
- `"pr": ""` removes the "Generated with Claude Code" line from pull request descriptions.
- `"sessionUrl": false` stops Claude from adding a link to its session.

If the file already has other settings, add the `attribution` key to the existing object. Don't replace the whole file. Start a new session for the change to take effect.

### Which settings file to use

- **On your computer (CLI and Desktop):** `~/.claude/settings.json` in your home directory.
- **On a server:** `~/.claude/settings.json` in the home directory of the user who runs `claude` on that machine.
- **Claude Code in the cloud:** cloud sessions don't see the settings file on your computer, so add the block to `.claude/settings.json` inside the repository and commit it. Every session that works on this repository, local or cloud, then commits without attribution.

---

Something doesn't work, or have an idea? [Send feedback](../README.md#feedback).

Written by **[Anton Danylchenko](https://github.com/1st)**. 👉 [Follow @1st on GitHub](https://github.com/1st) for more tricks.
