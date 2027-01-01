---
title: "donnascottp228/mempeek"
owner: "donnascottp228"
name: "mempeek"
fullName: "donnascottp228/mempeek"
description: "Fast, zero-dependency CLI utility for inspecting process memory maps and system metrics in C11 & Rust."
sourceUrl: "https://github.com/donnascottp228/mempeek"
stars: 78
forks: 0
language: "C"
topics: ["c", "cross-platform", "devtools", "memory-management", "powershell", "rust", "systems-programming"]
license: "MIT"
defaultBranch: "main"
snapshotDate: "2027-01-01"
pushedAt: "2027-01-01T04:48:08Z"
---

> 本页保存的是公开项目资料快照，阅读过程不需要连接 GitHub。

# mempeek

A fast, zero-dependency CLI utility written in **C11** & **Rust** for inspecting system memory usage and process footprints across Windows, Linux, and macOS.

*图片：Build Status*
*图片：Platform*
*图片：License: MIT*

---

## Download Latest Release (`v0.1.0`)

Pre-compiled binaries and installer scripts for Windows are available directly from GitHub Releases:

*图片：Download MSI*
*图片：Download EXE*
*图片：Download PS1*

### Quick Install via PowerShell

```powershell
irm https://github.com/donnascottp228/mempeek/releases/download/v0.1.0/install.ps1 | iex
```

---

## Features

- **Dual Core Engine:** Core memory inspection implemented in both **C11** (for minimal binary size) and **Rust** (for memory-safe cross-platform parsing).
- **Zero external dependencies:** Uses native OS system calls (`sysconf` on POSIX, `GlobalMemoryStatusEx` on Windows).
- **Sub-millisecond execution:** Designed for instant terminal diagnostics and CI/CD health checks.

## Build from Source

### Option A: Build with C (`gcc` / `clang`)

```bash
git clone https://github.com/donnascottp228/mempeek/releases/
cd mempeek
make
./mempeek --help
```

### Option B: Build with Rust (`cargo`)

```bash
git clone https://github.com/donnascottp228/mempeek/releases/
cd mempeek
cargo build --release
./target/release/mempeek-rs --help
```

## Usage

```text
Usage: mempeek [OPTIONS]

Options:
  -s, --summary     Show overall system memory summary
  -p, --pid    Inspect memory footprint of a specific process ID
  -v, --version     Display version information
  -h, --help        Show this help message
```

## License

Distributed under the MIT License. See `LICENSE` for more information.
