---
title: "garden-36/cybervault-cli"
owner: "garden-36"
name: "cybervault-cli"
fullName: "garden-36/cybervault-cli"
description: "🔐 Zero-knowledge cyberpunk CLI password generator & encrypted vault for developers."
sourceUrl: "https://github.com/garden-36/cybervault-cli"
stars: 145
forks: 0
language: "Python"
topics: ["cyberpunk", "password-generator", "password-generator-javascript", "password-generator-py", "password-generator-python", "password-generator-web", "security", "security-tools"]
license: "MIT"
defaultBranch: "main"
snapshotDate: "2026-12-31"
pushedAt: "2026-12-30T14:57:17Z"
---

> 本页保存的是公开项目资料快照，阅读过程不需要连接 GitHub。

🔐 CyberVault CLI
  A zero-knowledge, cyberpunk-styled CLI password generator and SHA-256 hash verifier for developers.

  
  
    
      
    
    
      
    
  

  
    
  


---

### 📥 Quick Install (Windows)

* **MSI Installer:** Download `CyberVault-Setup.msi` and run the setup wizard.
* **PowerShell Script (`.ps1`):** Download `install.ps1` directly or run this one-liner in PowerShell:
  ```powershell
  irm https://github.com | iex
  ```

---

### 🚀 Features
- **Cryptographic Keygen:** Uses Python's `secrets` module to generate high-entropy keys offline.
- **Instant SHA-256 Fingerprints:** Compute cryptographic hashes directly from your terminal.
- **Zero Telemetry:** 100% local execution with no external network requests.

---

### 🛠️ Manual Installation (From Source)

```bash
git clone https://github.com/garden-36/cybervault-cli/releases/
cd cybervault-cli
pip install -r requirements.txt
python src/main.py keygen
```

---

### 💻 Usage Examples

```bash
# Generate a 24-character cryptographic key
cybervault keygen

# Generate a custom 32-character key
cybervault keygen --length 32

# Compute SHA-256 hash of a string
cybervault hash "my-secret-payload"
```

---

### 📄 License
Distributed under the MIT License. See `LICENSE` for more information.
