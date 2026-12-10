---
title: "egoist/motionscript"
owner: "egoist"
name: "motionscript"
fullName: "egoist/motionscript"
description: "MotionScript (mos) — Zero-dependency CLI for rendering programmatic videos from JS/TS/JSX/TSX using moejs and MyGo's GPU render plugin"
sourceUrl: "https://github.com/egoist/motionscript"
stars: 186
forks: 8
language: "Go"
topics: []
license: "未标注"
defaultBranch: "main"
snapshotDate: "2026-12-10"
pushedAt: "2026-12-09T10:58:34Z"
---

> 本页保存的是公开项目资料快照，阅读过程不需要连接 GitHub。

# MotionScript (`mos`)

A single-binary, zero-dependency CLI for rendering programmatic videos from JavaScript, TypeScript, JSX, and TSX — powered by moejs and [MyGo](https://mygo.run)'s GPU-accelerated `plugins/render`.

No Node.js. No npm. No headless Chrome. No FFmpeg required.

## Highlights

- **Zero external dependencies**: Pure Go (`CGO_ENABLED=0`) binary with built-in GPU rendering (Metal / Direct3D 11 / Vulkan + CPU fallback), native system video encoders (AVFoundation / Media Foundation / GStreamer), image decoders (PNG, JPEG, GIF, WebP, SVG), and audio decoders (WAV, MP3, OGG Vorbis, FLAC, AAC).
- **First-class TypeScript & JSX/TSX**: Native TypeScript type stripping via `moejs` + line-preserving pure-Go JSX transpiler, multi-file ES module imports (including `.json`), and embedded `.d.ts` definitions for full IDE autocomplete.
- **High performance**: Zero-`ToGo` direct `moejs/engine.Value` tree traversal with pre-interned property keys, shared decoded asset caching across workers, isolated per-worker JS runtimes, macOS Metal zero-copy `IOSurface` encoding, and held-frame deduplication.
- **Native preview with hot reload**: `mos preview video.tsx` opens a native window with play/pause, timeline scrubbing, frame stepping, playback rate control, and automatic hot reload on file save.

## Install

### macOS & Linux

```sh
curl -fsSL https://raw.githubusercontent.com/egoist/motionscript/main/install.sh | sh
```

### Windows (PowerShell)

```powershell
irm https://raw.githubusercontent.com/egoist/motionscript/main/install.ps1 | iex
```

*(Pin a version with `MOS_VERSION=v0.1.0` or override install directory with `MOS_INSTALL_DIR`. `mos` checks for new releases once a day in a detached background process; disable with `MOS_NO_UPDATE_CHECK=1`, or run `mos upgrade` anytime.)*

### Go / From Source

```bash
go install github.com/egoist/motionscript/cmd/mos@latest
```

Or build locally:

```bash
CGO_ENABLED=0 go build -o mos ./cmd/mos
```

## Quick Start

```bash
# Scaffold starter video.tsx, tsconfig.json, and .motionscript/*.d.ts
mos init my-video
cd my-video

# Live interactive preview with hot reload
mos preview video.tsx

# Render to MP4 on GPU
mos render video.tsx -o out.mp4

# Capture a single frame as PNG
mos still video.tsx --frame 45 -o thumb.png
```

## Use with Coding Agents

`mos` ships with a built-in agent skill (`mos skill`) so coding agents (Claude Code, Codex, Cursor, Antigravity, etc.) can learn MotionScript's API and workflow in one command.

Copy and paste this prompt into your coding agent to create a video:

```text
Create a programmatic video using MotionScript (`mos`).

1. First run `mos skill` to learn MotionScript's API, components, animation helpers, and CLI workflow. If `mos` is not installed, install it first:
   - macOS / Linux: `curl -fsSL https://raw.githubusercontent.com/egoist/motionscript/main/install.sh | sh`
   - Windows (PowerShell): `irm https://raw.githubusercontent.com/egoist/motionscript/main/install.ps1 | iex`
2. Run `mos init` (or `mos init ` for a new folder) to scaffold the project (`video.tsx`, `tsconfig.json`, and TypeScript definitions), then implement the video in `video.tsx` with strong typography, smooth spring animations, clean pacing, and subtle procedural sound effects (`synthSound`).
3. Render key frames from each scene to temporary PNGs with `mos still video.tsx --frame  -o preview-.png`, inspect them visually to verify there is no text clipping, overlap, or layout issue, and delete the temporary PNGs afterward.
4. Render the final video with `mos render video.tsx -o out.mp4` and tell me the output path and how to preview it with `mos preview video.tsx`.

Video brief:

```

You can also save the skill permanently into your project or global skills directory:

```sh
mos skill -o .claude/skills/motionscript/SKILL.md
```

## CLI Commands

| Command | Description |
| --- | --- |
| `mos render  [-o out.mp4]` | Render video (`.mp4`, `.mov`, `.m4v`, `.webm`) |
| `mos still  [--frame 0] [-o frame.png]` | Render a single frame to PNG or JPEG |
| `mos frames  [-o frames/%04d.png]` | Render an image sequence |
| `mos preview ` | Native preview window with scrubbing & hot reload |
| `mos inspect  [--json]` | Inspect composition dimensions, fps, duration, and exports |
| `mos init [dir]` | Scaffold starter project + IDE TypeScript types |
| `mos types [dir]` | Write/refresh `.motionscript/*.d.ts` type definitions |
| `mos fonts [filter]` | List installed system font families |
| `mos skill [-o path]` | Print (or write) the agent skill (`SKILL.md`) for coding agents |
| `mos upgrade [--check] [--version ]` | Upgrade `mos` to the latest release (SHA-256 verified) |

### Useful `render` Flags

- `-o, --output ` — output file path (default `.mp4`)
- `--width`, `--height`, `--fps`, `--frames`, `--duration` (`6s`, `1500ms`), `--scale` — override composition config
- `--from `, `--to ` — render a specific frame range
- `--codec h264|hevc|prores|prores4444|vp9`
- `--bitrate ` (e.g. `8M`, `5000k`), `--audio-bitrate ` (e.g. `192k`)
- `--renderer auto|gpu|cpu`, `--workers `
- `--encoder system|ffmpeg`, `--ffmpeg `
- `--motion-blur `, `--shutter `
- `--props '{"title":"Launch"}'` or `--props @data.json` — pass dynamic props into `render(frame, props)`
- `--export ` — select a named composition export
- `--cfr` — force constant frame rate
- `--watch` — re-render automatically on file changes
- `--json` / `--quiet` — machine-readable NDJSON progress or silent mode

## Authoring API (`import { ... } from "motionscript"`)

- **Composition**: `defineVideo({ width, height, fps, duration, scale, background, transparent, dark, motionBlur, defaultProps, render(frame, props) })`
- **Layout**: `Box`, `Column`, `Row`, `Stack` / `ZStack`, `Layer`, `Grid`, `Spacer`, `Divider`, `Fragment`
- **Content & Visuals**: `Text`, `RichText`, `Image`, `SVG`, `Icon`, `Path` (with `trim` reveal), `Canvas` (imperative 2D drawing), `Code` (syntax highlighted), `Markdown`, `Shader` (Kage GPU/CPU shaders), `backdropBlur`, `glass` (Liquid Glass), `linearGradient` / `radialGradient` / `conicGradient` / `stripes`
- **Native UI Widgets**: `Button`, `PrimaryButton`, `Badge`, `Switch`, `Slider`, `ProgressBar`, `Spinner`
- **Timeline & Audio**: `Sequence`, `Audio`, `frame.shift()`, `frame.loop()`
- **Animation**: `interpolate`, `interpolateColor`, `spring`, `springIn`, `ease` (`linear`, `in`, `out`, `inOut`, `cubicBezier`, `bounce`), `clamp`, `lerp`, `remap`
- **Assets**: `loadImage`, `loadSVG`, `parseSVG`, `loadSound`, `loadFont`, `createSound`, `synthSound`, `readText`, `readJSON`
