### Hi, I'm Talles 👋

Web App Developer at [Parity Technologies](https://parity.io), working on Polkadot.
Outside of that I build a small family of native macOS and Rust tools that all talk to the same agent.

[tallesborges.com](https://tallesborges.com)

---

## 🧩 The z-family

Everything starts with **zdx**, a coding agent I wrote in Rust. The rest are thin native front ends that shell out to it, so there is exactly one place where the AI logic lives.

| Project | What it is | Stack |
| --- | --- | --- |
| **[zdx](https://github.com/tallesborges/zdx)** | Agentic CLI: interactive TUI, headless `exec`, Telegram bot, monitor dashboard, subagents, skills, memory, MCP | Rust, Ratatui, Tokio |
| **[zmux](https://github.com/tallesborges/zmux)** | Keyboard-first macOS terminal multiplexer: workspaces, tabs, splits, leader keys, `zmux://` URL scheme | Swift, AppKit, libghostty |
| **[zbar](https://github.com/tallesborges/zbar)** | Menu-bar companion for zdx: `⌃⌥Space` quick ask, `⌃⌥A` actions on selected text, full session in one keystroke | Swift, AppKit, Carbon hotkeys |
| **[zscribe](https://github.com/tallesborges/zscribe)** | Local meeting recorder: mic + system audio, transcript, diarization and notes. Self-hosted alternative to Spellar/Granola | Swift, ScreenCaptureKit, AVFoundation |
| **znotes** | Native Markdown reader for a folder vault: wikilinks, folder outline, history *(prototype)* | Swift, AppKit, WKWebView |

**How they connect**

```
        zbar  ──┐                    ┌──►  zmux://  (open a full session)
                ├──►  zdx exec  ─────┤
     zscribe  ──┘   zdx transcribe   └──►  notes, summaries, actions
```

## 🛠️ Also shipping

| Project | What it is | Stack |
| --- | --- | --- |
| **[agentic-system-prompts](https://github.com/tallesborges/agentic-system-prompts)** ⭐ 179 | A curated collection of system prompts and tool definitions from production AI coding agents. If you have ever wondered how these things are actually steered, start here | Jinja, Markdown |
| **[mxcli](https://github.com/tallesborges/mxcli)** | One-shot Matrix CLI: read, search and send messages from the terminal. E2EE-aware, no daemon, local SQLite FTS5 search | Rust, matrix-rust-sdk |

### Polkadot side projects

- **[dotkit](https://github.com/tallesborges/dotkit)** Rust CLI for the Trinity stack: Bulletin storage, DotNS naming, Statement Store
- **[dotshare](https://github.com/tallesborges/dotshare)** encrypted file drops on the Polkadot Bulletin chain, shared via `.dot` links

## ⚙️ Tools of the trade

Rust · Swift / AppKit · TypeScript · Neovim · Ghostty · macOS

---

*Always learning.*
