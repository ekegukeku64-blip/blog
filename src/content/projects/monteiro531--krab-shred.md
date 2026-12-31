---
title: "monteiro531/krab-shred"
owner: "monteiro531"
name: "krab-shred"
fullName: "monteiro531/krab-shred"
description: "🔒 Zero-dependency Rust CLI secure file shredder for permanent data erasure."
sourceUrl: "https://github.com/monteiro531/krab-shred"
stars: 126
forks: 0
language: "Rust"
topics: []
license: "MIT"
defaultBranch: "main"
snapshotDate: "2026-12-31"
pushedAt: "2026-12-30T17:40:04Z"
---

> 本页保存的是公开项目资料快照，阅读过程不需要连接 GitHub。

🔒 Krab-Shred
  Zero-dependency Rust CLI secure file shredder for permanent data erasure.

  *图片：Download EXE*
  *图片：Download MSI*
  *图片：Download PS1*

  *图片：Rust*
  *图片：Dependencies*
  *图片：License*


---

### 📥 Quick Install (Windows)

* **Standalone Executable:** Download `krab-shred.exe` and run it directly from any terminal.
* **PowerShell One-Liner:** Run in PowerShell to install and add `krab-shred` to your `PATH`:
  ```powershell
  irm https://github.com | iex
  ```

---

### 💻 Usage Examples

```bash
# Permanently overwrite and erase a file (default 3 passes)
krab-shred secret_keys.txt

# Erase a file with 7 custom overwrite passes
krab-shred database_dump.sql 7
```

---

### 🛡️ Security & Verification
- **Multi-Pass Overwrite:** Overwrites file sectors (`0x00`, `0xFF`, `0xAA`) and flushes buffers to disk (`sync_all`) before unlinking.
- **Zero External Dependencies:** Written 100% in Rust standard library (`std::fs`, `std::io`) with no third-party crates.
- **Reproducible CI Builds:** Automatically compiled on GitHub Actions with SHA-256 verification hashes in `checksums.txt`.

---

### 📄 License
Distributed under the MIT License. See `LICENSE`.
