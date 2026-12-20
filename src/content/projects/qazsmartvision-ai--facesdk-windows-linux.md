---
title: "QazSmartVision-AI/FaceSDK-Windows-Linux"
owner: "QazSmartVision-AI"
name: "FaceSDK-Windows-Linux"
fullName: "QazSmartVision-AI/FaceSDK-Windows-Linux"
description: "Face recognition SDK(CPU/GPU) for Windows and Linux with sample applications in C/C++, C# (.NET), and Web API. Top-ranked in NIST FRTE. Fully offline and on-premises."
sourceUrl: "https://github.com/QazSmartVision-AI/FaceSDK-Windows-Linux"
stars: 248
forks: 241
language: "未知"
topics: ["biometrics", "cpp", "csharp", "deepfake-detection", "dotnet", "face-anti-spoofing", "face-attribute-analysis", "face-detection"]
license: "未标注"
homepage: "https://qazsmartvision.com/face-sdk"
defaultBranch: "main"
snapshotDate: "2026-12-20"
pushedAt: "2026-12-18T13:12:52Z"
---

> 本页保存的是公开项目资料快照，阅读过程不需要连接 GitHub。

# Face SDK — Windows & Linux

**Face detection, passive liveness and face recognition for Windows and Linux.**
Run deepfake detection, face quality checks and attribute analysis locally on a CPU or NVIDIA GPU.

*图片：Windows x64*
*图片：Linux x86-64*
*图片：SDK 1.0.0*
*图片：API 1*

Downloads and guides · Getting started · Windows · Linux


Each package includes a C API for C/C++, a Python wrapper, an HTTP service and browser demos. The SDK detects facial landmarks, extracts and compares recognition templates, and estimates age, gender and appearance attributes.

## Downloads and guides

Choose **CPU** for inference without a dedicated GPU. Choose **GPU** for a supported NVIDIA GPU with a compatible driver. Check the platform guide for runtime requirements before downloading.

| Platform | Inference | Setup and API guide | Download |
|---|---|---|---|
| Windows | CPU | Windows CPU guide | [FaceSDK-Windows-CPU-1.0.0.zip](https://pub-184dbbb947d04a9b96276b235bfe193c.r2.dev/FaceSDK-Windows-CPU-1.0.0.zip) |
| Windows | GPU | Windows GPU guide | [FaceSDK-Windows-GPU-1.0.0.zip](https://pub-184dbbb947d04a9b96276b235bfe193c.r2.dev/FaceSDK-Windows-GPU-1.0.0.zip) |
| Linux | CPU | Linux CPU guide | [FaceSDK-Linux-CPU-1.0.0.zip](https://pub-184dbbb947d04a9b96276b235bfe193c.r2.dev/FaceSDK-Linux-CPU-1.0.0.zip) |
| Linux | GPU | Linux GPU guide | [FaceSDK-Linux-GPU-1.0.0.zip](https://pub-184dbbb947d04a9b96276b235bfe193c.r2.dev/FaceSDK-Linux-GPU-1.0.0.zip) |

**Switching between CPU and GPU?** The two editions use different recognition models. Re-enroll faces from the original images before comparing templates in the new edition.

## Getting started

1. Extract the complete ZIP into a new folder. Keep the binaries, models and examples from the same release together.
2. Open a terminal in the extracted folder and run the runtime installer for your platform.
3. Follow **License activation** in the matching guide, then run the self-test below.

### Windows

Run in 64-bit PowerShell.

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\install_runtime.ps1
```

After activation, run the self-test.

```powershell
.\bin\qsv_demo.exe --self-test
```

### Linux

```bash
bash install_runtime.sh
```

After activation, run the self-test.

```bash
./bin/qsv_demo --self-test
```
