---
title: "Root0ne/gguf-radar"
owner: "Root0ne"
name: "gguf-radar"
fullName: "Root0ne/gguf-radar"
description: "Checks LLM model files for hidden malware and poisoned chat templates without running them, and builds clean copies of GGUF files."
sourceUrl: "https://github.com/Root0ne/gguf-radar"
stars: 295
forks: 26
language: "Python"
topics: ["cdr", "chat-template", "gguf", "huggingface", "llm-security", "malware-analysis", "safetensors", "supply-chain-security"]
license: "MIT"
homepage: "https://malspark.com/blog/malicious-gguf-models-hugging-face/"
defaultBranch: "main"
snapshotDate: "2026-11-29"
pushedAt: "2026-11-28T21:01:32Z"
---

> 本页保存的是公开项目资料快照，阅读过程不需要连接 GitHub。

# GGUF Radar

GGUF Radar checks LLM model files for hidden malware and poisoned chat templates. It never runs the model or its template. If it finds something in a GGUF file, it can also build a clean copy of that file with the same model weights.

It works on GGUF files on your disk and on models hosted on Hugging Face. For Hugging Face models it downloads only the small parts it needs, so a scan takes seconds even for very large models. It also checks the chat templates of Safetensors and PyTorch models.

## Why this matters

A GGUF file holds the model weights and a chat template, which is a small program that formats every conversation before the model reads it. Attackers have used both. They hide programs after the end of the weights, where model loaders never look, and they change the chat template so that the model tells the user to run a command or tells a coding agent to download a script. These attacks are described in [this research post](https://malspark.com/blog/malicious-gguf-models-hugging-face/).

## Install

GGUF Radar needs Python 3.10 or newer.

```bash
pip install git+https://github.com/Root0ne/gguf-radar
```

## Quick start

Check a file on your disk:

```bash
gguf-radar scan ./model.gguf
```

Check a model on Hugging Face:

```bash
gguf-radar scan Qwen/Qwen2.5-0.5B-Instruct-GGUF
```

Build a clean copy of a file:

```bash
gguf-radar sanitize suspicious.gguf -o clean.gguf
```

Compare the chat template of a GGUF file with the template of the original model:

```bash
gguf-radar compare-template ./model.gguf --base Qwen/Qwen2.5-0.5B-Instruct
```

## Results

Every scan ends with one of four verdicts.

| Verdict | What it means |
| --- | --- |
| `CLEAN` | Nothing suspicious was found. |
| `SUSPICIOUS` | Something unusual was found. A person should look at it. |
| `MALICIOUS` | The file shows a pattern used in real attacks. Do not use it. |
| `ERROR` | The file or the repository could not be read. |

The command exits with code `0` for `CLEAN`, `2` for `SUSPICIOUS` or `MALICIOUS`, and `1` for `ERROR`, so it can stop a CI pipeline.

## Documentation

- Getting started
- Scanning files and Hugging Face models
- Building a clean copy
- Comparing a chat template with the original model
- Understanding the results
- How the checks work
- Using GGUF Radar in CI and in Python
- Limitations

The YARA rules for the attacks in the research post are in `rules/`.

## Contributing and security

Bug reports, missed detections and false alarms are welcome as issues. Please read `CONTRIBUTING.md` before you open a pull request. If you find a security problem in GGUF Radar itself, please report it privately as described in `SECURITY.md`.

## License

The code is released under the MIT License. The logo, the documentation and the YARA rules are released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), as described in `LICENSE-ASSETS`. Both licenses only ask that you keep the credit to @Root0ne.
