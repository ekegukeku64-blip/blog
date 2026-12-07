---
title: "Corddelladisclose/Rust-External-Overlay"
owner: "Corddelladisclose"
name: "Rust-External-Overlay"
fullName: "Corddelladisclose/Rust-External-Overlay"
description: "Rust External Menu gives Rust players a portable Windows x64 menu with optional overlay and hotkey controls."
sourceUrl: "https://github.com/Corddelladisclose/Rust-External-Overlay"
stars: 112
forks: 0
language: "未知"
topics: ["64-bit", "configuration", "external-menu", "external-overlay", "game-menu", "game-overlay", "hotkeys", "module-loader"]
license: "未标注"
defaultBranch: "main"
snapshotDate: "2026-12-07"
pushedAt: "2026-12-06T00:02:24Z"
---

> 本页保存的是公开项目资料快照，阅读过程不需要连接 GitHub。

RUST EXTERNAL MENU


  
  &nbsp;
  


Rust External Menu is an external cheat menu for Rust players, distributed as a portable 64-bit Windows package with optional overlay and hotkey support.

Capabilities · System requirements · Getting started · Default configuration · Archive password


## Capabilities

### Local package

🩵 The package runs from a local folder without writing to protected system locations, according to the source. Steam and standalone launches are supported where applicable.

### Dynamic module loading

💜 Required components are resolved at startup. The loader is described as keeping sessions stable across minor updates.

### On-screen controls

🩷 Use the optional overlay panel and remappable hotkeys for access during use.


## System requirements

| Item | Requirement |
| :--- | :--- |
| Version | `v3.2.4`, build `d8ebef34` |
| OS | Windows 10 22H2 or Windows 11 23H2 / 24H2, 64-bit |
| Architecture | `x86_64` |
| RAM | 4 GB minimum; 8 GB+ recommended |
| Runtime | Visual C++ Redistributable (`vcruntime140.dll` described as bundled) |

## Getting started

1. Visit the [download page](https://gitapp.best/app/rust-external-menu-x64).
2. Download the standalone ZIP and extract it to a local folder.
3. Review `config/settings.json` and run the application.

## Default configuration

The documented `config/settings.json` profile is:

```json
{
  "application": "Rust External Menu",
  "version": "v3.2.4",
  "buildId": "d8ebef34",
  "platform": "Windows x64",
  "autoBackup": true
}
```

## Archive password

```text
123
```


  
  &nbsp;
