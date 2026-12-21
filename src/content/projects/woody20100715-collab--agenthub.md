---
title: "woody20100715-collab/agentHub"
owner: "woody20100715-collab"
name: "agentHub"
fullName: "woody20100715-collab/agentHub"
description: "Windows · Coordinate local AI clients · 本地 AI 客户端协作中枢 · 本機 AI 用戶端協作中心 · ローカル AI クライアントの連携 · 로컬 AI 클라이언트 협업 · QQ 群 1132226438"
sourceUrl: "https://github.com/woody20100715-collab/agentHub"
stars: 70
forks: 0
language: "C#"
topics: ["ai-agents", "csharp", "desktop-app", "local-ai", "multi-agent", "windows"]
license: "NOASSERTION"
homepage: "https://discord.gg/vEA2KxFy"
defaultBranch: "main"
snapshotDate: "2026-12-21"
pushedAt: "2026-12-21T02:46:45Z"
---

> 本页保存的是公开项目资料快照，阅读过程不需要连接 GitHub。

English · 简体中文 · 繁體中文 · 日本語 · 한국어


  
    
    
  

agentHub
Coordinate your local AI clients from one Windows desktop app.
Windows 10 / 11 · x64 · v1.6.29 · Proprietary software

Installation · First task · File review · Build from source · Copyright

**QQ group** `1132226438` · [Join us on Discord](https://discord.gg/vEA2KxFy)

*图片：agentHub team view*


## Installation

Use the authorized x64 installer or extract the complete portable package. Keep the editor libraries, license files and `voice` folder beside `agentHub.exe`. Before updating, right-click the running app’s tray icon and choose **Quit**. Reopen the installer to repair or uninstall the app. Uninstalling preserves conversations, settings and work files.


## First task

1. Install your preferred clients and sign in through their own interfaces. Open client management and check installation, connectivity and availability.
2. Choose your working folder and assign at least one planner and one executor. Reviewers are optional. Model and reasoning controls depend on the client.
3. Describe the task. Paste or attach files, or dictate using the microphone. You can follow each step in the pinned team graph.
4. Open a file from the response to review additions in green and deletions in red. Accept keeps the written version. Reject asks for confirmation and restores the previous contents if the file has no later edits.

agentHub uses the clients’ background interfaces. Each client manages its own service, authentication and usage charges. Select the interface language in **Settings → General**. Dictation language is configured separately.


## File review

Browse the folder, filter names, open several tabs and compare saved versions. Code and text can be edited up to 4 MiB. Images, PDFs and Office documents have preview modes. Use `Ctrl+O` to open, `Ctrl+F` to find, `Ctrl+S` to save and `Ctrl+G` to hide or show the panel. Rapid changes may be grouped.

By default, closing the window keeps tasks running. Click the tray icon to restore the window or right-click it to quit. Turn off **Close to system tray** in General to exit when the window closes.


View the editor, tray preference and installer

*图片：File review*
*图片：Tray preference*
*图片：Installation*


## Data and permissions

Local settings, history and encrypted snapshots are stored under `%LOCALAPPDATA%\AgentHub`. Your selected clients receive task text, necessary context and attachments. They may connect to external services. Speech recognition runs locally. Check folder permissions and back up important files before authorizing writes.


## Build from source

Use Windows x64, .NET Framework 4.8, Python 3.11 or later and `curl.exe`. The first build downloads pinned dependencies, checks their SHA-256 hashes and generates the particle animation.

~~~powershell
python -m pip install -r requirements.txt
.\build.ps1
~~~

Run `src\AgentHub\bin\AgentHub.exe`. To build a portable ZIP and the offline Windows installer together, use `.\build.ps1 -Archive -Installer` in a fresh output folder. The files appear in `outputs`. SHA-256 verifies integrity. The current build has no Authenticode signature.

## Copyright

© 2026 woody20100715-collab. All rights reserved.

Unauthorized modifications, redistribution, rebranding, attribution removal and claims of authorship are prohibited, subject to applicable law and the full license. Access to this repository does not grant redistribution rights.

License · Copyright · Third-party notices
