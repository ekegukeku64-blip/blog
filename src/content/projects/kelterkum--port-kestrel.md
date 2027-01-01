---
title: "kelterkum/port-kestrel"
owner: "kelterkum"
name: "port-kestrel"
fullName: "kelterkum/port-kestrel"
description: "⚡ Fast, cross-platform CLI to inspect and kill processes hogging local ports."
sourceUrl: "https://github.com/kelterkum/port-kestrel"
stars: 150
forks: 0
language: "Go"
topics: ["developer-tools", "golang", "networking", "ports", "portscan", "portscanner", "portswigger"]
license: "MIT"
defaultBranch: "main"
snapshotDate: "2027-01-01"
pushedAt: "2026-12-31T19:30:55Z"
---

> 本页保存的是公开项目资料快照，阅读过程不需要连接 GitHub。

# 🦅 port-kestrel

*图片：License: MIT*
*图片：PRs Welcome*

**Stop fighting `EADDRINUSE`. Inspect and free local ports in one command.**  
`port-kestrel` is a zero-dependency cross-platform CLI written in Go that shows what's hogging a port and lets you terminate it cleanly without memorizing `netstat` or `lsof` flags.

---

## ⬇️ Download for Windows

*图片：Download MSI*
*图片：Download EXE*
*图片：Download PS1*

---

## 🚀 Quick Start

### Check who is using port `3000`
```bash
port-kestrel 3000
```
```text
🦅 Port 3000 is in use:
   PID:     18420
   Process: node.exe
```

### Kill the process on port `3000`
```bash
port-kestrel kill 3000
```
```text
✔ Killed node.exe (PID 18420) — Port 3000 is now free! ✨
```

---

## 🛠️ Roadmap & Contributing

Check out `good first issue` to contribute:

- [x] Inspect single port (`port-kestrel `)
- [x] Kill process by port (`port-kestrel kill `)
- [ ] List all active dev ports (`port-kestrel list`)
- [ ] Interactive TUI port selector

---

## 📄 License

MIT © code-kestrel
