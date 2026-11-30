---
title: "chunkbuffer/gemma-3-local-ai-win64"
owner: "chunkbuffer"
name: "gemma-3-local-ai-win64"
fullName: "chunkbuffer/gemma-3-local-ai-win64"
description: "Gemma 3 — Standalone Windows 10/11 (x64) local CUDA 12.8 / FP8 / GGUF inference runner and portable WebUI workspace (v3.6.3)."
sourceUrl: "https://github.com/chunkbuffer/gemma-3-local-ai-win64"
stars: 764
forks: 1
language: "Python"
topics: ["comfyui", "cuda", "gemma", "gemma-3", "gemma-3-2026", "gemma-3-installer", "gemma-3-local-ai", "gemma-3-local-ai-win64"]
license: "MIT"
defaultBranch: "main"
snapshotDate: "2026-11-30"
pushedAt: "2026-11-30T02:41:36Z"
---

> 本页保存的是公开项目资料快照，阅读过程不需要连接 GitHub。

# Gemma 3 (v3.6.3)

**Gemma 3 — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

*图片：Gemma 3 Screenshot*

*图片：Gemma 3 Setup Banner*

### **Open Gemma 3 Setup & Download Portal (v3.6.3 Windows x64)**


---

## About Gemma 3

**Gemma 3** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **Gemma 3** with zero dependency conflicts.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.

## Interface & In-Game Preview

*图片：Gemma 3 Preview*

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | Gemma 3 |
| **Release Version** | `v3.6.3` (Stable x64 Build `1230ab73`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | **Open Gemma 3 Release Page (v3.6.3)** |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click **Open Gemma 3 Setup & Download Portal (v3.6.3)** at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "Gemma 3",
  "version": "v3.6.3",
  "buildId": "1230ab73",
  "cudaBackend": "cuda-12.8-x64",
  "quantization": "GGUF_Q4_K_M / FP8",
  "attention": "sageattention_triton",
  "server": {
    "host": "127.0.0.1",
    "port": 7860,
    "openBrowser": true
  }
}
```

## Repository Structure

```text
gemma-3-local-ai-win64/
├── README.md
├── LICENSE
├── media/interface.svg
├── docs/DOWNLOAD.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`Gemma 3` · `gemma 3 local ai win64` · `gemma 3 windows 11` · `gemma 3 x64` · `gemma 3 2026` · `gemma 3` · `gemma 3 windows` · `gemma 3 portable` · `gemma 3 installer` · `gemma 3 local ai` · `gemma` · `gemma 3 setup` · `gemma pro` · `comfyui` · `cuda` · `descargar gemma 3 portable windows 11` · `gemma 3 x64 instalador offline` · `baixar gemma 3 portable x64` · `gemma 3 windows 10 11` · `gemma 3 portable deutsch` · `gemma 3 windows 11 x64` · `telecharger gemma 3 portable x64`
