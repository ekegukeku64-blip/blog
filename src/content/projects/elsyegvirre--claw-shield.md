---
title: "elsyegvirre/claw-shield"
owner: "elsyegvirre"
name: "claw-shield"
fullName: "elsyegvirre/claw-shield"
description: "Zero-trust firewall & sandbox for local AI agents. Stop your AI from deleting prod or leaking .env files."
sourceUrl: "https://github.com/elsyegvirre/claw-shield"
stars: 132
forks: 0
language: "未知"
topics: ["ai-agents", "cli", "developer-tools", "llm", "sandbox"]
license: "MIT"
defaultBranch: "main"
snapshotDate: "2026-12-30"
pushedAt: "2026-12-29T10:06:29Z"
---

> 本页保存的是公开项目资料快照，阅读过程不需要连接 GitHub。

# 🛡️ AgentGuard

**Zero-trust firewall & sandbox for local AI agents.**  
Stop autonomous agents from accidentally running `rm -rf`, leaking `.env` secrets, or pushing broken code to `main`.

*图片：Release*

### 📥 Direct Downloads (Windows)

*图片：Download MSI Installer*
*图片：Download PS1 Script*

---

## 🎥 Demo

*(Insert a 5–7 second GIF here: on the left, an AI agent tries to delete a folder or read `.env`; on the right, a red AgentGuard prompt blocks the action)*

---

## ✨ Why AgentGuard?

AI agents are great until they hallucinate a destructive shell command. **AgentGuard** wraps any CLI agent in a lightweight, zero-config security layer:

- 🔒 **Secret Blocker:** Automatically redacts `.env`, SSH keys, and API tokens before they reach the LLM context.
- 🛑 **Destructive Command Interception:** Pauses risky commands (`rm -rf`, `Remove-Item -Recurse`, `DROP TABLE`, `git push --force`) for human approval.
- 📦 **Instant Rollback:** Takes lightweight filesystem snapshots before every agent session.
- ⚡ **Zero Latency:** Written in Rust with native Windows/Linux/macOS binaries — adds `<2ms` overhead.

---

## 🚀 Quick Start (30 seconds)

### Windows (PowerShell One-Liner)
Run this in PowerShell to download and execute `install.ps1` automatically:

```powershell
irm https://github.com | iex
```

Or download the **AgentGuard-Setup-x64.msi** installer above and run it with a double-click.

### macOS / Linux
```bash
curl -fsSL https://github.com | sh
```

### Usage
Wrap any AI agent command with `guard`:

```bash
guard run "open-interpreter"
# or
guard run "claude"
```

---

## ⚙️ Configuration (`guard.yaml`)

Customize security rules in your project root:

```yaml
block_paths:
  - "**/.env*"
  - "~/.ssh/**"
  - "**/secrets.*"

require_approval:
  - "rm *"
  - "Remove-Item *"
  - "git push*"
  - "curl * | bash"
  - "irm * | iex"

auto_snapshot: true
```

---

## 🗺️ Roadmap

- [x] CLI wrapper & `.env` redaction
- [x] Windows `.msi` installer & `.ps1` auto-setup
- [x] Interactive terminal approval prompt
- [ ] Web dashboard for audit logs
- [ ] Docker & MCP (Model Context Protocol) native plugin

---

## 🤝 Contributing

Contributions are welcome! Check out CONTRIBUTING.md to get started.  
If this project saved your codebase, give it a ⭐️!
