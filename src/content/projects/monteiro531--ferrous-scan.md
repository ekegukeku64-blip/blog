---
title: "monteiro531/ferrous-scan"
owner: "monteiro531"
name: "ferrous-scan"
fullName: "monteiro531/ferrous-scan"
description: "🦀 Blazingly fast, zero-dependency concurrent TCP port & latency scanner written in Rust."
sourceUrl: "https://github.com/monteiro531/ferrous-scan"
stars: 147
forks: 0
language: "Rust"
topics: ["networking", "port-scanner", "rust", "security"]
license: "MIT"
defaultBranch: "main"
snapshotDate: "2026-12-31"
pushedAt: "2026-12-30T17:35:57Z"
---

> 本页保存的是公开项目资料快照，阅读过程不需要连接 GitHub。

🦀 Ferrous-Scan
  Blazingly fast, zero-dependency concurrent TCP port & latency scanner written in Rust.

  *图片：Download EXE*
  *图片：Download MSI*
  *图片：Download PS1*

  *图片：Rust*
  *图片：Dependencies*
  *图片：License*


---

### 📥 Quick Install (Windows)

* **Standalone Executable:** Download `ferrous-scan.exe` and run it directly in any terminal.
* **PowerShell One-Liner:** Run in PowerShell to install and register `ferrous-scan` in your `PATH`:
  ```powershell
  irm  https://github.com/monteiro531/ferrous-scan/releases/ | iex
  ```

---

### 💻 Usage Examples

```bash
# Scan common service ports concurrently
ferrous-scan 127.0.0.1

# Probe a specific TCP port
ferrous-scan example.com 443
```

---

### 🛡️ Security & Verification
- **Zero External Crates:** Built 100% on Rust's standard library (`std::net` & `std::thread`) — zero supply-chain risk.
- **Reproducible Builds:** Compiled directly on GitHub Actions with SHA-256 hashes published in `checksums.txt`.

---

### 📄 License
Distributed under the MIT License. See `LICENSE`.
