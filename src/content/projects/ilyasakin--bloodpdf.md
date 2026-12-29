---
title: "ilyasakin/bloodpdf"
owner: "ilyasakin"
name: "bloodpdf"
fullName: "ilyasakin/bloodpdf"
description: "Pure-Blood (caps: [], 0 unsafe, 0 Wasm host imports) HTML5+CSS3 to PDF 1.7 engine — 0.9989 SSIM Chrome 159 1:1 parity, 100x faster, SSRF-impossible"
sourceUrl: "https://github.com/ilyasakin/bloodpdf"
stars: 120
forks: 6
language: "JavaScript"
topics: ["blood", "blood-lang", "css-paged-media", "html-to-pdf", "pdf", "ssrf-safe", "wasm", "webassembly"]
license: "MIT"
homepage: "https://ilyasakin.dev/bloodpdf/"
defaultBranch: "main"
snapshotDate: "2026-12-29"
pushedAt: "2026-12-28T22:30:15Z"
---

> 本页保存的是公开项目资料快照，阅读过程不需要连接 GitHub。

*图片：bloodpdf*

[*图片：Live Studio*](https://ilyasakin.dev/bloodpdf/)
[*图片：Mirror*](https://bloodpdf.bloodpkgs.org/)
*图片：Chrome 159 Parity*
*图片：Wasm Imports*
*图片：License: MIT*

[*图片：npm*](https://www.npmjs.com/package/bloodpdf)
[*图片：PyPI*](https://pypi.org/project/bloodpdf/)
[*图片：NuGet*](https://www.nuget.org/packages/BloodPdf)
*图片：Homebrew*

> **Try it live in your browser:** **[ilyasakin.dev/bloodpdf](https://ilyasakin.dev/bloodpdf/)** · **[bloodpdf.bloodpkgs.org](https://bloodpdf.bloodpkgs.org/)** — Interactive zero-dependency HTML/CSS-to-PDF studio powered by `bloodpdf.wasm` (0 Wasm host imports) with live editing, **13 global production presets** (enterprise SaaS invoice, multi-page financial report, media lab, product catalog, telemetry sheet, resume, technical spec, boarding pass, multilingual UTF-8, Arabic/Persian RTL invoice, 14-script World Scripts specimen, and 50/100-page stress tests), and instant PDF 1.7 preview.

# bloodpdf v1.2.3

A **pure-Blood (`caps: []`) HTML5 + CSS3 Paged Media to PDF 1.7 rendering engine** with **zero `unsafe` blocks**, **zero C dependencies**, and **zero WebAssembly host imports** — achieving **`0.9983 SSIM` (Mean MAE `0.11`) Chrome 159 1:1 visual parity across 29 verification cases (including Arabic/Persian RTL `0.9971` and 14 world scripts `0.9920`)** and **`O(1)` streaming memory (`6.4 MiB` peak RSS at 1,001 pages / `4.3 MiB` in Wasm)** while replacing 400 MB+ Headless Chrome / Puppeteer containers with a single deterministic, **SSRF-impossible** sub-megabyte binary:

- **Native CLI (`bloodpdf`)** — single static binary (`bloodpdf input.html -o out.pdf`, `--stdin`, `--css`, `--font`, `--page-size`, `--landscape`, `--no-compress`, `--margin`, `--json`)
- **Zero-Import WebAssembly (`bloodpdf.wasm`)** — runs identically in **Cloudflare Workers**, **Browsers**, **Node.js 20+**, **Deno**, and **Bun** with `WebAssembly.Module.imports(mod).length === 0`
- **Multi-Language SDKs** — official **npm** (`bloodpdf`), **PyPI** (`bloodpdf`), **NuGet** (`BloodPdf`), and **Homebrew** (`ilyasakin/tap/bloodpdf`) packages producing **bit-for-bit identical SHA-256 PDFs**
- **Live Browser Studio (`web/`)** — instant HTML/CSS-to-PDF editor with **13 global presets** and bundled SIL OFL 1.1 IBM Plex + lazy-loaded Noto Sans script UTF-8 fonts

---

## Chrome 159 1:1 Visual Parity

`bloodpdf` is verified pixel-by-pixel against **Headless Chrome 159 (Blink + SkPDF)** across **29 real-world and conformance test cases** (invoices, multi-page financial reports, Flexbox, CSS Grid, repeating `` tables, multicol, inline SVG, RGBA PNG/JPEG/BMP/GIF media, Arabic/Persian RTL, 14 world scripts, HarfBuzz/Blink i18n edge cases, and adversarial layouts):

- **Mean SSIM:** **`0.9983`** (Mean MAE: **`0.11`** / 255 across all 29 cases; `preset-rtl-arabic` **`0.9971`**, `micro-i18n-edgecases` **`0.9962`**, `preset-world-scripts` **`0.9920`**)
- **Page Count Accuracy:** **100% exact match** against Chrome 159
- **Cross-Runtime Determinism:** **100% byte-for-byte identical SHA-256** across Native CLI, Browser/Node Wasm, Python SDK, and .NET SDK

---

## Security Model (`caps: []` — SSRF-Impossible)

HTML-to-PDF services powered by Headless Chromium, Playwright, or `wkhtmltopdf` are a notorious source of **Server-Side Request Forgery (SSRF)**, cloud metadata theft (`http://169.254.169.254/`), local file exfiltration (`file:///etc/passwd`), and memory-corruption CVEs.

`bloodpdf` eliminates the entire attack class **at compile time**:

| Threat Vector | Headless Chrome / Puppeteer / WeasyPrint | `bloodpdf` (`caps: []`) |
|---|---|---|
| **SSRF (``)** | Fetches URLs unless blocked by fragile proxy/network rules | **Mathematically impossible** — `core/` and `wasm/` declare `caps: []` (zero network syscalls, 0 Wasm imports) |
| **Local File Read (``)** | Requires strict sandbox flags & chroot/seccomp tuning | **Mathematically impossible** — no filesystem capability exists anywhere in `core/` or `wasm/` |
| **Memory-Corruption RCE (C++ / Skia / FreeType)** | Millions of LoC of unsafe C/C++ | **Zero `unsafe` blocks** across `core/` and `wasm/` — pure Blood from HTML5 tokenizer to DEFLATE & TrueType subsetter |
| **Non-Deterministic Output** | Timestamps, font-config drift, OS rendering differences | **100% byte-for-byte deterministic** — identical SHA-256 across macOS ARM64, Linux x86_64, Node, Python, .NET, and Browser Wasm |
| **Cold Start & Memory Footprint** | 400+ MiB image, 150–400 MiB RAM, hundreds of ms cold start | **Sub-megabyte `.wasm`**, sub-millisecond instantiation, single-digit ms renders |

See `SECURITY.md` for the full threat model and verification invariants.

---

## Quick Start

### JavaScript / TypeScript (npm — Node.js, Browsers, Cloudflare Workers, Deno, Bun)

```sh
npm i bloodpdf
```

```js
import { readFileSync, writeFileSync } from 'node:fs';
import { createEngine } from 'bloodpdf';

const engine = await createEngine(); // verifies 0 Wasm host imports
engine.registerFont({
  family: 'IBM Plex Sans',
  weight: 400,
  data: readFileSync('./IBMPlexSans-Regular.ttf'),
});

const { pdf, pageCount, renderMs } = engine.renderDetailed(
  `Invoice — €3,180.00 · ₺114.600,00 ✓`,
  { pageSize: 'A4', margin: '15mm' }
);
writeFileSync('invoice.pdf', pdf);
console.log(`Rendered ${pageCount} page(s) in ${renderMs.toFixed(2)} ms`);
```

### Python (PyPI)

```sh
pip install bloodpdf
```

```python
from pathlib import Path
import bloodpdf

with bloodpdf.Engine() as engine:
    engine.register_font("IBM Plex Sans", Path("IBMPlexSans-Regular.ttf").read_bytes(), weight=400)
    result = engine.render_detailed(
        "Invoice — €3,180.00 · ₺114.600,00 ✓",
        page_size="A4",
        margin="15mm",
    )
    Path("invoice.pdf").write_bytes(result.pdf)
    print(f"Rendered {result.page_count} page(s) in {result.render_ms:.2f} ms")
```

### .NET / C# (NuGet — .NET 6/7/8/9/10)

```sh
dotnet add package BloodPdf
```

```csharp
using BloodPdf;

using var engine = new BloodPdfEngine();
engine.RegisterFont("IBM Plex Sans", File.ReadAllBytes("IBMPlexSans-Regular.ttf"), weight: 400);

var result = engine.RenderDetailed(
    "Invoice — €3,180.00 · ₺114.600,00 ✓",
    new RenderOptions { PageSize = PageSize.A4, Margin = "15mm" });

File.WriteAllBytes("invoice.pdf", result.Pdf);
Console.WriteLine($"Rendered {result.PageCount} page(s) in {result.RenderMs:F2} ms");
```

### Homebrew (macOS & Linux)

```sh
brew install ilyasakin/tap/bloodpdf
```

### Native CLI

```sh
# Render HTML file with bundled UTF-8 TrueType fonts
bloodpdf invoice.html -o invoice.pdf \
  --font web/fonts/IBMPlexSans-Regular.ttf \
  --font web/fonts/IBMPlexSans-Bold.ttf \
  --font web/fonts/IBMPlexMono-Regular.ttf

# Read from stdin, apply extra CSS, landscape Letter, JSON telemetry
cat report.html | bloodpdf --stdin -o report.pdf \
  --css print.css --page-size Letter --landscape --margin 15mm --json
```

### Cloudflare Workers (Zero-Import Edge PDF)

```js
import bloodpdfWasm from 'bloodpdf/bloodpdf.wasm';
import { createEngine } from 'bloodpdf';

let enginePromise;

export default {
  async fetch(request) {
    enginePromise ??= createEngine(bloodpdfWasm);
    const engine = await enginePromise;
    const html = await request.text();
    const pdf = engine.render(html, { pageSize: 'A4', margin: '15mm' });
    return new Response(pdf, {
      headers: {
        'Content-Type': 'application/pdf',
        'Content-Disposition': 'inline; filename="document.pdf"',
      },
    });
  },
};
```

---

## Feature Matrix

| Subsystem | Capabilities Implemented (100% Pure Blood, `caps: []`) |
|---|---|
| **HTML5 Parser** | Tolerant tokenizer & tree builder, void elements, optional/auto-closing tags, raw-text ``, foreign `` case preservation (`viewBox`, `strokeWidth`), full named + decimal/hex UTF-8 entities, `` / `` metadata, `data:` URIs |
| **CSS3 & Paged Media** | Specificity `(a,b,c)`, combinators (` `, `>`, `+`, `~`), attribute selectors, `:first-child`/`:last-child`/`:nth-child`/`:not`, `::before`/`::after`, CSS custom properties (`--var` / `var()`), `calc()`, `linear-gradient()`, `@media print`, `@font-face`, `@page` / `:first` / `:left` / `:right`, `@top-*` / `@bottom-*` margin boxes with `counter(page)` & `counter(pages)` |
| **Layout Engine** | Block & Inline formatting contexts, **Flexbox** (`row`/`column`, `wrap`, `justify-content`, `align-items`, `flex-grow`/`shrink`/`basis`, `gap`, `order`), **CSS Grid** (`fr`, `repeat()`, `minmax()`, explicit spans, auto-flow), **Tables** (`table-layout: auto|fixed`, `colspan`/`rowspan`, `border-collapse`, **repeating `` across page breaks**), `column-count` multicol, `float`, `border-radius`, dashed/dotted/double borders, Gaussian `box-shadow`, isolated `opacity` groups, `overflow: hidden`, `position`, `transform`, native form controls |
| **Pagination & Navigation** | Smart page fragmentation, `break-before`/`break-after`/`break-inside: avoid`, `orphans`/`widows`, automatic PDF `/Outlines` bookmarks from ``–``, clickable `/Annots` external `/URI` links and internal `#anchor` jumps |
| **UTF-8 Typography** | Standard 14 PDF fonts **plus** pure-Blood TrueType (`.ttf`) SFNT parser, GSUB ligatures & minimal glyph subsetter emitting `Type0 / CIDFontType2 (Identity-H)` with `/W` widths and lossless `/ToUnicode` CMap — full Latin/Turkish (`ğüşiöçĞÜŞİÖÇ`, `₺`), EUR (`€`), GBP (`£`), JPY (`¥`), symbols (`—`, `•`, `✓`) render and copy-paste cleanly |
| **Media & Vector Graphics** | Pure-Blood PNG decoder (all 5 scanline unfilters, color types 0/2/3/4/6, alpha `/SMask`, `gAMA` sRGB), zero-reencode JPEG `/DCTDecode` passthrough, crisp native **inline `` vectorizer** (`path` incl. arcs/Beziers, `rect`, `circle`, `ellipse`, `line`, `polygon`, `polyline`, `text`, `linearGradient`, `viewBox`, nested `transform`) |
| **PDF 1.7 Writer** | Pure-Blood RFC 1951 DEFLATE (`FlateDecode`), exact byte-offset `xref` table, deterministic object IDs, `/ExtGState`, clipping paths, `/ShadingType 2` linear gradients |

---

## Architecture

```
  HTML5 + CSS3 + TTF Fonts (in-memory bytes, zero I/O)
        │
        ▼
  ┌──────────────┐   ┌──────────────┐   ┌─────────────────────────┐
  │  html.blood  │──▶│  css.blood   │──▶│ font / text / image /   │
  │  HTML5 DOM   │   │ Cascade+@page│   │ svg.blood (TTF/PNG/SVG) │
  └──────────────┘   └──────────────┘   └────────────┬────────────┘
                                                     │
        ┌────────────────────────────────────────────┘
        ▼
  ┌──────────────┐   ┌──────────────┐   ┌─────────────────────────┐
  │ layout.blood │──▶│paginate.blood│──▶│ pdf.blood + deflate.bl  │
  │Flex/Grid/Tbl │   │thead/Counters│   │ Deterministic PDF 1.7   │
  └──────────────┘   └──────────────┘   └─────────────────────────┘
        │                                            │
        └────────── All core/ & wasm/: caps: [] ─────┴──▶ PDF Bytes
```

| Component | Path | Capabilities | Role |
|---|---|---|---|
| `bloodpdf` | `core/` | `caps: []` | Pure-Blood HTML5, CSS3, TrueType subsetter, PNG/JPEG/SVG, Layout, Pagination, DEFLATE, PDF 1.7 writer |
| `bloodpdf.wasm` | `wasm/` | `caps: []` | Zero-import WebAssembly entrypoint (`0` host imports, linear-memory ABI) |
| `bloodpdf.cli` | `cli/` | `caps: [.Stdio, .Env, .Fs]` | Native CLI reading HTML/CSS/TTF files or `--stdin` and writing deterministic PDFs |
| JS / Edge SDK | `sdk/js/` | Zero deps | Cross-runtime ESM + TypeScript SDK for Node.js, Browsers, Cloudflare Workers, Deno, Bun |
| .NET SDK | `sdk/dotnet/` | `net6.0+` | Idiomatic C# NuGet package (`BloodPdf`) embedding zero-import `bloodpdf.wasm` via Wasmtime |
| Python SDK | `sdk/python/` | `>=3.10` | Pythonic PyPI wheel (`bloodpdf`) bundling zero-import `bloodpdf.wasm` via Wasmtime |
| Live Studio | `web/` | Browser Wasm | Interactive split-pane studio with **13 global presets** & bundled IBM Plex + lazy-loaded Noto Sans OFL UTF-8 fonts |
| Benchmarks | `bench/` | Node 24 | Reproducible comparison suite (`bloodpdf` Native + Wasm vs Headless Chrome) |

---

## Build from Source

Requires [Blood](https://blood-lang.org) `v0.0.25`, Node.js 20+, and `wasm-ld` (`lld-22`/`lld-23`).

```sh
export PATH="$HOME/.blood/bin:$PATH"

# Typecheck, run pure-Blood unit & integration tests, and lint (0 warnings)
blood check && blood test && blood lint

# Build release Native CLI + zero-import Wasm (auto-verifies 0 host imports)
./scripts/build.sh --release

# Run JS/Wasm SDK, E2E, .NET, and Python test suites
node sdk/js/test.mjs
node scripts/test-e2e.mjs
dotnet test sdk/dotnet/BloodPdf.sln
uv run --with wasmtime python -m unittest discover -s sdk/python/tests

# Run the Live Web Studio locally
python3 -m http.server 8080 --directory web
```

---

## Release Binary Sizes

Built with `./scripts/build.sh --release`:


| Artifact | Raw | `gzip -9` | `brotli -Z` | Notes |
|---|---:|---:|---:|---|
| `dist/bloodpdf` | 1,574,085 B (1,537.2 KiB) | 821,214 B (802.0 KiB) | 631,942 B (617.1 KiB) | Native CLI binary (`arm64`) |
| `dist/bloodpdf.wasm` | 997,190 B (973.8 KiB) | 441,346 B (431.0 KiB) | 359,765 B (351.3 KiB) | **0 host imports**, `caps: []`, zero `unsafe` |


---

## Benchmarks

Reproducible benchmark comparing `bloodpdf` (Wasm & Native CLI) against Headless Chrome across real production workloads (`node bench/run.mjs --markdown`):


| Workload | Pages | `bloodpdf` Wasm (warm) | `bloodpdf` Native CLI (cold) | Headless Chrome (warm CDP) | Headless Chrome (cold CLI) | Speedup (Warm) |
|---|---:|---:|---:|---:|---:|---:|
| Enterprise SaaS Invoice (1p, USD/EUR + SVG QR) | 1 | **7.22 ms** | 8.60 ms | 60.8 ms | 597 ms | **8.4×** |
| Executive Financial Report (multi-page + SVG charts) | 4 | **3.58 ms** | 7.94 ms | 74.9 ms | 586 ms | **20.9×** |
| 50-Page Table Stress Test (2,150 rows) | 51 | **17.5 ms** | 15.7 ms | 775 ms | 1463 ms | **44.2×** |
| 100-Page Table Stress Test (4,300 rows) | 101 | **33.8 ms** | 24.9 ms | 1740 ms | 2740 ms | **51.5×** |

| Engine | Artifact Footprint | Cold Start | Peak RSS Memory | Wasm Imports / Attack Surface |
|---|---:|---:|---:|---|
| **`bloodpdf.wasm`** | **973.8 KiB** (431.0 KiB gz) | **14.7 ms** | **3.7–6.1 MiB** (linear memory) | **0 imports (`caps: []`, SSRF-impossible)** |
| **`bloodpdf` Native CLI** | **1.5 MiB** | **8.60 ms** | **5.8 MiB** (6.3 MiB @ 1,001p / 170 ms) | Pure Blood core (`caps: []`) |
| Headless Chrome | 1504.4 MiB | 597 ms | 1134.3 MiB | Full browser + network/FS stack (SSRF risk) |

> Measured on darwin arm64 (Apple M3 Pro), Node v24.24.0 (median of 5 warm Wasm / 3 CLI runs; all 5 IBM Plex UTF-8 TTF fonts loaded; full Flate compression enabled — optional `--no-compress` / `{ compress: false }` renders 51p in **14.4 ms** Wasm / **8.3 ms** CLI and 101p in **27.8 ms** Wasm / **14.6 ms** CLI).


---

## License

- **Engine, CLI, Wasm, SDKs, Studio, Benchmarks:** MIT License © 2026 İlyas Akın
- **Bundled UTF-8 Fonts (`web/fonts/IBMPlex*.ttf`, `web/fonts/NotoSans*.ttf`):** SIL Open Font License 1.1 © IBM Corp. / SIL Open Font License 1.1 © Google LLC
