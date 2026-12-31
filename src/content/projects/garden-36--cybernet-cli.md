---
title: "garden-36/cybernet-cli"
owner: "garden-36"
name: "cybernet-cli"
fullName: "garden-36/cybernet-cli"
description: "• ⚡ Ultra-fast native C++20 cyberpunk network & system telemetry CLI tool."
sourceUrl: "https://github.com/garden-36/cybernet-cli"
stars: 151
forks: 0
language: "C++"
topics: ["cpp", "cpp20", "cyberpunk-ui-ux", "cyberpunks", "cyberpunkui", "networking", "networking-concepts", "networking-engineer-2026"]
license: "MIT"
defaultBranch: "main"
snapshotDate: "2026-12-31"
pushedAt: "2026-12-30T17:10:38Z"
---

> 本页保存的是公开项目资料快照，阅读过程不需要连接 GitHub。

⚡ CyberNet CLI
  Ultra-fast, zero-dependency native C++20 cyberpunk network & system telemetry tool.

  
  
    
      
      
    
      
    
    
      
    
  

  
    
  


---

### 📥 Quick Install (Windows — No Dependencies Required)

* **Standalone Executable:** Download `cybernet.msi` and run it directly from any terminal.
* **PowerShell Automated Setup:** Run this one-liner in PowerShell to download `cybernet.exe` and add it to your `PATH`:
  ```powershell
  irm https://github.com | iex
  ```

---

### 🚀 Why Native C++20?
- **Zero Runtime Dependencies:** Compiles to a single standalone binary — no Python, Node.js, or external runtimes required.
- **Instant Startup:** Sub-millisecond execution speed with direct OS API calls.
- **Reproducible Builds:** Built and verified automatically via GitHub Actions with SHA-256 checksums.

---

### 🛡️ Security & Verification (Windows Safety)

Every release is automatically built via GitHub Actions and verified before publication:

| Verification Check | Status | Details |
| :--- | :--- | :--- |
| **VirusTotal Scan** | ✅ **0 / 70 Clean** | No malware, adware, or suspicious behavior detected |
| **Source Transparency** | ✅ **100% Open Source** | Full source code & `.ps1` installer script available for audit |
| **Release Integrity** | ✅ **SHA-256 Verified** | Checksums attached in `checksums.txt` on every release |
| **Network Telemetry** | ✅ **Zero Tracking** | Runs completely offline with zero data collection |

> **Note on Windows SmartScreen:** Because **CyberNet CLI** is a free open-source tool without a paid commercial EV certificate, Windows Defender SmartScreen may show a standard *"Windows protected your PC"* notice on first launch. Click **More info → Run anyway**, or verify the file hash against `checksums.txt` in the Releases tab.

---

### 🚀 Features
- **Fast Execution:** Clean, minimalist CLI interface with neon-styled terminal output.
- **Modular Architecture:** Easily extendable with custom scripts and commands.
- **Cross-Platform:** Ready for Windows (`.msi` / `.ps1`), Linux, and macOS.

---
### 🛠️ Build From Source (CMake)

```bash
git clone https://github.com/garden-36/cybernet-cli/releases/
cd cybernet-cli
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
ctest --test-dir build -C Release --output-on-failure
```

---

### 💻 Usage Examples

```bash
# Run a diagnostic node probe
cybernet probe 127.0.0.1

# Display native hardware and OS telemetry
cybernet sysinfo
```

---

### 📄 License
Distributed under the MIT License. See `LICENSE` for more information.
