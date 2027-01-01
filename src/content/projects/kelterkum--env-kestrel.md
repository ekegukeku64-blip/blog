---
title: "kelterkum/env-kestrel"
owner: "kelterkum"
name: "env-kestrel"
fullName: "kelterkum/env-kestrel"
description: "⚡ Zero-dependency CLI tool to validate .env files against .env.example before your build breaks."
sourceUrl: "https://github.com/kelterkum/env-kestrel"
stars: 152
forks: 0
language: "Go"
topics: ["automation", "automation-framework", "automation-highway", "automation-testing", "automation-tools", "developer-tools", "developer-tools-ai-agent", "developer-tools-ai-agents"]
license: "MIT"
defaultBranch: "main"
snapshotDate: "2027-01-01"
pushedAt: "2026-12-31T19:15:36Z"
---

> 本页保存的是公开项目资料快照，阅读过程不需要连接 GitHub。

# 🦅 env-kestrel

*图片：License: MIT*
*图片：PRs Welcome*

**Catch missing environment variables before production does.**  
`env-kestrel` is a fast, zero-dependency CLI tool written in Go that validates your `.env` against `.env.example` in CI/CD pipelines and local environments.

---

## ⬇️ Download for Windows

*图片：Download MSI*
*图片：Download EXE*
*图片：Download PS1*

---

## 🚀 Quick Start

### Option 1: One-line PowerShell Install (Windows)
```powershell
irm https://github.com/kelterkum/env-kestrel/releases/download/v1.0.0/install.ps1 | iex
```

### Option 2: Install via Go
```bash
go install github.com
```

### Run Check
```bash
env-kestrel check
```

### Example Output
```text
🦅 env-kestrel v1.0.0 — Scanning environment...

✔ DATABASE_URL       (present)
✔ STRIPE_PUBLIC_KEY  (present)
✖ AWS_SECRET_KEY     (missing in .env, defined in .env.example)

Result: 1 missing variable(s) found. Build aborted.
```

---

## 🛠️ Roadmap & Contributing

We love first-time contributors! Check out issues labeled `good first issue` to get started.

- [x] Basic `.env` vs `.env.example` diffing
- [ ] Type validation (`number`, `boolean`, `url`) via inline comments
- [ ] Pre-commit Git hook generator (`env-kestrel init-hook`)
- [ ] GitHub Action wrapper

---

## 📄 License

MIT © code-kestrel
