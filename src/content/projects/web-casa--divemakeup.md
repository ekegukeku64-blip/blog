---
title: "web-casa/divemakeup"
owner: "web-casa"
name: "divemakeup"
fullName: "web-casa/divemakeup"
description: "Open-source ~30 MB Go alternative to OpenAI Skydive for macOS 14+, Windows & Linux — real-time voice, click-through screen annotation, read-only by default, BYOK (Qwen, Gemini Live, OpenAI, Ollama) & MCP."
sourceUrl: "https://github.com/web-casa/divemakeup"
stars: 1073
forks: 71
language: "Go"
topics: ["ai-agent", "byok", "computer-use", "computer-use-agent", "desktop-agent", "desktop-automation", "gemini-live", "linux"]
license: "NOASSERTION"
homepage: "https://dive.makeup"
defaultBranch: "main"
snapshotDate: "2026-12-20"
pushedAt: "2026-12-19T21:36:04Z"
---

> 本页保存的是公开项目资料快照，阅读过程不需要连接 GitHub。

English · 简体中文 · 繁體中文 · 日本語 · 한국어 · Deutsch · Español · Français


  


  Open-source, cross-platform Skydive alternative — a 100% Go + MyGo Native GPU real-time visual desktop tutor &amp; controllable AI Computer Use companion for macOS 14+, Windows 10/11, and Linux (Wayland &amp; X11).


  
  
  
  
  
  


  Skydive Alternative ·
  Screenshots ·
  What's New in v0.7.0 ·
  Skills Catalog ·
  Downloads ·
  Quick Start ·
  Architecture ·
  QA &amp; Verification ·
  Roadmap ·
  Compliance


---

## Looking for an Open-Source Skydive Alternative?

If you like the live screen-annotation and voice-guided desktop workflow pioneered by **OpenAI Skydive**, but need **Windows 10/11 &amp; Linux support**, **macOS 14+ compatibility**, **open-source auditability**, or **bring-your-own models (BYOK) &amp; local `$0` tutoring**, **Dive Makeup** is built cleanly from scratch for that exact role:

| Dimension | OpenAI Skydive (Proprietary) | Dive Makeup v0.7.0 (Open-Source Alternative) |
| :--- | :--- | :--- |
| **OS Support** | macOS 26+ only at launch | **macOS 14+ (`arm64`/`amd64`)**, **Windows 10/11 (`amd64`/`arm64`)**, **Linux Wayland &amp; X11 (`amd64`/`arm64`)** |
| **License &amp; Runtime** | Closed-source companion inside ChatGPT | **100% Clean-Room Apache-2.0** pure Go + MyGo `v1.0.0-beta.14` Native GPU (~30 MB RSS, zero Electron / WebView) |
| **Models &amp; Pricing** | Locked to ChatGPT Pro / Business Premium | **4-Tier BYOK Model Studio + 5-Backend Local Engine** — Realtime (Qwen Omni, Gemini Live, OpenAI `gpt-realtime-2.1`, Doubao, Custom), L1 Decision, L2 Grounding (`ParentTitle > Name` AX/UIA + SoM + VLM), L3 Planner, plus Built-in / Ollama / LM Studio / Lemonade / oMLX |
| **Desktop Skills** | Proprietary workflows | **13 Official Signed Visual Skills** ([`dive.makeup/skills`](https://dive.makeup/skills)) — Apache-2.0, read-only (`guide_only` / `L0`), zero-script packs with offline Ed25519 signing, `agentskills.io` `SKILL.md` compatibility &amp; **Record a Skill** |
| **Default Permissions** | High-privilege desktop automation | **M1 Read-Only by Default** (zero OS write packages linked; explicit opt-in for M1.5 writes; third-party cloud AI consent gate; **S01–S32** security matrix) |
| **Agent Interop** | Closed runtime | **MCP 2.0 (`stdio` + loopback HTTP/SSE)** with Observe-First guard, `<15ms` preemptive stop, LIFO `ActionJournal` undo &amp; SQLite WAL VFS |

---

## Product Screenshots

Every screenshot below is captured directly from Dive Makeup `v0.5.3` running natively on macOS 14 Sonoma (2× Retina CoreText SF Pro) and Windows 11 24H2 (Direct3D 11).


  
    
      
      Real macOS 14 Sonoma (2× Retina) — Native menu bar + floating click-safe LiveBar
    
    
      
      Real Windows 11 24H2 (D3D11) — Floating LiveBar + Master-Detail Control Center &amp; native icon
    
  
  
    
      
      Master-Detail Model Studio (Required Primary) — Qwen3.8 Omni, Gemini 4 Live, OpenAI Realtime, Doubao-Seed-Realtime-1.0 &amp; Custom / Responses API
    
    
      
      Role Routing (L1 / L2 / L3) — Independent routing for Decision, Visual Grounding, Deep Planner &amp; Voice
    
  
  
    
      
      5-Backend Local Engine — Managed llama-server (Thin &amp; Bundled) + Ollama / LM Studio / AMD Lemonade / Apple oMLX
    
    
      
      3 Built-in Offline Sandboxes — Try live circling &amp; verification immediately with zero API key
    
  
  
    
      
      API Keys Vault — Unified OS Keychain credential storage with per-provider connection probes
    
    
      
      Screen &amp; Permissions — Explicit per-display authorization with visual display cards
    
  
  
    
      
      M1.5 Isolated Approval Window — Separate OS process requiring read-to-bottom + 350ms armed click
    
    
      
      Native GPU Replay Timeline — Sanitized step-by-step audit playback with overlay projection
    
  


More 2× Retina Screens (Onboarding Welcome &amp; Privacy Guardrails)


  
    
      
      Zero-Friction Onboarding — Read-only M1 tutor intro &amp; instant offline sandbox entry
    
    
      
      Privacy &amp; Budget Guardrails — Password-manager auto-pause, Private Mode &amp; spend caps
    
  


---

## What's New in v0.7.0

`v0.7.0` reimagines the everyday desktop companion experience with a **redesigned Floating Island (`260×44` LiveBar + `368px` IslandSheet + 8-row Quick Settings)**, **4-step cinematic Onboarding with 1+3 AI setup**, a **10-platform single-key Registry &amp; out-of-process read-only CLI subscription bridges**, **real-time audio RMS Mascot &amp; next-gen overlay motion**, and **full 8-locale tutoring &amp; macOS display reliability (Issues #11 &amp; #12)**:

| Pillar | Capabilities Delivered in v0.7.0 |
| :--- | :--- |
| **Floating Island &amp; Quick Settings** | Always-accessible **`260×44` non-focusing floating LiveBar** (collapses to a `44×44` mini-orb, snaps smoothly to screen edges, hides cleanly when `IslandSheet` expands so there is zero double-bar overlap), paired with a focusable **`368px` frosted-glass `IslandSheet`** featuring dynamic reply height, an **8-row instant-apply Quick Settings drawer** (`Your AI`, `Desktop Skills`, `Voice & Sound`, `Safety`, `Access`, `Shortcut`, `Show in / Open at login`, `More` with live `Custom Instructions` &amp; `What you can say`), **13 zero-latency (`0ms`) M1-safe local commands** (EN/ZH), and a deduplicated native tray / menu bar menu. |
| **4-Step Cinematic Onboarding &amp; 1+3 AI Setup** | **`720×596` Deep-Dive Gauge** linear 4-stage onboarding: `Welcome` (simulated preview &amp; 3s offline Sandbox CTA) → `Permissions` (Finder reveal &amp; Text-Only mode) → `Choose your AI` 1+3 picker (locale-aware Hero card: Alibaba Cloud Bailian for ZH / Google Gemini 4 Live for EN+, background Local model download, **10-platform API Key Registry**, and **Zero-Key CLI Subscription Bridges**) → `Practice` coach card &amp; unified `CmdOrCtrl+Shift+Space` shortcut. |
| **10-Platform Key Registry &amp; CLI Bridges (`!mas && !msstore`)** | Unified transactional **10-platform API key registry** (`Bailian/DashScope`, `Google Gemini`, `OpenAI`, `Volcengine Doubao` with honest dual-key separation, `DeepSeek`, `Zhipu BigModel`, `ModelScope`, `OpenRouter`, `Vercel AI Gateway`, and `Custom/LAN` with opt-in `AllowLANPlaintextHTTP` excluding IPv6 IMDS). Out-of-process read-only **CLI subscription bridges** inside `cmd/dive-runtime` (`Codex App-Server`, `OpenCode ACP`, `Claude Code`, `Pi RPC`, plus Tier-2 ACP bridges) stay isolated behind `MsgCLIBridge` (`RoleUI` only) and are compiled out of Mac App Store (`-tags=mygo_appstore,mas`) &amp; Microsoft Store (`-tags=msstore`) builds (Gate 7: zero `os/exec` in store binaries). |
| **Real-Time Audio RMS, Earcons &amp; Overlay Motion** | Lock-free atomic audio RMS side-tap driving a **9-state expressive Mascot &amp; live waveform**; echo-safe audio earcons (`PlayCueFloat32`) gated behind `EchoGate`; **WCAG AA (`>= 4.5:1`)** contrast-verified theme tokens with OS-native radii/vibrancy; click-through inverse **Spotlight scrim**, dual-stroke progressive annotations, WCAG-adaptive numbered badges (`1/2/3`), **ghost cursor + click ripples**, and two-stage `Esc` control. |
| **Security, Localization &amp; macOS Display Fix (Issues #11 &amp; #12)** | Hardened `cmd/dive-approval` with single-point bounded Unicode control/bidi/`U+2028`/`U+2029` escaping, fail-closed truncation, `OnShow`-only arming, and full **8-language localization**. **Issue #11**: default AI Tutor replies now follow the active system/UI language across all 8 locales (`en`, `zh`, `zh-TW`, `ja`, `de`, `ko`, `es`, `fr`), alongside 8-locale coverage across Onboarding, Quick Settings, Tray, and `dive-approval`. **Issue #12**: auto-prunes stale disconnected `CGDirectDisplayID` ghost entries on toggle/Save (with transparent warning), fixes `ShareFollowActive` fallback, replaces silent ScreenCaptureKit empty-display drops with actionable diagnostics, and upgrades `--doctor` to report exact authorized/missing display IDs. |


v0.6.0 Highlights (Desktop Skills Ecosystem, Ed25519 Signing &amp; Dual-Store Readiness)

`v0.6.0` launched the **Desktop Skills Ecosystem** at **[`dive.makeup/skills`](https://dive.makeup/skills)** — **13 official Apache-2.0, read-only (`guide_only` / `L0`), zero-script visual guidance packs** with offline **Ed25519 cryptographic signing**, **`agentskills.io` `SKILL.md` compatibility**, and interactive **Record a Skill** — alongside **Dual-Store Compliance &amp; Packaging Readiness** for Mac App Store and Microsoft Store:

| Pillar | Capabilities Delivered in v0.6.0 |
| :--- | :--- |
| **Desktop Skills Ecosystem ([`dive.makeup/skills`](https://dive.makeup/skills))** | **13 official Apache-2.0, read-only (`guide_only` / `L0`), zero-script visual guidance packs**: 6 built-in Starter skills + 7 Community Catalog skills covering **Adobe Photoshop, Figma, Blender, DaVinci Resolve, OBS Studio, VS Code, Docker Desktop, GitHub Desktop, Proxmox VE, Cloudflare Dashboard, WordPress, Microsoft Excel, and Finder / File Explorer**, backed by a full **8-language interactive web catalog** with dedicated detail pages. |
| **Offline Ed25519 Signing &amp; Integrity** | Every catalog release is verified offline with **Ed25519 cryptographic signing** (`release.json.sig`), monotonic anti-rollback **`release_seq`**, revocation list checks, and **in-memory SHA-256 verification** before installation — zero unsigned or tampered packs can land on disk. |
| **`SKILL.md` Compat, Record a Skill &amp; Step Navigation** | Standard **`agentskills.io` `SKILL.md` compatibility fallback**, interactive **Record a Skill** draft capture with hash-bound approval, and **bidirectional step navigation (`Prev` / `Next` / `Skip`) + Dry-Run preview** inside both Control Center and LiveBar. |
| **Dual-Store Compliance &amp; Consent Gate** | Explicit **third-party cloud AI data-sharing consent gate** with one-click revocation (local &amp; offline sandbox sessions exempt), backed by a published zero-telemetry **[Privacy Policy](https://dive.makeup/privacy)** and **[Support Center](https://dive.makeup/support)**. |
| **Channel-Isolated Store Packaging** | Cleanly separated store build tags: **`-tags=mygo_appstore,mas`** (Mac App Store with **0-SPI gate**) and **`-tags=msstore`** (Microsoft Store with **PerMonitorV2 DPI manifest** and **WACK 24/24 verified packaging pipeline**). |


v0.5.0 – v0.5.3 Highlights (5-Backend Local Engine, 2× Zoom Grounding &amp; OS Hardening)

`v0.5.3` expanded Dive Makeup's unified **Local Engine to 5 backends (`Built-in | Ollama | LM Studio | AMD Lemonade | Apple oMLX`)** across Primary, Decision L1, Grounding L2, Planner L3, and Speech STT/TTS, added **2× zoom grounding &amp; read-only Classic `inspect_roi` / `inspect_region`**, hardened **OS safety, screen-lock detection, Windows Unicode paths &amp; home-path redaction**, and shipped **Qwen single-transaction tool-call reconciliation, short-utterance anti-misfire confirmation &amp; official-host KV-cache keys** — building on `v0.5.0 – v0.5.2`:

| Pillar | Capabilities Delivered in v0.5.0 – v0.5.3 |
| :--- | :--- |
| **5-Backend Local Engine: AMD Lemonade &amp; Apple oMLX (`v0.5.3`)** | Unified **`Built-in | Ollama | LM Studio | Lemonade (:13305, auto /v1 -> /api/v1) | oMLX (:8000)`** across Primary, Decision L1, Grounding L2, Planner L3, and Speech STT/TTS (Lemonade Whisper/Kokoro + OpenAI TTS presets), with isolated per-port local Keychain slots (graceful headless Linux support) and scheduled `catalog-verify.yml` download link monitoring. |
| **OS Safety, Zoom Grounding &amp; Voice Hardening (`v0.5.3`)** | macOS `primary+tab -> ctrl+tab`, `cmd/alt+tab` L3 + `NeedsHand` approval floor, authoritative pre-approval coordinate-less scroll resolution, strict post-approval observation freshness, fail-closed 3-state lock/screensaver detection (AST-guarded `SystemParametersInfoW`), settle-only caret flicker filter, Windows Unicode short-dir fallback &amp; home-path redaction; 2× bilinear grounding zoom (`DecodeConfig` bomb guard + fail-closed sensitive-rect/multi-tile checks), Classic read-only `inspect_roi` / Anthropic `inspect_region` with deterministic crop-to-full unprojection &amp; `/v1/responses` grounding; zero synthetic prompt on empty/noise STT, opt-in short-utterance confirmation (8-language stop-word exemption), Qwen single-transaction tool reconciliation, multi-monitor batch LiveBar visual dodge, and official-host KV-cache keys. |
| **Unified Local Engine &amp; Hardened CDN Downloads (`v0.5.2`)** | First-class Local Engine across Primary &amp; Role Routing with strict loopback credential isolation and lossless Custom cloud draft switching; hardened HTTPS/443 CDN redirect allowlist (`xethub` / `cdn-lfs` / GitHub Releases, live-probed 17/17), symlink/SHA-256 verification on `Start()`, closed `local_llm_err:*` error codes (zero presigned URL/path/stderr leaks), verified single-source model catalog, decluttered uniform 2-tier chip scale, and bounded 252px 16:10 display authorization cards. |
| **Native Doubao Realtime & OpenAI Responses** | Added native **`Doubao-Seed-Realtime-1.0`** JSON V3 WebSocket primary provider with strict dual-key isolation (`openspeech.bytedance.com` vs Volcengine Ark), response-ID fencing & idle mute hints; added full-chain **OpenAI `/v1/responses`** (`"store": false` mandatory) across Custom Primary, L3 Planner, and `dive-runtime`. |
| **Pure-Go Voice UX & Full-Duplex Engine** | Unified `MicArbiter` / `MicLease` + production Hands-Free streaming, two-tier idle token protection (**60s soft sleep + 400ms Pre-roll ring** with monotonic `FrameSeq` & zero-duplicate wake, **10m hard idle disconnect**), decoder-read-driven `PlaybackReference` + opt-in experimental `CorrelatedEchoFilter`, capability-tiered 4-state `TurnJudge`, zero-free-text `SessionLedger` + `PoliteScheduler`, and offline zero-network `dive-launcher --replay-turns`. |
| **Master-Detail Studio & Built-in Local LLM** | Two-column Master-Detail Model Studio with required/optional role badges, cancellable per-role draft probes, collapsed 920×640-safe preset chips, embedded `llama-server` GGUF engine (Thin + Bundled packages), and 8-language UI + READMEs (`en`, `zh-CN`, `zh-TW`, `ja`, `ko`, `de`, `es`, `fr`). |
| **OS Focus, Audio & Diagnostic Hardening** | Broker post-approval bounded focus recovery wait (`<=400ms`), broker-authoritative `TargetPID` + fail-closed macOS/Windows `ActionFocusWindow` verification, WASAPI Bluetooth mic transient auto-recovery, LiveBar `WorkArea` dock persistence, Qwen `response.done` tool buffering, Gemini `inputTranscription`, whole-page vs cursor deictic resolution, and Gate-2d-compliant `SanitizedSupportReport` atomic `0600` export. |


v0.4.1 – v0.4.2 Highlights (Glacier Silk UI, Safety S01–S32 &amp; Code Signing)

`v0.4.2` refined the desktop experience on **MyGo `v1.0.0-beta.14`** with a redesigned **Primary / Role Routing / API Keys Vault** configuration workflow, Glacier Silk 2× Retina UI polish, and hardened safety &amp; signing guarantees (adversarial matrix **S01–S32**):

| Pillar | Capabilities Delivered in v0.4.1 – v0.4.2 |
| :--- | :--- |
| **Glacier Silk UI &amp; Simplified Model Studio** | Rebuilt **Models &amp; Keys** into three focused views (**Primary** with 4 one-click profiles, **Role Routing** for L1/L2/L3 &amp; Voice, and **API Keys Vault** backed by OS Keychain), paired with Fluent-inspired Glacier Silk surfaces and native CoreText/DirectWrite 2× typography. |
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
VERSION=0.7.0 ARCH=arm64 ./scripts/package_macos.sh
VERSION=0.7.0 ARCH=amd64 ./scripts/package_windows.sh
VERSION=0.7.0 ARCH=amd64 ./scripts/package_linux.sh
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

## Roadmap

| Milestone | Status | Focus |
| :--- | :--- | :--- |
| **`v0.2` – `v0.5`** | Shipped | Multi-process isolation (`ADR-0001`–`0006`), M1 read-only Tutor &amp; M1.5 `SafetyBroker`, 4-tier Model Studio, 5-backend Local Engine, Doubao/Responses, MCP 2.0, Linux M4, and S01–S32 safety hardening |
| **`v0.6.0`** | Shipped | **Desktop Skills Ecosystem** (`dive.makeup/skills`, 13 signed Apache-2.0 visual packs, `SKILL.md` compat, Record a Skill) &amp; **Dual-Store Compliance / Packaging** (cloud AI consent gate, MAS 0-SPI &amp; Microsoft Store WACK 24/24) |
| **`v0.7.0`** | **Shipped (Current)** | **Floating Island (`260×44` + `368px` IslandSheet) &amp; 8-Row Quick Settings**, 4-step Onboarding &amp; 1+3 AI setup, 10-platform Key Registry, read-only CLI Bridges (`!mas && !msstore`), Audio RMS Mascot &amp; overlay motion, hardened 8-locale `dive-approval`, and **Issues #11 &amp; #12** fixes |
| **`v0.8` – `v0.9`** | Planned | Task-scoped encrypted context memory, **`Dive Runtime`** headless Go SDK for AI harnesses &amp; **`Dive Benchmark`** reproducible public evaluation suite |
| **`v1.0`** | Planned | Cross-platform stability certification, third-party security audit &amp; full store / package-manager distribution |

---

## Design Records &amp; Compliance

Dive Makeup is a **100% Clean-Room** Apache-2.0 implementation with zero AGPL, GPL, unlicensed, or proprietary code or assets.

- [Desktop Skills Catalog (`dive.makeup/skills`)](https://dive.makeup/skills)
- [Privacy Policy (`dive.makeup/privacy`)](https://dive.makeup/privacy)
- [Support Center (`dive.makeup/support`)](https://dive.makeup/support)
- Glacier Ceramic &amp; Liquid Glass Design Specification
- Product Roadmap (`v0.7.0` – `v1.0`)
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
