---
title: "web-casa/divemakeup"
owner: "web-casa"
name: "divemakeup"
fullName: "web-casa/divemakeup"
description: "Open-source ~30 MB Go alternative to OpenAI Skydive for macOS 14+, Windows & Linux — real-time voice, click-through screen annotation, read-only by default, BYOK (Qwen, Gemini Live, OpenAI, Ollama) & MCP."
sourceUrl: "https://github.com/web-casa/divemakeup"
stars: 177
forks: 19
language: "Go"
topics: ["ai-agent", "byok", "computer-use", "computer-use-agent", "desktop-agent", "desktop-automation", "gemini-live", "linux"]
license: "NOASSERTION"
homepage: "https://dive.makeup"
defaultBranch: "main"
snapshotDate: "2026-12-18"
pushedAt: "2026-12-18T03:26:17Z"
---

> 本页保存的是公开项目资料快照，阅读过程不需要连接 GitHub。

English · 简体中文


  


  Open-source, cross-platform Skydive alternative — a 100% Go + MyGo Native GPU real-time visual desktop tutor &amp; controllable AI Computer Use companion for macOS 14+, Windows 10/11, and Linux (Wayland &amp; X11).


  
  
  
  
  
  


  Skydive Alternative ·
  Screenshots ·
  What's New in v0.4.1 ·
  Downloads ·
  Quick Start ·
  Architecture ·
  QA &amp; Verification ·
  Compliance


---

## Looking for an Open-Source Skydive Alternative?

If you like the live screen-annotation and voice-guided desktop workflow pioneered by **OpenAI Skydive**, but need **Windows 10/11 &amp; Linux support**, **macOS 14+ compatibility**, **open-source auditability**, or **bring-your-own models (BYOK) &amp; local `$0` tutoring**, **Dive Makeup** is built cleanly from scratch for that exact role:

| Dimension | OpenAI Skydive (Proprietary) | Dive Makeup v0.4.1 (Open-Source Alternative) |
| :--- | :--- | :--- |
| **OS Support** | macOS 26+ only at launch | **macOS 14+ (`arm64`/`amd64`)**, **Windows 10/11 (`amd64`/`arm64`)**, **Linux Wayland &amp; X11 (`amd64`/`arm64`)** |
| **License &amp; Runtime** | Closed-source companion inside ChatGPT | **100% Clean-Room Apache-2.0** pure Go + MyGo `v1.0.0-beta.14` Native GPU (~30 MB RSS, zero Electron / WebView) |
| **Models &amp; Pricing** | Locked to ChatGPT Pro / Business Premium | **4-Tier BYOK Model Studio + Capability Catalog** — Realtime (Qwen Omni, Gemini Live, OpenAI `gpt-realtime-2.1`, Custom), L1 Decision (L0 Local / Gemini Decision 2 / Cloudflare Clef / OpenAI Decisions `gpt-6-luna` / TypeSafe Jev / Flash), L2 Grounding (`ParentTitle > Name` AX/UIA + SoM + VLM), L3 Planner + Independent STT/TTS &amp; CLI Bridges |
| **Default Permissions** | High-privilege desktop automation | **M1 Read-Only by Default** (zero OS write packages linked; explicit opt-in for M1.5 writes; **S01–S32** security matrix incl. `window_close` hard floor) |
| **Agent Interop** | Closed runtime | **MCP 2.0 (`stdio` + loopback HTTP/SSE)** with Observe-First guard, `<15ms` preemptive stop, LIFO `ActionJournal` undo &amp; SQLite WAL VFS |

---

## Product Screenshots

Every screenshot below is captured directly from Dive Makeup `v0.4.0` running natively on real macOS 14, real Windows 11, and MyGo's native GPU renderer.


  
    
      
      Real macOS 14 Sonoma — Native menu bar icon + floating click-safe LiveBar
    
    
      
      Real Windows 11 24H2 (D3D11) — Floating LiveBar + minimal-permission Onboarding
    
  
  
    
      
      4-Tier Model Studio (Realtime) — Qwen3.8 Omni, Gemini 4 Live, OpenAI Realtime &amp; Custom BYOK
    
    
      
      L0/L1 Decision Routing — Local Rules, Gemini Decision 2, Cloudflare Clef &amp; Fast Structured LLM
    
  
  
    
      
      One-Click Profiles &amp; L2 Grounding — Offline / Local / Hybrid / Flagship + AX → VLM hybrid grounding
    
    
      
      Screen &amp; Permissions — Explicit per-display authorization with visual display cards
    
  
  
    
      
      Whiteboard DSL v2 Overlay — Click-through vector callouts over built-in zero-key practice sandboxes
    
    
      
      Native GPU Replay Timeline — Sanitized step-by-step audit playback with overlay projection
    
  


---

## What's New in v0.4.1

`v0.4.1` upgrades the UI engine to **MyGo `v1.0.0-beta.14`** and hardens daily desktop reliability, model capability clarity, and safety guarantees (extending the adversarial matrix to **S01–S32**):

| Pillar | Capabilities Delivered in v0.4.1 |
| :--- | :--- |
| **MyGo `beta.14` &amp; Interactive Controls** | Native `ui.ShortcutRecorder` in **Control Center → General** with atomic register-new-then-unregister-old rebinding, OS-reserved conflict blocking &amp; rollback, plus strictly opt-in **Check for Updates** in **About** (zero background network, SSRF-hardened official release API). |
| **Realtime Capability Catalog &amp; Harness** | Explicit modality/function-calling capability matrix (flagging GLM video-FC limitations &amp; verifying OpenAI `gpt-realtime-2.1` wire contracts), typed `RunPausedClarification` pauses, 3-turn unsubmitted planner refusal circuit breaker, interior-masked unchanged-screen advisory, and fail-closed `CheckpointState` resume. |
| **Defense-in-Depth Safety (S01–S32)** | Non-bypassable **`window_close` hard floor** (`Cmd+Q` / `Ctrl+Q` / `Alt+F4` / `Cmd+W` / `Ctrl+W` / `AXCloseButton` / 8-language close phrases), single trusted-boundary hotkey canonicalization (`primary+x`, `shift+enter`), pre-dispatch bounded `<=150ms` settle `VerifyTargetPatchStable` (never revives a drift mismatch), and bounded opt-in `<=24px` gentle mouse jitter dead-zone. |
| **Whiteboard Pointer &amp; AX Disambiguation** | New read-only **`AnnotPointer`** cursor-dart whiteboard primitive (with password-box exclusion &amp; epoch clearing) and privacy-redacted **`ParentTitle > Name`** AX/UIA disambiguation across macOS &amp; Windows. |
| **Open-Source Signing Transparency** | Published formal **Code Signing Policy** prepared for SignPath Foundation free OSS Windows signing (with macOS Developer ID signing &amp; Apple notarization live on every release). |


v0.4.0 Foundation (5-Phase Architecture Highlights)

- **4-Tier Model Studio &amp; Profiles**: 4 one-click profiles (`Offline Practice`, `Local Private`, `Balanced Hybrid`, `Flagship Cloud`), L0/L1/L2/L3 + independent STT/TTS routing, opt-in CLI Subscription Bridges (ADR-0006), auto key-clear on `BaseURL` change.
- **Precision Perception &amp; Grounding**: Hybrid **AX/UIA → SoM → Numbered Nav → VLM** (ADR-0005), 36-slot anti-overlap Set-of-Mark overlays, **Windows HDR SDR-White-Level LUT** calibration, and 6-clock latency telemetry.
- **Whiteboard DSL v2 &amp; `$0` GuideMode**: 60fps progressive vector ink strokes, `bbox` feedback + incremental `erase(ids)`, `$0` local GuideMode &amp; LocalWatcher, live barge-in steering, safe workflow templates, and LiveBar geometry dodge.
- **MCP 2.0 &amp; Formal Linux M4**: Observe-First Guard, `<15ms` preemptive stop, loopback HTTP/SSE MCP bridge, formal Linux Wayland/wlroots (8 transforms) + X11 support, `--doctor --json`, `--bench --json`, and 6-target `CGO_ENABLED=0` CI gates.


---

## How It Works


  


- **Zero Self-Pollution**: Excludes its own floating LiveBar and annotation windows via native OS capture filters (`SCContentFilter` on macOS, `WDA_EXCLUDEFROMCAPTURE` on Windows, Portal/X11 exclusion on Linux) with region-mask fallback and automated self-pollution detection.
- **Privacy Hard Floors**: Automatically pauses or masks capture when password managers, OS authentication prompts, SecureInput fields, lock screens, or protected terminals take focus—plus explicit **Private Mode** locking capture to a single authorized app PID.
- **Built-In Offline Sandboxes &amp; Replay**: Practice visual annotations with zero API key or network access across 3 built-in mock workspaces, and inspect steps on a 100% native GPU Replay timeline.

---

## Downloads &amp; Platform Support

Download prebuilt installers from **GitHub Releases**.

| Platform | Architectures | Release Packages | Status |
| :--- | :--- | :--- | :--- |
| **macOS 14+** | `arm64`, `amd64` | `.dmg`, `.app.tar.gz` | **Full Native** — ScreenCaptureKit, CoreGraphics, AudioCapture, CGEventTap, optional AX grounding; Developer ID signing &amp; Apple notarization enabled on releases |
| **Windows 10/11** | `amd64`, `arm64` | `.msix`, `-portable.zip` | **Full Native** — DXGI Desktop Duplication, HDR LUT tone-mapping, `WDA` exclusion, `SendInput`, Win32 UIA grounding &amp; low-level input hooks (unsigned until SignPath Foundation approval) |
| **Linux (Wayland &amp; X11)** | `amd64`, `arm64` | `.deb`, `.rpm`, `.tar.gz` | **Formal M4 Support** — MyGo GTK4/Vulkan UI, XDG Desktop Portal / PipeWire + X11 capture, 8-transform wlroots geometry, `SO_PEERCRED` IPC, and MCP 2.0 |

---

## Quick Start

### 1. Build &amp; Launch Locally

Requires **Go 1.27.5** (`GOTOOLCHAIN=local`). Always launch through `dive-launcher`, which orchestrates sibling binaries and defaults to read-only Tutor mode:

```bash
# Build all 7 sibling binaries
go build -o bin/ ./cmd/...

# Launch Dive Makeup (defaults to read-only M1 Tutor UI; follows OS language across 8 locales)
./bin/dive-launcher --lang en
```

### 2. Diagnostics, Benchmarks, Zero-Network Eval &amp; MCP Setup

```bash
# Strictly read-only health check (zero network, zero secrets printed; supports --json)
./bin/dive-launcher --doctor --json

# Run built-in local micro-benchmarks (DSL parse p95, canvas error, stall rate)
./bin/dive-launcher --bench --json

# Run deterministic offline evaluation suite (3 sandboxes + DSL parser + L0 Decision rules)
./bin/dive-launcher --eval

# Print ready-to-paste Claude Desktop / Cursor / Codex MCP stdio config JSON
./bin/dive-launcher --print-mcp-config
```


Developer Gates, License Audit &amp; Reproducible Local Packaging Commands

```bash
# Full CI verification suite (Zero-MyGo gate, ADR-0002/0004/0005/0006 allowlists, AST Gates 2b–2e,
# 7 binaries x 6 targets CGO_ENABLED=0 cross-compile, unit tests, CGO_ENABLED=1 -race, go vet)
./scripts/check_gates.sh

# Audit all third-party Go module licenses (enforces permissive MIT/BSD/ISC/Apache-2.0 only)
./scripts/check_third_party_licenses.sh

# Build reproducible installers locally
VERSION=0.4.1 ARCH=arm64 ./scripts/package_macos.sh
VERSION=0.4.1 ARCH=amd64 ./scripts/package_windows.sh
VERSION=0.4.1 ARCH=amd64 ./scripts/package_linux.sh
```


---

## Architecture &amp; Isolation

Dive Makeup strictly separates its MyGo GPU interface from a **Zero-MyGo pure-Go core** (`CGO_ENABLED=0` across all 6 targets: `darwin/arm64`, `darwin/amd64`, `windows/amd64`, `windows/arm64`, `linux/amd64`, `linux/arm64`). Even if the UI were ever swapped or compromised, write privileges remain fenced behind OS-verified, HMAC-authenticated IPC and an isolated approval process.


  


| Binary | Responsibility | Hard Isolation Gate |
| :--- | :--- | :--- |
| `cmd/dive-launcher` | Unified `.app` / MSIX / Linux entry point, mode orchestrator, `--mcp-stdio`, `--print-mcp-config`, `--doctor`, `--bench`, `--eval` | Zero-MyGo (Gate 1), zero Broker/Executor/Store/SQLite (Gate 2e) |
| `cmd/dive` | Native GPU Read-Only Tutor UI, Onboarding, 4-Tier Control Center, LiveBar Mode Switch, Whiteboard Overlay, Native Replay | ADR-0002/0004 allowlist, AST Gates 2b–2d + `uiclient-readonly`, zero write/store/direct-IPC |
| `cmd/dive-broker` | Sole login-session `SafetyBroker`, OS-peer + HMAC-SHA256 AF_UNIX IPC server, OS executor, `ActionJournal` undo, single-writer SQLite WAL | Zero-MyGo (Gate 1), fail-closed takeover monitor &amp; target verification, inherited stdin pipe bootstrap |
| `cmd/dive-approval` | Minimal persistent isolated interactive approval window (read-to-bottom + 350ms armed fresh pointer gesture only; keyboard activation blocked) | Zero DSL/UI/`uiclient`/launcher/Broker/Executor/Store (Gate 3) |
| `cmd/dive-supervisor` | Broker watchdog &amp; crash-recovery `InputLedger` key/button releaser (outside Windows Job Object) | Zero-MyGo (Gate 1) |
| `cmd/dive-runtime` | Dual-engine proposer (Realtime Tutor + Classic OpenAI/Anthropic-compat planner with L0–L3 Decision, AX/SoM grounding &amp; verifier) | Zero-MyGo (Gate 1), zero Broker/Executor/Store (Gate 2e) |
| `cmd/dive-mcp` | Official Go MCP SDK (`stdio` + loopback HTTP/SSE) server with Observe-First guard and `<15ms` preemptive stop | Zero-MyGo (Gate 1), zero Broker/Executor/Store (Gate 2e), stdout JSON-RPC only |

---

## QA, Fuzzing &amp; Real-OS E2E

Dive Makeup combines Go native fuzzing, golden protocol contract fixtures (`tests/fixtures/protocol_fixtures.jsonl`), **S01–S32** adversarial security tests, deterministic visual regression manifests, and real-OS desktop verification:

```bash
# Run Go native fuzzing across 6 core packages (dsl, ipc, domain, privacy, realtime/{qwen,gemini}, store)
make fuzz FUZZ_TIME=10s

# Run micro-benchmarks (DSL parser, HMAC IPC framing, coordinate transforms, 1080p self-pollution scans)
make bench

# Run offline visual test suite with fail-closed anti-omission manifest check (78/78 expected cases)
make visual-offline
```

For real-OS desktop verification (`pywinauto` UIA + click-through + broker force-kill recovery on Windows 11, `CGWindow`/`AXUIElement` + privacy adversarial checks on macOS, Ubuntu X11/Wayland tests, and independent `@midscene/computer` black-box AI UX exploration), see **`qa/README.md`**.

---

## Design Records &amp; Compliance

Dive Makeup is a **100% Clean-Room** Apache-2.0 implementation with zero AGPL, GPL, unlicensed, or proprietary code or assets.

- Glacier Ceramic &amp; Liquid Glass Design Specification
- Product Roadmap (`v0.2.5` – `v0.4.0`)
- ADR-0001: Architecture Baseline
- ADR-0002: M1 Read-Only Boundaries
- ADR-0003: M1.5 Controlled Execution &amp; SafetyBroker
- ADR-0004: Unified Multi-Process Launcher &amp; Read-Only RoleUI IPC
- ADR-0005: M1.5 Optional Accessibility Grounding Boundaries
- ADR-0006: Opt-In CLI Subscription Bridge Trust Boundary
- Clean-Room Provenance &amp; Compliance
- Code Signing Policy (Apple Notary &amp; SignPath Foundation)
- Microsoft Store 7.20 Disclosure Draft
- Apache-2.0 License

> **Trademark &amp; Independence Notice**: *Skydive* and *ChatGPT* are products/trademarks of OpenAI. **Dive Makeup** is an independent, clean-room Apache-2.0 open-source Skydive alternative and is not affiliated with, sponsored by, or endorsed by OpenAI.
