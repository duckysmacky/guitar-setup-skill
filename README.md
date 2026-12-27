# Guitar setup skill

[![version](https://badgen.net/github/tag/duckysmacky/guitar-setup-skill?label=version&color=blue)](https://github.com/duckysmacky/guitar-setup-skill/releases/latest)

> Configure guitar and amplifier settings to play a certain song

An AI-agent skill for setting up guitar and amp settings for a specific song, artist, or style. It turns the gear you actually own into practical starting settings for pickups, amp controls, effects, and playing technique.

## Skills

| Skill | What it does |
| --- | --- |
| `guitar-setup` | Gives guitar and amp settings for a song, artist or tone using your own gear, and adjusts them from your feedback. |

### Usage

*In Codex skills are invoked as `$<skill>` instead of `/<skill>`*

```text
/guitar-setup I would like to play Deftones - Sextape
```

If a song has distinct lead and rhythm tones, the skill will ask which part you want, or you can ask for all of them. Settings are intended as a starting point - fine-tune by ear at your playing volume.

## Install

**This skill is mostly made for the chat apps** (Claude, ChatGPT and Gemini), but it also works in Claude Code and other agents.

### Claude Code

```sh
claude plugin marketplace add duckysmacky/duckysmacky-plugin-marketplace
claude plugin install guitar-setup@duckysmacky
```

### Claude app (desktop and web)

Install the plugin from my marketplace:

1. Open **Customize** in the left sidebar and go to the **Plugins** tab.
2. Click **Add**, then select **Add marketplace**.
3. Choose **Add from a repository** and enter `duckysmacky/duckysmacky-plugin-marketplace`.
4. Back in the **Plugins** tab, open **Discover**, select **guitar-setup** from the **Duckysmacky** marketplace, and click **Add**.

Or upload only the skill. Download `guitar-setup.zip` from the [latest release](https://github.com/duckysmacky/guitar-setup-skill/releases/latest), then:

1. Turn on **Code execution and file creation** in **Settings > Capabilities**.
2. Open **Customize**, then **Skills**.
3. Select **Add**, then **Upload skill**, and choose the ZIP.

Some versions show **Plugins** in the sidebar and **Upload plugin** in the menu.

### Codex

```sh
codex plugin marketplace add duckysmacky/duckysmacky-plugin-marketplace
codex plugin add guitar-setup@duckysmacky
```

### ChatGPT app

Install the plugin from my marketplace:

1. Add the marketplace using the terminal command in the Codex section above.
2. Restart the ChatGPT desktop app.
3. Select **ChatGPT**, choose **Work**, and open **Plugins**.
4. Select the **Duckysmacky** marketplace, choose **guitar-setup**, and install it.
5. Start a new chat to use the plugin.

Or upload only the skill. This is limited to eligible Business, Enterprise, Healthcare and Edu workspaces. Download `guitar-setup.zip` from the [latest release](https://github.com/duckysmacky/guitar-setup-skill/releases/latest), then:

1. Select **Plugins** in the sidebar and open the **Skills** tab.
2. Select **Add**, then **Upload from your computer**.

### Antigravity

Antigravity does not support third-party marketplaces, so install straight from the repository:

```sh
agy plugin install https://github.com/duckysmacky/guitar-setup-skill
```

This installs the plugin globally. To use it in a single workspace instead, clone the repository into `<project-root>/.agents/plugins/guitar-setup/`.

### Gemini app

Upload works on the web and in the Mac app, for personal accounts aged 18+. Download `guitar-setup.zip` from the [latest release](https://github.com/duckysmacky/guitar-setup-skill/releases/latest), then:

1. On [gemini.google.com](https://gemini.google.com), open **Customize** (under **More** if hidden), then **Skills**.
2. Click **Create**, then **Upload**, and select the ZIP.
3. Review and click **Create**. Invoke the skill with `/` in a chat.

### Other agents

`npx skills` supports Claude Code, Codex, Cursor, OpenCode, Gemini CLI, GitHub Copilot, and other agents. Let it detect installed agents automatically:

```sh
npx skills add duckysmacky/guitar-setup-skill
```

## How it works

1. On first use, the agent asks what guitar, amp, and pedals you have
2. It can save that information (using the included template) for future sessions, outside the skill folder so updates don't overwrite it:
   - agents with file access: `guitar-setup.md` in their own directory (`~/.claude/`, `~/.codex/`, `~/.gemini/`, `~/.config/opencode/`), or `~/.agents/` as a fallback
   - chat apps: the app's memory, or a text you paste into your personal preferences or custom instructions

   An existing `references/equipment.md` is still read
3. When you name a song, artist, or target tone, it identifies the relevant guitar part, researches the original sound when search is available, and accounts for differences between the original rig and yours
4. It returns concrete settings using only the controls your equipment has, plus brief playing and adjustment notes
5. If the result is too muddy, harsh, clean, distorted, or otherwise off, describe what you hear and it will suggest a focused correction
