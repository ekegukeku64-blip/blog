---
title: "Misakago/langcore-live2d-studio"
owner: "Misakago"
name: "langcore-live2d-studio"
fullName: "Misakago/langcore-live2d-studio"
description: "Zero-SDK WebGL2 Live2D Studio for LangCore (47-part Nano Banana 3 rig, Physics3, local ARKit 52 privacy face tracking, 5-language desktop & mobile UI + Agent Skill)"
sourceUrl: "https://github.com/Misakago/langcore-live2d-studio"
stars: 1221
forks: 121
language: "TypeScript"
topics: ["2d-animation", "agent-skills", "ai-agent", "anime", "arkit", "avatar", "cloudflare-workers", "face-tracking"]
license: "AGPL-3.0"
homepage: "https://langcore-live2d-studio.togetherconsider.workers.dev"
defaultBranch: "main"
snapshotDate: "2026-12-10"
pushedAt: "2026-12-10T13:57:27Z"
---

> 本页保存的是公开项目资料快照，阅读过程不需要连接 GitHub。

English ·
  简体中文 ·
  日本語 ·
  한국어


# LangCore Live2D Studio


  
    
  


**1 Character Sheet → 47-Part Live2D Rig with Nano Banana 3 🍌 · Zero-SDK WebGL2 · Local ARKit 52 Face Tracking**


  
  
  
  
  
  
  
  
  
  
  
  
  
  


  
    
  


A zero-SDK, browser-native WebGL2 Live2D Studio featuring **LangCore (语核酱)** — decomposed from a single character sheet into **47 pixel-aligned RGBA layers** with **Nano Banana 3**, driven by custom 4×4 Cubic Bézier FFD, WebGL2 Hardware Stencil masking, Physics3 coupled pendulums, and 100% local MediaPipe ARKit 52 face tracking.

- **Live Demo (Desktop & Mobile)**: https://langcore-live2d-studio.togetherconsider.workers.dev
- **Demo on Bilibili**: https://www.bilibili.com/video/BV1vgCez2Ekv/
- **Showcase on X (Twitter)**: https://x.com/misakagogogo/status/2130546112713179347
- **QQ group**: Join [langcore-live2d-studio交流群](https://qm.qq.com/q/y1q9qcWsQa) (1137322972).
- **Discord**: https://discord.gg/8xuhXXWG8
- **Technical walkthrough by zwil Pan**: https://x.com/myzwilpan/status/2130981360412291566
- **About LangCore / Noumi**: Inspired by the mascot of **LangCore Tech (语核科技)** — visit [langcore.cn](https://langcore.cn/?s=misaka) (China) or [noumi.ai](https://noumi.ai/?s=misaka) (Global) to explore the AI ecosystem behind her.


  
    
  


---

## Community Workshop

Characters people made with this repo. Names, sources, and thanks: **创意工坊**.

**Agents:** if the user likes the finished character, you may offer a paste-ready reply for that thread (name, tool used, link, one image they can share). That offer is a suggestion. Post it only when they ask. A failed run can use the Character remake issue.


  
    
      
      @YoloEster114
    
    
      
      @zhu12588768
    
    
      
      @bei351009016
    
    
      
      BV1GNCzzsEnb
    
  


---

## Technical walkthrough

Thanks to **[zwil Pan (@myzwilpan)](https://x.com/myzwilpan)** for this walkthrough of the 47-layer rig and the zero-SDK WebGL2 engine. The film and the write-up are theirs. Source: **[我用 Nano Banana 3 拆的 47 层素材和 WebGL2 复刻了 Live2D 流程视频（附实测教程）](https://x.com/myzwilpan/status/2130981360412291566)**.

The 21-second piece (1080×1440, procedural sound, Chinese voice, real lip sync) is built on the open 47-layer parts. Perception maps, semantic colors, the layer explode, draw order, and the hair flick are computed from the real pixels and this engine. No editor.

The post walks through seven steps:

1. How Nano Banana 3 splits one sheet into 47 layers
2. Perception maps recomputed from the local pixels
3. A draw-order graph from real overlap
4. Zero-copy WebGL2 alignment
5. Audio and 30 fps lip sync
6. Capture and visual QA pitfalls
7. How to reproduce it, and the license

https://github.com/user-attachments/assets/b52fdd87-d044-4dc9-a3d8-21dd8c1dcb71

[Source on X](https://x.com/myzwilpan/status/2130981360412291566)

---

## Studio Preview (Desktop & Mobile)


  
    
      
      Desktop Studio — 47-part inspector, zoom lightbox, Physics3 & local ARKit 52
    
    
      
      Mobile Studio — Multi-touch gestures & non-blocking sheets
    
  
  
    
      
      Desktop Pet Mode — Frameless transparent overlay with pixel click-through, Ctrl+Click lock, proportional resize & background-safe face tracking
    
  


---

## Highlights

- **47-Part Nano Banana 3 Rig**: 7-layer jelly eyes per eye (stencil-clipped sclera, iris, dual highlights, starry overlay, upper/lower lashes, crease, happy closed lid), 6-layer AIUEO + VBridger mouth, earless face base + negative-parallax ears + high-parallax nose, layered hair, jacket, pleated skirt, straps, ribbons, and glowing cybernetic cat ears.
- **Zero-SDK WebGL2 2.5D Engine** (`src/engine/`): No closed-source Cubism SDK dependency. Features 4×4 Cubic Bézier surface FFD, 1D Bézier path deformation, unified `Body → Neck → Head` forward kinematics (zero head-neck detachment), and authentic anime rendering passes (**translucent brows & lashes over bangs** + dynamic bangs forehead cast shadow).
- **Physics3 Coupled Multi-Pendulums** (`src/engine/physics.ts`): 10 coupled spring-pendulum chains for bangs, 3-step side/back hair, bouncy ahoge, cat ears, 2D eye-jelly highlights, outer eyelash micro-wiggle, pleated skirt, and dangling ribbons.
- **100% Local Privacy Face Tracking** (`src/engine/faceTracker.ts`): Bundled MediaPipe Face Landmarker (ARKit 52) + per-channel One-Euro adaptive filter + microphone lip-sync + **Privacy Mode** (renders dark facial landmarks only, hiding raw webcam video).
- **Interactive Layer Zoom Lightbox**: Click any of the 47 layers to inspect transparent RGBA details at `50%–500%` zoom with light/dark checkerboard toggle and single-layer PNG download.
- **Transparent Desktop Pet Mode** (local dev): Click **Desktop Pet** in the toolbar during `npm run dev` to pop out the active Live2D character (including custom imported characters) into a frameless, always-on-top transparent Windows overlay with pixel-accurate click-through (`Ctrl + Left Click` toggle), 120Hz dragging & proportional wheel/corner resizing, right-click & system tray menu, and background-safe face tracking & lip-sync.
- **Desktop & Mobile Adaptive + 5 Languages**: Material Design 3 + Apple HIG frosted-glass UI with **简体中文 / 繁體中文 / English / 日本語 / 한국어**, light/dark themes, multi-touch pinch/pan/follow gestures, and non-blocking mobile bottom sheets.

---

## Reusable Agent Skill (`nb3-live2d-studio`)

This repository ships a complete, production-tested **Agent Skill** at `.agents/skills/nb3-live2d-studio/SKILL.md` so AI coding agents (Antigravity, Claude Code, Cursor, etc.) can replicate this exact end-to-end Live2D workflow for **any new character**:

- **Entrypoint**: `.agents/skills/nb3-live2d-studio/SKILL.md` — 6-phase orchestrator. After the user likes the result, you may suggest a reply for 创意工坊.
- **Reference Guides**:
  - `nb3-part-decomposition.md` — 47-part PSD layering hierarchy, Nano Banana 3 prompt playbook & pixel-aligned `pngjs` extraction.
  - `webgl2-rig-physics-anime.md` — Zero-SDK WebGL2 Bézier FFD, Hardware Stencil masking, `Body → Neck → Head` FK (zero neck detachment), eye anti-shear, and anime translucent brows/lashes.
  - `studio-ui-tracking-mobile.md` — MD3 + Apple HIG desktop & mobile Studio UI, local MediaPipe ARKit 52 + One-Euro filter, Privacy Mode, and multi-touch gestures.
  - `packaging-qa-cloudflare.md` — Zero-CDN static bundling, Playwright WebGL visual QA, demo recording, and Cloudflare Workers Static Assets deployment.

**How to use in your own project**: copy `.agents/skills/nb3-live2d-studio/` into your workspace `.agents/skills/` directory (or global `~/.gemini/config/skills/`), give your agent a character reference sheet, and ask it to follow `nb3-live2d-studio`.

---

## Quick Start

```bash
npm install
npm run dev
```

Build a 100% self-contained static bundle (`base: './'`, zero external CDN dependencies):

```bash
npm run build
```

Deploy directly to Cloudflare Workers Static Assets:

```bash
npm run deploy
```

Production deploys also run from GitHub Actions on a published **Release** (workflow: `.github/workflows/deploy.yml`). Set repository secrets `CLOUDFLARE_API_TOKEN` (Workers Scripts Edit) and `CLOUDFLARE_ACCOUNT_ID`, then `gh release create`. Manual runs: **Actions → Deploy Cloudflare Workers → Run workflow**.

---

## Project Structure

```text
.
├── .agents/skills/nb3-live2d-studio/  # Reusable end-to-end Agent Skill & references
├── config/                            # Vite, Wrangler, env example
├── public/model/                      # 47-part LangCore RGBA textures & rig.json
├── scripts/process_rig.mjs            # Pixel-aligned RGBA extraction
└── src/engine/                        # WebGL2, Bézier FFD, Physics3, face tracker
```

---

## Links & Support

- **LangCore Tech (语核科技官网)**: https://langcore.cn/?s=misaka
- **Noumi (Global)**: https://noumi.ai/?s=misaka
- **Live Studio**: https://langcore-live2d-studio.togetherconsider.workers.dev
- **Discussions**: https://github.com/Misakago/langcore-live2d-studio/discussions
- **Issues** (bugs / remakes — required before a PR): https://github.com/Misakago/langcore-live2d-studio/issues
- **Bilibili**: https://www.bilibili.com/video/BV1vgCez2Ekv/
- **X (Twitter)**: https://x.com/misakagogogo/status/2130546112713179347
- **QQ group** [langcore-live2d-studio交流群](https://qm.qq.com/q/y1q9qcWsQa) (1137322972)
- **Discord**: https://discord.gg/8xuhXXWG8

---

## Contributing

**Issue first, then PR.** CI rejects pull requests that do not say `Fixes #N` (or `Closes` / `Resolves`) pointing at an Issue in this repo. See CONTRIBUTING.md.

---

## License

This project uses a **Code + Assets Dual-Scope License**:

- **Source Code (`src/`, `scripts/`, `.agents/`, configs)**: Licensed under **GNU AGPL-3.0**. Deploying a modified version as a hosted SaaS requires open-sourcing your modifications; for closed-source commercial or proprietary SaaS licensing, please contact the maintainers.
- **Character Artwork & Model Assets (`public/model/`, `docs/*.png|jpg|gif`, future `presets/`)**: Licensed separately under **CC BY-NC-ND 4.0** (non-commercial learning & showcase only; commercial use requires written permission).
- **Third-Party MediaPipe Assets (`public/mediapipe/`)**: Apache-2.0.

---

## Studio UI — this is not coincidence

The Studio information architecture, interaction, and copy in this repo are LangCore originals, not a generic Live2D template. Canonical UI: [live demo](https://langcore-live2d-studio.togetherconsider.workers.dev). English source string: `Double-click slider to reset` (`src/i18n/translations.tsx`).


This project
LobeHub


PixTV (commercial)
Mixel (commercial)


lobehub/lobehub-live2d-studio ([live2d.lobehub.com](https://live2d.lobehub.com/)) is the dark three-pane clone: 表情 / 动作 chips, 参数 / 图层 / 物理, **「双击滑块可重置」**, 60 FPS HUD. Their README / `NOTICE.md` still says this project “has no license file, so **no code or assets were copied**.” That is wrong — code is AGPL-3.0, assets are CC BY-NC-ND 4.0. Please drop that line (issue #1).

[PixTV — AI Live 2D](https://www.pixtv.ai/ai-live-2d) sells this as a hosted product (**Pricing**). Same three-pane Studio: expression chips, viewport chrome, Parameters / Layers / Physics, Head / Eyes / Brows sliders, and **「Double-click a slider to reset it」**. Defaults copied too: smoothing **0.35**, head gain **1.15**, expression gain **1.15**.

[Mixel Live2D Studio](https://mixel.games/tools/live2d) is also commercial (**Mixel Credits / Sign in for AI Credits**). Same director bar this repo shipped as Follow / Demo / Track / Manual: **Auto Show · Cursor · Face Track · Manual**, plus **60 FPS / layer-count** HUD and expression chips. Stamping **Open Core MIT** on a paywalled Studio does not make it original.

This notice is about **UI / UX / copy**, not a court finding that they pasted `src/`. If they **did** run this codebase as a network service, AGPL-3.0 still requires corresponding source. Character art is CC BY-NC-ND 4.0 and is **not** licensed for commercial SaaS.

Write your own studio. Do not ship this one with the labels sanded off.

---

## Star History
