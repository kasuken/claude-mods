<div align="center">

# 🧩 claude-mods

**My Claude Code setup, one command away on any computer.**

Eight mods that change how Claude Code looks and works: they tidy your prompts, show what Claude is doing, watch your cache and effort, remember your corrections, and add a little pixel friend above the prompt.

[![Claude Code](https://img.shields.io/badge/Claude_Code-2.1.287%2B-D97757?logo=anthropic&logoColor=white)](https://claude.com/claude-code)
[![Mods](https://img.shields.io/badge/mods-8-6E56CF)](#-the-mods)
[![Platforms](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-informational)](#-install)

[The mods](#-the-mods) · [Install](#-install) · [Commands](#-commands) · [Updating a mod](#%EF%B8%8F-updating-a-mod) · [Credits](#-credits)

<img src="https://raw.githubusercontent.com/lakmadev/pixel-pet/main/docs/promo/pixel-pet-0.3.gif" alt="pixel-pet above the Claude Code prompt" width="640">

</div>

---

## ✨ The mods

| | Mod | What you get | Try it |
| :-: | --- | --- | --- |
| 🧠 | **brain-dump** | Paste or dictate a long, rambling prompt and get a clean four-part brief: **the job, the why, the guardrails, what done means**. It asks up to three questions first, only about what's really missing. | `/shape` |
| 🧭 | **where-am-i** | A live line above the prompt: the goal, what Claude is doing now, what it's waiting on you for, and the next step. | `/where` |
| ⏱️ | **cache-clock** | A countdown to when the chat's prompt cache goes cold, so you know when a reply is cheap. *Keep warm* pings it in the background while you step away. | `/cacheclock` · `/keepwarm` |
| 🎚️ | **effort-optimizer** | Reads each prompt, picks the effort level it actually needs and offers to switch, or switches for you in auto mode. | `/effort-optimizer` |
| 🗂️ | **chat-inventory** | An **In this chat** side pane: the to-do list, connectors, context files and skills used so far. | `/inventory` |
| 🪞 | **reflect** | When you correct Claude, it offers to save the correction as a lasting rule in `CLAUDE.md` or in a rules folder you choose. | `/reflect` |
| 🎛️ | **mods** | One panel that finds every mod on the computer and turns each one on, off, shown or hidden, in all chats. | `/mods` |
| 🐣 | **pixel-pet** | An animated pixel pet in a world that follows your day. It narrates Claude's work, cheers when tests pass, waves when Claude needs you, and shows a live context meter. | `/pet` |

> [!TIP]
> Not every mod has to be on all the time. Open `/mods` to switch any of them off or hide it, in every chat at once.

## 🚀 Install

You need **Claude Code 2.1.287 or newer** (2.1.286 in the desktop app). Check with `claude --version`, update with `claude update`.

**1. Add this repository as a plugin marketplace**

```powershell
claude plugin marketplace add kasuken/claude-mods
```

**2. Install all eight mods**

Windows (PowerShell):

```powershell
foreach ($m in 'brain-dump','where-am-i','cache-clock','effort-optimizer','chat-inventory','reflect','mods','pixel-pet') { claude plugin install "$m@claude-mods" }
```

macOS or Linux:

```bash
for m in brain-dump where-am-i cache-clock effort-optimizer chat-inventory reflect mods pixel-pet; do claude plugin install "$m@claude-mods"; done
```

**3. Open a new Claude Code session.** That's it: the mods load on their own.

> [!NOTE]
> Want just a few? Install them one at a time, for example `claude plugin install where-am-i@claude-mods`. Inside Claude Code, `/plugin` lets you browse the marketplace instead.

## ⌨️ Commands

| Command | What it does |
| --- | --- |
| `/shape` | Turns brain-dump's prompt shaping on or off |
| `/where` | A longer recap of the session so far |
| `/cacheclock` | Shows or hides the cache clock (`hide`, `demo` for a 60-second cache, `auto` to go back to normal) |
| `/keepwarm` | Keeps the cache warm with a small ping 45 s before it cools (`/keepwarm off` stops it) |
| `/effort-optimizer` | Shows its status, or sets `auto`, `suggest`, `on` or `off` |
| `/inventory` | Opens the **In this chat** pane |
| `/reflect` | Turns reflect on or off; `/reflect folder` forgets the saved rules folder |
| `/mods` | Opens the panel that switches every mod on or off |
| `/pet` | Names, colours and settings for your pet, such as `/pet color pink` and `/pet scene off` |

## ⚙️ Settings

Two mods have settings you can fill in. Neither needs one to work.

- **reflect: rules folder.** This is where *Save to vault* writes rule notes. Leave it empty and reflect asks you once.
- **pixel-pet** has two optional settings.

Set them inside Claude Code:

```text
/plugin configure reflect@claude-mods
/plugin configure pixel-pet@claude-mods
```

> [!WARNING]
> **Keep warm costs quota.** Each ping re-reads the chat from cache, at roughly 5–10% of the normal price. It stops by itself after 2 hours, after 30 pings or when you send a message.

## 🛠️ Updating a mod

Every mod lives in [`plugins/`](plugins), and [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json) lists them. pixel-pet is the exception: it installs straight from [its own repository](https://github.com/lakmadev/pixel-pet).

```text
claude-mods/
├── .claude-plugin/marketplace.json   # the catalog Claude Code reads
└── plugins/
    ├── brain-dump/                   # each mod: .claude-plugin/plugin.json + hooks/register.tsx
    ├── cache-clock/
    ├── chat-inventory/
    ├── effort-optimizer/
    ├── mods/
    ├── reflect/
    └── where-am-i/
```

1. Edit the mod in `plugins/<mod>/`.
2. Check it:

   ```powershell
   claude plugin validate .
   ```

3. **Bump its version** in both `plugins/<mod>/.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json`.
4. Commit and push, then on each computer run:

   ```powershell
   claude plugin marketplace update claude-mods
   ```

   ```powershell
   claude plugin update <mod>@claude-mods
   ```

> [!IMPORTANT]
> Claude Code caches installed mods by version. If you change a mod without raising its version, the change never reaches the computers that already have it.

## 🙏 Credits

These mods were made by other people and are collected here for my own setup.

- **brain-dump, cache-clock, effort-optimizer, chat-inventory, reflect and mods** are by [Ben AI](https://www.benai.co), shared for free. This copy comes from the Martes AI pack for Riccardo Belli Contarini's video, translated from Italian to English.
- **where-am-i** is by [Hamza Zafar](https://github.com/hamzafer) under the [MIT licence](plugins/where-am-i/LICENSE).
- **pixel-pet** is by [lakmadev](https://github.com/lakmadev/pixel-pet) under the MIT licence, and installs straight from the author's repository.
