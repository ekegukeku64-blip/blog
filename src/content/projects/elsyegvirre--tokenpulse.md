---
title: "elsyegvirre/TokenPulse"
owner: "elsyegvirre"
name: "TokenPulse"
fullName: "elsyegvirre/TokenPulse"
description: "System tray kill-switch & real-time cost tracker for AI APIs and local agents. Stop runaway scripts from draining your wallet."
sourceUrl: "https://github.com/elsyegvirre/TokenPulse"
stars: 198
forks: 0
language: "未知"
topics: ["ai-agents", "anthropic", "cli", "cli-tool", "cost-tracking", "developer-tools", "openai", "openai-api"]
license: "MIT"
defaultBranch: "main"
snapshotDate: "2026-12-30"
pushedAt: "2026-12-29T12:17:46Z"
---

> 本页保存的是公开项目资料快照，阅读过程不需要连接 GitHub。

# 💸 TokenPulse

**Real-time AI spend tracker & budget kill-switch in your system tray.**  
Monitor token usage across OpenAI, Anthropic, OpenRouter, and local Ollama models — and automatically freeze runaway AI agents before they drain your balance.

*图片：Release*

### 📥 Direct Downloads (Windows)

*图片：Download MSI Installer*
*图片：Download PS1 Script*

---

## 🎥 Demo

*(Insert a 5-second GIF: live dollar counter ticking in the Windows system tray, followed by a budget alert freezing a looping script)*

---

## ✨ Why TokenPulse?

Autonomous coding agents can burn \$50 in 10 minutes if stuck in an infinite loop. **TokenPulse** acts as a local proxy and dashboard on your machine:

- 📊 **Live Tray Counter:** Always see today's exact AI spend right next to your system clock.
- 🛑 **Hard Budget Kill-Switch:** Automatically blocks outbound API requests once your hourly or daily dollar cap is reached.
- 🔌 **Zero-Code Proxy:** Works with Cursor, Claude Code, Open Interpreter, LangChain, and custom scripts via `localhost:4040`.
- 🦙 **Local Model Telemetry:** Tracks tokens/sec and GPU wattage for local Ollama & llama.cpp runs.

---

## 🚀 Quick Start

### Windows (PowerShell One-Liner)
```powershell
irm https://github.com | iex
```

Or download **TokenPulse-Setup-x64.msi** above.

### Connect Your Tools
Point any OpenAI-compatible tool to TokenPulse's local proxy:
```bash
export OPENAI_BASE_URL="http://localhost:4040/v1"
```

---

## 🤝 Contributing

Saved money thanks to **TokenPulse**? Drop a ⭐️ and share your feedback in Issues!
