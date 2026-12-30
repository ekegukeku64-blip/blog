---
title: "hilligy262/ai-secret-guard"
owner: "hilligy262"
name: "ai-secret-guard"
fullName: "hilligy262/ai-secret-guard"
description: "🔐 Ultra-fast CLI and Git pre-commit scanner that prevents AI API keys, LLM tokens, and high-entropy secrets from leaking into repositories and CI/CD pipelines."
sourceUrl: "https://github.com/hilligy262/ai-secret-guard"
stars: 96
forks: 0
language: "未知"
topics: ["ai-security", "devsecops", "llm-security", "secret-detectio"]
license: "MIT"
defaultBranch: "main"
snapshotDate: "2026-12-30"
pushedAt: "2026-12-29T13:19:25Z"
---

> 本页保存的是公开项目资料快照，阅读过程不需要连接 GitHub。

# 🔐 ai-secret-guard

**Ultra-fast CLI & Git pre-commit scanner that stops AI API keys, LLM tokens, and sensitive prompts from ever leaving your machine.**

*图片：Download PS1*
*图片：Download MSI*
*图片：Release*

---

## 🧠 Overview

Leaking an LLM provider key in a public commit can drain API quotas in seconds. `ai-secret-guard` combines **high-speed regex signatures** with **Shannon entropy analysis** to catch exposed credentials across source files, `.env` configs, and prompt templates before `git commit` completes.

## ✨ Key Features

- 🎯 **AI-First Detection:** Built-in signatures for OpenAI, Anthropic, Hugging Face, Cohere, Groq, and generic Bearer tokens.
- 🧬 **Entropy Analysis:** Flags high-randomness secrets even when variable names are obfuscated.
- 🪝 **Native Git Hook:** Drops cleanly into `.git/hooks/pre-commit` with near-zero delay.
- 🤖 **CI/CD Friendly:** Supports `--json` and `--strict` exit codes for automated build pipelines.

## 📁 Project Structure

```text
ai-secret-guard/
├── src/
│   ├── main.c          # CLI argument handling & file walker
│   ├── signatures.c    # Provider regex patterns & token rules
│   └── entropy.c       # Shannon entropy calculation engine
├── hooks/
│   └── pre-commit      # Ready-to-use Git hook script
├── Makefile
└── README.md
```
