---
title: Fix colors after a dark mode switch
nav_order: 4
---

# Claude Code: fix hard-to-read colors after a light/dark mode switch

How to get readable colors back in Claude CLI after macOS switches between light and dark mode.

[← All tricks](../README.md)

## The problem

If macOS switches between light and dark mode while Claude CLI is running, some colors can stay tuned for the old mode. Blue text on a dark background, for example, becomes very hard to read.

## The solution

1. Type `/theme` at the Claude CLI prompt.
2. Select any other theme.
3. Run `/theme` again and select **Auto**.

Claude then picks the right colors for the current macOS appearance.

---

Something doesn't work, or have an idea? [Send feedback](../README.md#feedback).

Written by **[Anton Danylchenko](https://github.com/1st)**. 👉 [Follow @1st on GitHub](https://github.com/1st) for more tricks.
