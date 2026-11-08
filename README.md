# Guitar Setup Skill

An AI-agent skill for setting up guitar and amp settings for a specific song, artist, or style. It turns the gear you actually own into practical starting settings for pickups, amp controls, effects, and playing technique.

## Install

**This skill is mostly made for Claude Web/Desktop** and not for agents, but can also be installed for use in Claude Code and other Agents

### Claude Web/Desktop

Add my custom skills marketplace:

```
Customize -> Plugins -> Add -> Add marketplace -> Add from a repository -> Paste 
"github.com/duckysmacky/duckysmacky-plugin-marketplace"
```

Then install the skill from newly added markplace:

```
Customize -> Plugins -> Browse -> Personal -> Find this skill and press "+"
```

### Claude Code

Add my custom skills marketplace:

```bash
claude plugin marketplace add duckysmacky/duckysmacky-plugin-marketplace
```

Install the skill as a Claude Code plugin:

```bash
claude plugin install guitar-setup@duckysmacky
```

### Any other agents

`npx skills` supports Claude Code, Codex, Cursor, OpenCode, Gemini CLI, GitHub Copilot, and other agents. Let it detect installed agents automatically:

```bash
npx skills add duckysmacky/guitar-setup-skill
```

## How it works

1. On first use, the agent asks what guitar, amp, and pedals you have
2. It can save that information in `references/equipment.md` (from the included template) for future sessions
3. When you name a song, artist, or target tone, it identifies the relevant guitar part, researches the original sound when search is available, and accounts for differences between the original rig and yours
4. It returns concrete settings using only the controls your equipment has, plus brief playing and adjustment notes
5. If the result is too muddy, harsh, clean, distorted, or otherwise off, describe what you hear and it will suggest a focused correction

## Use it

```text
/guitar-setup I would like to play Deftones - Sextape
```

If a song has distinct lead and rhythm tones, the skill will ask which part you want, or you can ask for all of them. Settings are intended as a starting point—fine-tune by ear at your playing volume.
