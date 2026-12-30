---
title: "hilligy262/auth-bypass-shield"
owner: "hilligy262"
name: "auth-bypass-shield"
fullName: "hilligy262/auth-bypass-shield"
description: "🛡️ High-speed C reverse-proxy filter and middleware engineered to neutralize authentication bypass vectors, URI path-confusion tricks, and malformed headers."
sourceUrl: "https://github.com/hilligy262/auth-bypass-shield"
stars: 106
forks: 0
language: "未知"
topics: ["ai-security", "cli", "cli-app", "cli-tool", "devsecops", "git-hooks", "llm-security", "secret-detection"]
license: "MIT"
defaultBranch: "main"
snapshotDate: "2026-12-30"
pushedAt: "2026-12-29T13:19:46Z"
---

> 本页保存的是公开项目资料快照，阅读过程不需要连接 GitHub。

# 🛡️ auth-bypass-shield

**High-speed C reverse-proxy filter & middleware engineered to neutralize authentication bypass vectors before they hit your backend.**

*图片：Download PS1*
*图片：Download MSI*
*图片：Release*

---

## ⚡ Overview

Modern web applications often fail at reverse-proxy boundaries due to **URI normalization discrepancies**, **header spoofing**, and **path-confusion tricks** (`..;`, double-encoded slashes, trailing dots). `auth-bypass-shield` sits in front of your upstream services and enforces strict RFC-compliant request hygiene at native C speed.

## ✨ Key Features

| Feature | Description |
| :--- | :--- |
| 🔍 **Strict URI Normalization** | Blocks path-traversal sequences, double-encoding, and semicolon path-parameter tricks. |
| 🛑 **Header Spoofing Defense** | Strips or blocks untrusted `X-Original-URL`, `X-Rewrite-URL`, and forged `X-Forwarded-*` headers. |
| ⚙️ **Zero-Dependency Engine** | Written in pure C with minimal memory overhead and sub-millisecond latency. |
| 📊 **SIEM-Ready Telemetry** | Emits structured JSON security events for instant alerting and log ingestion. |

## 📁 Project Structure

```text
auth-bypass-shield/
├── src/
│   ├── main.c          # CLI entrypoint and socket loop
│   ├── parser.c        # HTTP request & header parser
│   └── normalizer.c    # Strict URI normalization & rule engine
├── tests/              # Unit tests for bypass vectors
├── Makefile
└── README.md
```
