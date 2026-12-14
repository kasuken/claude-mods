# claude-mods

My Claude Code mods in one marketplace, so a new or reset computer gets them all back with a few commands.

| Mod | What it does |
| --- | --- |
| brain-dump | Turns a long, messy prompt into a four-part brief: the job, the why, the guardrails, what done means |
| where-am-i | A live recap above the prompt: goal, what Claude is doing, what it needs from you, next step. `/where` for a longer one |
| cache-clock | Countdown until the chat's cache goes cold. `/keepwarm` keeps it warm while you're away (uses some quota) |
| effort-optimizer | Before each prompt, suggests the right effort level |
| chat-inventory | An "In this chat" pane: to-dos, connectors, skills and files used. `/inventory` |
| reflect | When you correct Claude, offers to save the correction as a rule in CLAUDE.md or a rules folder |
| mods | `/mods` opens a panel to turn every mod on or off |
| pixel-pet | Animated pixel-art companion above the prompt, installed from [lakmadev/pixel-pet](https://github.com/lakmadev/pixel-pet) |

## Restore on a new computer

Needs Claude Code 2.1.287 or newer (`claude --version`, `claude update`).

```powershell
claude plugin marketplace add kasuken/claude-mods
```

```powershell
foreach ($m in 'brain-dump','where-am-i','cache-clock','effort-optimizer','chat-inventory','reflect','mods','pixel-pet') { claude plugin install "$m@claude-mods" }
```

On macOS or Linux:

```bash
for m in brain-dump where-am-i cache-clock effort-optimizer chat-inventory reflect mods pixel-pet; do claude plugin install "$m@claude-mods"; done
```

Then open a new Claude Code session. reflect asks once for a rules folder the first time it needs one.

## Changing a mod

1. Edit it under `plugins/<mod>/`.
2. Bump its version in `plugins/<mod>/.claude-plugin/plugin.json` and in `.claude-plugin/marketplace.json` (Claude only picks up a change when the version goes up).
3. Commit and push, then on each computer:

```powershell
claude plugin marketplace update claude-mods
```

```powershell
claude plugin update <mod>@claude-mods
```

## Credits

- brain-dump, cache-clock, effort-optimizer, chat-inventory, reflect and mods are by [Ben AI](https://www.benai.co), shared for free, from the Martes AI pack for Riccardo Belli Contarini's video. Translated here from Italian to English.
- where-am-i is by [Hamza Zafar](https://github.com/hamzafer), MIT licence (in its folder).
- pixel-pet is by [lakmadev](https://github.com/lakmadev), MIT licence, and is installed straight from its own repository.
