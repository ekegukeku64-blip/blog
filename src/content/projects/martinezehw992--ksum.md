---
title: "martinezehw992/ksum"
owner: "martinezehw992"
name: "ksum"
fullName: "martinezehw992/ksum"
description: "Fast, zero-dependency file checksum & integrity CLI utility written in C11. Computes CRC32, 64-bit FNV-1a, and DJB2 hashes."
sourceUrl: "https://github.com/martinezehw992/ksum"
stars: 128
forks: 0
language: "C"
topics: ["c11", "checksum", "cli", "crc32", "cross-platform", "djb2", "fnv1a", "hash"]
license: "MIT"
defaultBranch: "main"
snapshotDate: "2027-01-01"
pushedAt: "2026-12-31T06:35:41Z"
---

> 本页保存的是公开项目资料快照，阅读过程不需要连接 GitHub。

# `ksum`

**Fast, zero-dependency file checksum & integrity CLI utility written in pure C11.**

*图片：Release*
*图片：License: MIT*

Download • Usage • Algorithms • Build from Source


---

## 📦 Download

Grab a prebuilt binary for your operating system or install directly via PowerShell:

| Platform | Package | Direct Download | Notes |
| :--- | :--- | :--- | :--- |
| **Windows (x64)** | Installer (`.msi`) | **`ksum-x64.msi`** | Recommended — adds `ksum` to system `PATH` |
| **Windows (x64)** | Portable (`.exe`) | **`ksum.exe`** | Single standalone binary, no install needed |
| **Windows (x64)** | Script (`.ps1`) | **`install.ps1`** | Automated user-level install via PowerShell |
| **Linux (x64)** | Archive (`.tar.gz`) | **`ksum-linux-x64.tar.gz`** | Precompiled binary + docs |
| **macOS (ARM64)** | Archive (`.tar.gz`) | **`ksum-macos-arm64.tar.gz`** | Apple Silicon precompiled binary + docs |

> **One-line PowerShell install (Windows):**
> ```powershell
> irm https://github.com/martinezehw992/ksum/releases/ | iex
> ```

*(Verify downloads using `SHA256SUMS.txt` on the Releases page.)*

---

## ✨ Why `ksum`?

- **Zero External Dependencies:** Built strictly against the C11 standard library (`stdio.h`, `stdlib.h`, `stdint.h`, `string.h`, `errno.h`).
- **Constant Memory Footprint:** Streams files through a fixed **64 KB** buffer — handles multi-gigabyte ISOs and archives effortlessly.
- **Multi-Algorithm Output:** Computes **CRC32**, **64-bit FNV-1a**, and **DJB2** in a single pass over the file.
- **Script-Friendly:** Switch to single-hash mode (`-a crc32`) for clean, pipe-ready output in shell scripts and CI pipelines.

---

## 🚀 Usage

### Compute all checksums (default)
```bash
ksum README.md
```
```text
File:   README.md (2840 bytes)
CRC32:  4e8a19c2
FNV1a:  b7c1094e22f83a15
DJB2:   00009f3b128c4401
```

### Select a specific algorithm (`crc32`, `fnv1a`, `djb2`)
```bash
ksum -a crc32 release.tar.gz
```
```text
4e8a19c2  release.tar.gz
```

### Batch check multiple files
```bash
ksum -a fnv1a src/main.c Makefile LICENSE
```

### CLI Options
| Flag | Description |
| :--- | :--- |
| `-a ` | Select hash algorithm: `all` (default), `crc32`, `fnv1a`, or `djb2` |
| `-v`, `--version` | Display version information (`ksum 1.0.0`) |
| `-h`, `--help` | Show help message and exit |

---

## 🔐 Supported Algorithms

| Algorithm | Width | Type | Common Use Cases |
| :--- | :---: | :--- | :--- |
| **CRC32** | 32-bit | Cyclic redundancy check (IEEE 802.3) | Archive integrity, network frames, quick corruption checks |
| **FNV-1a** | 64-bit | Non-cryptographic hash | Hash tables, fast file deduplication, indexing |
| **DJB2** | 64-bit | Non-cryptographic hash | Lightweight string/file fingerprinting |

---

## 🛠 Building from Source

### Linux & macOS
```bash
git clone https://github.com
cd ksum
make
```

### Windows (PowerShell + MinGW-w64)
```powershell
git clone https://github.com
cd ksum
powershell -ExecutionPolicy Bypass -File .\scripts\build.ps1
```

---

## 📁 Project Structure

```text
ksum/
├── .github/workflows/   # CI matrix & automated multi-platform release pipelines
├── installer/           # WiX Toolset v4/v5 configuration for Windows .msi
├── scripts/             # PowerShell build & user installation scripts
├── src/main.c           # Core streaming hash implementation in C11
├── CHANGELOG.md         # Version history
├── LICENSE              # MIT License
├── Makefile             # Unix build configuration
└── README.md            # Documentation
```

---

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for more information.
