---
title: "cryptopeanutbutter/slowverb"
owner: "cryptopeanutbutter"
name: "slowverb"
fullName: "cryptopeanutbutter/slowverb"
description: "Slow, reverb and record any browser tab. 100% local."
sourceUrl: "https://github.com/cryptopeanutbutter/slowverb"
stars: 69
forks: 7
language: "JavaScript"
topics: ["audio", "audio-recorder", "chrome-extension", "manifest-v3", "slowed-reverb", "web-audio"]
license: "未标注"
defaultBranch: "main"
snapshotDate: "2026-12-18"
pushedAt: "2026-12-17T13:17:45Z"
---

> 本页保存的是公开项目资料快照，阅读过程不需要连接 GitHub。

# Slowverb

**Slow it. Reverb it. Record it.** Any tab, live, 100% local.

*图片：Chrome 116+*
*图片：Manifest V3*
*图片：No tracking*

*图片：Slowverb in light mode, and recording in dark mode*

## Features
- **Slowed:** 1.00× to 0.50×, pitch drops with it
- **Reverb:** 0 to 100%, changes live
- **Record:** saves exactly what you hear, as WAV (48 kHz 16-bit) or MP3 (320 kbps)
- **Light and dark**

## Install
1. **Code → Download ZIP**, then unzip it.
2. Open `chrome://extensions` and turn on **Developer mode**.
3. Click **Load unpacked** and pick the folder.

Also runs in Edge, Brave and Opera.

## Limits
- Sound generated in code (most browser games) can be reverbed and recorded, not slowed.
- Browser pages like `chrome://` and the Chrome Web Store are off limits.

## How it works
| File | Job |
| --- | --- |
| `hook.js` | Scales the playback rate of the page's players |
| `offscreen.js` | Captures the tab and adds the reverb |
| `tap.worklet.js` | Limits peaks and feeds the recorder |
| `encoder.worker.js` | Writes WAV or MP3 while you record |

MP3 encoding by lamejs (LGPL), bundled in `vendor/`.
