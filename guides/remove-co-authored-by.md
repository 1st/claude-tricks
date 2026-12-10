# Claude Code: commit without the "Co-Authored-By: Claude" line

By default, Claude Code adds attribution to the commits and pull requests it creates, for example:

```
Co-Authored-By: Claude <noreply@anthropic.com>
```

and a "🤖 Generated with Claude Code" line at the end of PR descriptions. Here's how to turn that off so your commits contain only your own name.

[← All tricks](../README.md)

## The setting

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

## Which settings file to use

- **On your computer (CLI and Desktop):** `~/.claude/settings.json` in your home directory.
- **On a server:** `~/.claude/settings.json` in the home directory of the user who runs `claude` on that machine.
- **Claude Code in the cloud:** cloud sessions don't see the settings file on your computer, so add the block to `.claude/settings.json` inside the repository and commit it. Every session that works on this repository, local or cloud, then commits without attribution.

---

Something doesn't work? [Report a problem](../README.md#something-doesnt-work).

Written by **[Anton Danylchenko](https://github.com/1st)**. 👉 [Follow @1st on GitHub](https://github.com/1st) for more tricks.
