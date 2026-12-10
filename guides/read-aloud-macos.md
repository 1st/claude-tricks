# Claude CLI: read answers aloud on macOS

How to make [Claude Code](https://claude.com/claude-code) (the `claude` CLI) **speak its answers aloud** on macOS, with colors and formatting kept and each word highlighted as it is read.

[← All tips](../README.md)

![Claude CLI reading an answer aloud, with the current word highlighted](../images/claude-cli-reading-highlight.png)

## TL;DR

1. Start Claude with mouse tracking turned off:
   ```bash
   CLAUDE_CODE_DISABLE_MOUSE=1 claude
   ```
   To make this permanent, [add it to `~/.claude/settings.json`](#make-it-permanent).
2. Turn on **Speak selection** in macOS (see [step 2](#step-2-enable-speak-selection-in-macos)).
3. Select text in Claude's answer and press <kbd>⌥ Option</kbd> + <kbd>Esc</kbd>.

---

## The problem

Claude CLI already lets you *speak to* Claude, which makes typing much easier. The other direction is missing: there is no built-in **Read Aloud** for Claude's replies.

Reading long answers on screen for hours is tiring. The usual macOS fallback, **Speak selection**, doesn't work out of the box with the new full-screen ("flicker-free") Claude CLI renderer. That renderer captures the mouse and handles text selection itself, so macOS never sees a normal text selection it can read aloud.

## The solution

### Step 1: Turn off mouse tracking in Claude CLI

Start Claude with the `CLAUDE_CODE_DISABLE_MOUSE` environment variable:

```bash
CLAUDE_CODE_DISABLE_MOUSE=1 claude
```

Claude keeps the new full-screen UI with all its colors and formatting. Mouse selection goes back to your terminal, and macOS can read the selected text aloud.

#### Make it permanent

So you don't have to type the variable every time, add it to your Claude settings file `~/.claude/settings.json`:

```json
{
  "tui": "fullscreen",
  "env": {
    "CLAUDE_CODE_DISABLE_MOUSE": "1"
  }
}
```

- The key must be **`env`**, not `environment`.
- If the file already has other settings, add these keys to the existing object. Don't replace the whole file.
- `"tui": "fullscreen"` keeps the new renderer as your default.

Start a new `claude` session for the change to take effect.

#### Optional: use the classic renderer instead

The classic (old) renderer also works with Speak selection and keeps text formatting. At the Claude CLI prompt, type:

```
/tui classic
```

(`/tui default` works too.) This switches the current session and all new sessions to the classic renderer. No extra environment variable is needed.

To go back to the new renderer, type:

```
/tui fullscreen
```

Claude relaunches the current session in the new UI and saves the setting for all new sessions:

![Claude CLI after switching back to the new full-screen renderer](../images/screenshot-enable-new-ui.png)

### Step 2: Enable Speak selection in macOS

1. Open **System Settings → Accessibility → Read & Speak**. On older macOS versions this page is called **Spoken Content**.
2. Turn on **Speak selection**.
3. Under **System voice**, pick a voice you like. Tip: for English, a **Siri** voice (for example *Siri (Voice 4)*) sounds the most natural and human-like of the built-in voices.

![macOS Read & Speak settings with Speak selection turned on and a Siri voice selected](../images/macos-speak-selection.png)

4. Click the **ⓘ** button next to *Speak selection* to fine-tune it:
   - **Keyboard shortcut:** default is <kbd>⌥ Option</kbd> + <kbd>Esc</kbd>
   - **Highlight content:** set to *Words* (or *Words and sentences*) to see each word highlighted as it is read
   - **Show controller:** *Automatically* shows a small player with speed, pause, stop and skip buttons while it reads

![Speak selection options: keyboard shortcut, word highlighting and controller](../images/macos-speak-selection-options.png)

### Step 3: Listen to Claude's answers

1. Select part of Claude's answer in the terminal with your mouse.
2. Press <kbd>⌥ Option</kbd> + <kbd>Esc</kbd>.
3. macOS reads the text aloud and **highlights each word as it is spoken**, which makes it easy to follow along or to look away and just listen.
4. Use the controller in the top-right corner to change the speed (**1x**), pause, skip, or stop. Pressing <kbd>⌥ Option</kbd> + <kbd>Esc</kbd> again also stops reading.

![Claude CLI answer being read aloud: the word "everyone." is highlighted and the speech controller is visible](../images/claude-cli-reading-highlight.png)

---

## Troubleshooting

### Blue text is hard to read on a dark background

If macOS switches between light and dark mode while Claude is running, some colors (especially blue text) can stay tuned for the old mode and become hard to read. To fix it:

1. Type `/theme` at the Claude CLI prompt.
2. Select any other theme.
3. Run `/theme` again and select **Auto**.

Claude then picks the right colors for the current macOS appearance.

## Other workarounds

I tried these before finding the solution above. They work, but each has a drawback.

### `claude --ax-screen-reader`

Starting Claude with the screen-reader flag removes the ASCII decoration, so Speak selection works.

- ✅ Works
- ❌ Colors and formatting are lost, so the output is hard to read on screen.

### Hand the session over to the Claude Desktop app

Connect your local CLI session to the Claude Desktop app and press its **Read** button.

- ✅ Works, and the text stays formatted
- ❌ You have to switch apps. It is a workaround, not a CLI feature.

## Feature request to Anthropic

Ideally Claude CLI would support **Read Aloud** natively, next to the existing voice input, and macOS Speak selection would work with the new renderer without disabling the mouse. One option: give speech tools a plain-text version of the output while keeping the colored output on screen.

---

Something doesn't work? [Report a problem](../README.md#something-doesnt-work).

Written by **[Anton Danylchenko](https://github.com/1st)**. 👉 [Follow @1st on GitHub](https://github.com/1st) for more tips.
