# KOReader → Rust Port Plan

> Goal: a Rust reimplementation of KOReader that runs as the **macOS emulator** (windowed e-ink-style app) and on **Kindle** (static ARM binary).
> Status: draft v0.1, based on the codebase at commit `e2c4915` (Dec 2026).

---

## 1. Executive summary

KOReader is ~272k lines of Lua (LuaJIT + FFI) glued around ~12.5k lines of C/C++ that in turn wraps a large pile of third-party C/C++ libraries (MuPDF, CREngine, k2pdfopt, tesseract, djvulibre, harfbuzz/freetype, …).

The central strategic decision of this port:

> **Write the application layer (UI, apps, device integration, settings, plugins) in Rust. Keep the document engines (MuPDF, CREngine, k2pdfopt+tesseract, djvulibre, freetype/harfbuzz) as C/C++ "islands" behind stable C APIs, linked via bindgen. Do not re-implement them in Rust.**

Everything else follows from that: Rust owns the canvas, the widget tree, the input pipeline, the e-ink refresh logic, the apps (reader/filemanager), and the platform bridges (macOS window, Kindle framebuffer/evdev). The existing `base/` CMake build of third-party libraries is reused almost as-is; a Rust `build.rs` links its static artifacts.

Rough shape (solo, senior embedded-Rust dev):

| Deliverable | Effort |
|---|---|
| M0: spikes, scaffolding, golden-test harness | 2–3 weeks |
| M1: macOS emulator reads PDFs (filemanager + reader shell) | +6–8 weeks |
| M2: reflowed documents (EPUB/MOBI/FB2/TXT/CBZ, reflowed PDFs, OCR) | +6–8 weeks |
| M5: Kindle target (static musl, on-device) | +4–6 weeks (overlaps M3/M4) |
| **→ Usable product on both targets (PDF + EPUB + core reader)** | **~5–7 months** |
| M3: reader feature parity (notes, dictionary, TOC, search, …) | +10–12 weeks |
| M4: core plugins (calibre, kosync, news, opds, …) + plugin API | +12 weeks, then long tail |
| M6: hardening, parity verification, release | ongoing |
| **→ Full feature parity** | **~18–30 months** |

---

## 2. What we're porting (measured scope)

| Area | Size | Notes |
|---|---|---|
| `frontend/` | 348 files, 163k LoC | apps, ui framework, document adapters, device layer, network |
| `plugins/` | 148 files, 48k LoC | ~44 koplugins (calibre, kosync, newsdownloader, vocabbuilder, texteditor, opds, coverbrowser, statistics, ssh, terminal, …) |
| `base/` (submodule) | 134 Lua files, 44k LoC | FFI binding modules (91 files under `base/ffi/`), utils, `spec` tests |
| `spec/` (tests) | 96 files, 15k LoC | busted suite; `base/ev_replay.py` for event replay |
| C/C++ core in `base/` | ~12.5k LoC | `blitbuffer.c` (3.5k, software rasterizer), `cre.cpp` (4.6k, CREngine C wrapper), `xtext.cpp` (2.6k), `djvu.c` (738), `input.c` (570), `wrap-mupdf.c` (272), `nnsvg.c` (182) |
| `base/thirdparty/` | ~50 C/C++ projects | mupdf, kpvcrlib/CREngine, libk2pdfopt, tesseract, djvulibre, harfbuzz, freetype2, libarchive, sqlite, brotli, zstd, czmq, sdl3, … |

Key subsystems to port (with entry points in the Lua codebase):

- **UI framework**: `frontend/ui/uimanager.lua` (1,826 lines — event loop, dirty-rect repaint, full/partial refresh scheduling, dither/night-mode handling), `frontend/ui/widget/` (83 widgets + 13 containers), `frontend/ui/rendertext.lua` (321), `frontend/ui/renderimage.lua` (473), `frontend/ui/font.lua`, `frontend/ui/geometry.lua`, `frontend/ui/event.lua`.
- **Input**: `frontend/device/input.lua` (1,969), `frontend/device/gesturedetector.lua` (1,540 — tap/hold/swipe/pinch/double-tap/3-finger), per-device keymaps (`event_map_sdl2.lua`, `event_map_kindle4.lua`, …).
- **Document adapters**: `frontend/document/` — `pdfdocument.lua` (MuPDF), `credocument.lua` (CREngine: EPUB/FB2/TXT/MOBI/CBZ), `koptinterface.lua` (k2pdfopt reflow + tesseract OCR, on a C thread), `djvudocument.lua`, `picdocument.lua`, `doccache.lua` (SQLite page cache).
- **Apps**: `frontend/apps/filemanager/`, `frontend/apps/reader/` (`readerui.lua` 1,044 + 37 reader modules: paging, scrolling, toc, bookmarks, highlights, dictionary, search, zoom, hints, …).
- **Platform**: `frontend/device/{kindle,sdl,generic}` — the Kindle path uses `ffi/framebuffer_einkfb` (newer FW) or `ffi/framebuffer_mxcfb` (older FW) + `base/input/input.c` (evdev + Kindle quirks); the macOS emulator path is SDL3 (`framebuffer_SDL3`, `input_SDL3`).
- **Persistence**: `luasettings.lua` / `luadata.lua` (settings stored as serialized Lua files), `docsettings.lua` (per-document settings), `cachesqlite.lua`, `readhistory.lua`, `readcollection.lua`, `datastorage.lua`.
- **i18n**: `l10n/` .po files (50+ languages) + `gettext.lua`.
- **Network**: `frontend/ui/network/` (luasocket-based httpclient/httpasync) used by wikipedia, translator, dictionaries, news, calibre, kosync, opds.

---

## 3. Goals / non-goals

### Goals (v1)
1. **macOS emulator**: windowed app (`.app` bundle like today's `make TARGET=emulator`) that emulates the e-ink experience (1-bit UI, optional dither, refresh simulation), full keyboard/gamepad support, screenshot, event-replay for testing.
2. **Kindle**: static ARM binary, same deployment story as today (user-app in `/mnt/us`, `koreader.sh`-style launcher, legacy launchpad where applicable). PW3-class (aarch64, musl) first; older kinds via the same build with per-FW variants later.
3. Feature parity with today's core: PDF, reflowed EPUB/FB2/TXT/MOBI/CBZ, reflowed + OCR'd PDFs, filemanager, reader (pacing modes, TOC, bookmarks, highlights/notes, dictionary, search), settings, i18n, statistics, doc cache.
4. The most-used plugins (see M4 list).
5. A testing regime strong enough to *prove* visual/behavioral parity with the Lua original.

### Non-goals (for now)
- Other device platforms (Kobo, Android, PocketBook, Remarkable, Bookeen…). The device layer is a trait so they're additive later, but no work is spent on them.
- Re-implementing document engines in Rust (MuPDF, CREngine, k2pdfopt, tesseract, djvulibre).
- iOS/native-mac (non-emulator) targets.
- 100% plugin parity for v1.
- New features (no innovation window; the Lua version is the spec).

---

## 4. Core strategic decisions

### D1 — Rust app, C document engines (FFI islands)
The document engines are the moat: CREngine is a full C++ DOM + typesetting engine (EPUB/FB2/MOBI/TXT/CBZ), k2pdfopt does scanned-PDF reflow, tesseract does OCR. Porting them to Rust is a multi-year project with no user-visible benefit. They all already expose **C APIs** (`base/cre.cpp`, `base/wrap-mupdf.c`, `base/djvu.c`, `koptcontext.h`, plus the C APIs of mupdf/harfbuzz/freetype/sqlite/…). Rust binds them with `bindgen` + thin safe wrappers.

- `mupdf-sys`/`mupdf` crates exist on crates.io; we can use them, or wrap `wrap-mupdf.c`'s surface (which already matches what KOReader needs). Decide in M0; lean: **wrap the existing C surface** so behavior matches the current build exactly.
- C++ (CREngine, k2pdfopt) stays C++; we link the static libs the existing CMake build produces and only cross C-ABI boundaries.

### D2 — Port the canvas (`blitbuffer.c`) to Rust
`blitbuffer.c` (3.5k LoC) is the software rasterizer the whole UI draws into (1-bit/8-bit, lines, rects, polygons, glyph fills, blits, Bayer dithering). It is *UI*, not document engine, so it becomes `ko-canvas`: a pure-Rust, well-tested 1-bit-first canvas. The C version stays in the tree as the **reference oracle** for golden tests.

### D3 — Reuse the existing C build system
`base/` + `base/thirdparty/` already build static C/C++ libs per target (that's how today's kindle/emulator binaries get their deps). The Rust workspace adds a `ko-sys` crate whose `build.rs` invokes the existing Makefile/CMake for the chosen target and links the produced `.a`/`.dylib`. We do not rewrite the C build; we consume it.

### D4 — Platform bridges
- **macOS emulator**: window + events via Rust. Two candidate stacks, decided by an M0 spike:
  - `winit` + `softbuffer` (GPU-free, software blit; healthy, minimal deps) — preferred for long-term.
  - `sdl3` crate (mirrors today's `framebuffer_SDL3`/`input_SDL3` and the existing `event_map_sdl2.lua` 1:1; lowest-risk shortcut since we already build SDL3).
- **Kindle**: static musl binary. Screen/input via the **existing C drivers** first (`base/input/input.c`, `einkfb`/`mxcfb` framebuffer paths) bound through `ko-sys` — they are proven on real hardware. A pure-Rust `evdev`-based rewrite is a *later* option, not the path to v1.

### D5 — Plugins: staged port + optional Lua shim
48k LoC of plugins is the long tail. Strategy:
1. Define a small Rust **plugin API** (hooks: reader/filemanager events, settings entries, menu items, network access) that mirrors the koplugin contract.
2. Port plugins by usage frequency (M4 list below), each behind a cargo feature.
3. Optional escape hatch: an `mlua`-based compatibility shim so unported plugins still load in the Rust build (same `koplugin` interface, Lua runtime embedded). This is a *migration aid*, not the architecture — and can be dropped in v2. (Licensing: fine, mlua can embed LuaJIT.)

### D6 — Config format
Today's settings are serialized Lua files (`settings.reader.lua`, per-doc `settings.<hash>.lua`). Rust v1:
- New on-disk format: **TOML** (or JSON) + `serde`, with a schema per settings group.
- A **one-time importer** reads the old Lua files (via `mlua` at import time, or a small Lua-table parser) so users keep their settings when switching builds.
- `defaults.lua` → `ko-core` defaults compiled in.

### D7 — Licensing
Stay **AGPL-3.0** (all existing deps are already AGPL-compatible: mupdf AGPL, CREngine/k2pdfopt GPL-2+, tesseract Apache-2.0, harfbuzz MIT, freetype FTL, …). No new licensing surface is introduced by choosing Rust over Lua (LuaJIT is MIT; removing it removes nothing we can't keep).

---

## 5. Target architecture

Cargo workspace (new repo `koreader-rs`, consumes `koreader`'s `base/` for C libs and `l10n/` for translations):

```
koreader-rs/
├── Cargo.toml                 # workspace
├── crates/
│   ├── ko-core/               # settings (TOML+serde, importer), datastorage paths,
│   │                          # lru, persist, docsettings, http client (ureq/reqwest),
│   │                          # i18n (po parser + catalog), uuid, logging
│   ├── ko-canvas/             # 1-bit/8-bit canvas: rects, lines, polygons, blit,
│   │                          # Bayer dithering, dirty-rect tracking  (D2)
│   ├── ko-font/               # font face management (bundled Noto subset + user
│   │                          # fonts), shaping via freetype/harfbuzz C FFI,
│   │                          # glyph cache, fallback chains (CJK/RTL), unibreak breaks
│   ├── ko-ui/                 # Widget trait tree, containers, UiManager (port of
│   │                          # uimanager.lua: event queue, repaint, refresh policy),
│   │                          # rendertext/renderimage equivalents, focus manager,
│   │                          # dialogs, message/notification, quickstart
│   ├── ko-input/              # Event enum (port of ui/event), keymaps per platform,
│   │                          # gesturedetector port (tap/hold/swipe/pinch/3-finger)
│   ├── ko-device/             # traits: Screen, Input, Power, Frontlight, Storage;
│   │                          # impls: emu (winit/SDL3 window + e-ink sim),
│   │                          # kindle (C fb/input drivers via ko-sys), generic-linux
│   ├── ko-doc/                # Document trait + registry (port of documentregistry),
│   │                          # metadata, toc, doccache (rusqlite), per-format adapters:
│   │                          # ko-pdf (mupdf), ko-cre (epub/fb2/txt/mobi/cbz),
│   │                          # ko-kopt (reflow+ocr), ko-djvu, ko-pic
│   ├── ko-sys/                # build.rs → drives base/ CMake builds per target;
│   │                          # bindgen bindings: mupdf, cre, kopt, djvu, freetype,
│   │                          # harfbuzz, sqlite3, libarchive, einkfb/mxcfb, evdev,
│   │                          # sdcv (dict), czmq, nnsvg, …
│   ├── ko-apps/               # filemanager app, reader app (37 modules → cohesive
│   │                          # reader:: module), settings UI, startup/quickstart
│   ├── ko-plugins/            # one module/crate per ported plugin (feature-gated)
│   └── ko-cli/ (bin)          # `koreader` binary: arg parsing, device probe, boot
├── thirdparty/                # git: koreader/base (C builds), l10n, resources/fonts
└── tools/                     # golden-test runner, ev_replay integration,
                               # kindle deploy scripts, mac .app bundling
```

UI model (mirrors KOReader's, since it works well for e-ink):

- **Retained widget tree** with `Box<dyn Widget>`; `Widget` trait: `on_paint(&self, ctx)`, `on_event(&mut self, ev) -> bool` (consume), `on_focus/blur`, show/hide, absolute+relative geometry (port of `geometry.lua`).
- **UiManager**: single event queue (port of the dispatcher), `flush()` = collect dirty rects → repaint changed widgets into the canvas → `screen.refresh(rects, mode)` with the exact current policy: partial refreshs, `FULL_REFRESH_COUNT` escalation, fast/quality modes, dither toggle, night mode inversion, "avoid flashing" tricks. This file (1,826 lines) is ported *line-for-line in behavior*, because e-ink feel is product-defining.
- **E-ink simulation** in the emulator: 1-bit default, optional gray/dither preview, refresh-mode indicators, simulated ghosting toggle (useful for development).

---

## 6. Component-by-component porting notes

### Canvas (blitbuffer → ko-canvas)
- 1-bit primary (LSB-packed rows, like the C `BlitBuffer`), 8-bit for image previews.
- Ops to port: fill, clear, draw_rect (filled/outline), draw_line (with the same antialiasing/dither behavior), draw_poly (glyph outlines), blit (opaque + mask), invert, scale, dither (Bayer 4×4/8×8), to_png (via lodepng or `image`).
- The C `blitbuffer.c` remains as oracle: every op gets property-based tests against C output on random small canvases.

### Text (font.lua + rendertext.lua)
- Keep shaping in C (freetype2 + harfbuzz + unibreak + srell for emoji) — bind, don't rewrite. KOReader's `rendertext.lua` is only 321 lines of *layout logic* on top of it: line breaking, kerning, hyphenation, justification, superscripts/subscripts, RTL/bidi runs (`bidi.lua`). Port that logic to `ko-font`/`ko-ui` and feed it shaped runs from the C libraries.
- CJK: today KOReader uses `openlipclua` for CJK glyph extraction from system fonts; keep the C island (or, if the binding is cheap, drop it and rely on user-installed CJK fonts — decide in M2).
- Glyph cache: current LRU cache of rendered glyph bitmaps → Rust LRU (`lru` crate), keyed like today.

### Document engines
- **PDF (MuPDF)**: open → metadata, TOC, page count; render page region to canvas (1-bit with dither for e-ink; the existing `wrap-mupdf.c` surface is the contract). Page cache: today's `doccache.lua` stores rendered page tiles in SQLite → `rusqlite` with the same schema where possible (or a clean-room equivalent; cache is disposable).
- **CREngine (EPUB/FB2/TXT/MOBI/CBZ)**: `cre.cpp` already exposes a C API for the Lua FFI layer — bind it. The adapter logic in `credocument.lua` (1,700+ lines: pagination modes, column/page turns, smooth scaling, image handling, font/prop mapping `prop_to_cre_prop`) is ported to Rust on top of the C engine.
- **k2pdfopt reflow + OCR**: `koptcontext.h` C API + pthread reflow (see `koptinterface.lua` line 321) → Rust `std::thread` + the same C entry points. OCR tessdata management stays.
- **DJVU**: `djvu.c` binding; **images**: existing codecs via C (lodepng/turbojpeg/webp/giflib) or `image` crate — decide per-format in M1.

### Input
- Port the `Event` hierarchy (key/touch/gesture/button/power/network/system, `event.lua`) — it's the lingua franca between apps and device; keep names 1:1 to reduce porting friction.
- `gesturedetector.lua` (1,540 lines) is the most gnarly state machine (pinch, swipe with velocity, tap/hold, double/triple tap, 3-finger). Port carefully with dedicated unit tests per gesture; emulator "event replay" (D-test, below) is the safety net.
- Kindle physical page buttons + keyboard keymaps: port `event_map_kindle*.lua` tables directly (they're data).

### Device layer
- Trait `Device { screen, input, power, frontlight, storage, … }` with two real impls:
  - **emu**: winit/SDL3 window, SDL gamepad/keyboard mapping (port of `event_map_sdl2.lua` + `gamepad.lua`), virtual e-ink panel, file dialogs, screenshot to PNG, `ev_replay` input source.
  - **kindle**: static musl; screen/input via the proven C drivers (einkfb/mxcfb + input.c) through `ko-sys`; power via existing `powerd.lua` logic (suspend/resume, RTC wake); frontlight via the sysfs/cre interfaces `frontend/device/kindle` already uses; HW-inversion handling (see `device.lua:397` note) ported as-is.

### Settings & data
- `ko-core::settings`: TOML + serde; grouped like `G_reader_settings` / `G_doc_settings`; watch out for the *many* migration functions (`onetime_migration.lua`) — port only migrations that still matter, run importer from Lua files once.
- SQLite: `rusqlite` (bundled) for doccache, readhistory, readcollection, statistics.
- Network: `ureq` (blocking, TLS via rustls) in a small thread pool; port `httpasync.lua` semantics (async download with progress → `downloadmgr.lua`) with Rust futures-lite or callback channels. Used by wikipedia/translator/dictionary/news/calibre/kosync/opds.

### i18n
- Parse `l10n/*.po` at build time (or runtime) into catalogs; `t!()` macro replacing `_()`. 50+ languages are data, not code — free win of the port.

---

## 7. Milestones

### M0 — Spikes & scaffolding (2–3 weeks)
Deliverables:
1. `koreader-rs` workspace, CI (macOS runner + `aarch64-unknown-linux-musl` build), formatting/lint.
2. `ko-sys` build.rs that compiles `base/` third-party for **emulator** and **kindle-aarch64** targets and links them.
3. **Spike S1 (Kindle viability, the top risk)**: minimal Rust static-musl binary flashed to a real Kindle that (a) opens the same fb device the C code uses, (b) writes a pattern to the panel, (c) reads one touch event. Exit: "hello world" on kindle glass.
4. **Spike S2**: Rust → MuPDF C API → render page 1 of a PDF to a 1-bit buffer → save PNG.
5. **Spike S3**: Rust → `cre.cpp` C API → open a sample EPUB, set font, render one page to buffer.
6. **Spike S4**: text shaping quality — compare Rust-FFI'd harfbuzz/freetype shaping of a CJK+Latin+Arabic sample against the Lua version (pixel diff of rendered lines).
7. **Golden-test harness** (see §8): headless Lua KOReader + `ev_replay.py` producing framebuffer dumps + screenshots, and a Rust harness that consumes the same event scripts.
8. Decisions closed: winit vs sdl3 (D4), mupdf-sys vs wrap-mupdf (D1), mlua shim in/out of v1 (D5).

Exit criteria: all four spikes green on CI + one real device; written ADRs for each decision.

### M1 — Emulator: "reads PDFs" (6–8 weeks)
- `ko-canvas` (1-bit + dither + ops) with property tests vs C oracle.
- `ko-font` (shaping FFI + glyph cache) + `Rendertext` port.
- `ko-ui` core: Widget/containers/UiManager (dirty-rect + refresh policy), Label, Button, List, Scrollable, dialog, title bar, footer.
- `ko-core`: settings (TOML + importer from `settings.reader.lua`), i18n (English + one more to prove pipeline), logging, datastorage paths.
- `ko-apps`: startup/quickstart, filemanager v0 (browse `/mnt/us`-equivalent, open, recent, sort).
- `ko-doc`: PDF via MuPDF: pages, TOC, metadata, page cache.
- Reader v0: page/scroll modes, paging gestures + keys, refresh behavior, night mode, font size, status/footer.
- Emulator app: window, e-ink sim, screenshot, event replay input.

**Exit: a macOS `.app` where you can browse files and read a PDF with gestures, e-ink refresh behavior, and correct text rendering (golden-diffed against Lua).**

### M2 — Reflowed documents (6–8 weeks)
- `ko-cre`: EPUB/FB2/TXT/MOBI/CBZ via CREngine C API; document settings (fonts, margins, justification, hyphenation, line spacing, column mode, header/footer, images), smooth scroll, page-turn modes, cover extraction, TOC.
- `ko-kopt`: reflowed PDF pipeline (k2pdfopt) incl. OCR (tesseract) path and its settings UI.
- Font management: bundled font subset, user font dir, CJK fallback (openlipclua island or user fonts — decision), font UI (port of `font_ui_fallbacks.lua` behavior).
- Dictionary basics (stardict/sdcv C binding) so reader dictionary lookups work end-to-end (full dictionary UX lands in M3).

**Exit: EPUBs and reflowed PDFs read as well as the Lua version (golden diff incl. reflow layout, which is deterministic per settings).**

### M3 — Reader feature parity (10–12 weeks)
- Notes/highlights (markup persistence = `readcollection`/annotation model), bookmarks (page + text), dogears, hinting, search (in-book + TOC), goto page/chapter, page map/bookmap widget, thumbnails, zoom, panning/cropping (reflow), style tweaks, user hyphenation, wiki/wikipedia/translator lookups, natural-light widget (if kept), screensaver, read-aloud? (no — out of scope unless trivial), statistics plugin moved here.
- `doccache` hardening: cache eviction, invalidation on doc change, resume positions (readhistory).
- Full i18n: all 50+ catalogs + RTL languages + keyboard layouts UI.
- Port the meaningful part of the `spec/` suite (geometry, rendertext layout, docsettings, settings, cache, gesture detector).

**Exit: a feature checklist (from the Lua manual) with ≥95% of reader features working, golden-diffed; a public "parity matrix" doc.**

### M4 — Core plugins (12 weeks, then long tail)
Port order (approx. by usage):
1. `profiles` (screen/font profiles — small, high value)
2. `calibre` (content server + library sync)
3. `kosync` (KOSync cloud; needs ZMQ? — check, or plain HTTPS to koreader.com API)
4. `newsdownloader` (RSS→EPUB)
5. `opds` (browse)
6. `coverbrowser` / `coverimage`
7. `bookshortcuts`, `autoturn`, `gestures`, `externalkeyboard`, `readtimer`, `keepalive`
8. `texteditor`, `vocabbuilder`, `japanese` (tree-sitter C binding), `wallabag`, `SSH`/`terminal` (dropbear island — maybe defer), `movetoarchive`, `exporter`, `systemstat`, `batterystat`, `qrclipboard`
- Each plugin: cargo feature + menu/settings entries + tests.
- **mlua shim** (if decided in): long-tail plugins (e.g. `httpinspector`, `docsettingtweak`) keep working on the Rust core.

### M5 — Kindle target (4–6 weeks, starts after M0/S1, finishes with M3)
- `ko-device::kindle`: fb + input via C drivers (einkfb/mxcfb + input.c), power/suspend/resume (wakeupmgr port), frontlight, HW-inversion, per-FW refresh tuning.
- Static musl build (aarch64 first; armv7 legacy if the community still needs it), LTO + strip, size budget vs current zip (expect similar: C engines dominate).
- Deployment: same user-app flow (`/mnt/us/koreader`, launcher script), legacy launchpad variant.
- On-device test matrix: PW3-class + one older kindle; e-ink refresh feel A/B vs current KOReader (full-refresh cadence, ghosting).
- Boot-time budget: KOReader users expect ~2–4 s to book on kindle; measure and optimize (mupdf/cre lazy-load, settings parse).

**Exit: signed-by-usability release candidate on real Kindles.**

### M6 — Hardening & release (ongoing)
- Differential golden suite in CI (headless, thousands of scripted sessions: open docs, scroll, turn pages, change settings, search, notes — frame-diffed).
- Perf benchmarks (startup, page-turn ms, memory RSS) vs Lua baseline, tracked over time.
- Docs: porting guide, plugin API guide, `PORTING.md` mapping Lua modules → Rust crates.
- Release: macOS `.app` (codesign optional), kindle zip + updater (the OTA manager `otamanager.lua` port), reproducible-builds attempt.
- v2 candidates: drop Lua entirely (incl. shim), pure-Rust canvas ops audit, Kobo/Android device impls, GPU-accelerated emulator preview.

---

## 8. Testing strategy (the parity engine)

KOReader already ships the tooling that makes differential testing feasible — reuse it:

1. **Golden-frame differential testing (primary)**
   - Record: run the *Lua* KOReader headless (emulator target) with scripted input via `base/ev_replay.py`; capture framebuffer dumps at defined points (after each event batch / refresh) + PNG screenshots.
   - Compare: run the *Rust* build with the identical script; capture the same points; diff 1-bit frames.
   - Tolerance policy: text/layout pages must be **pixel-identical** (same fonts, same shaping C libs, same dither → deterministic); raster-image pages allow a small Hamming distance (codec parity); failures triaged as rendering bug vs. intentional diff (tracked in a waiver list).
   - Script library: one per subsystem (reader paging, scroll, reflow layout, settings changes, filemanager navigation, TOC, notes, search, gestures).
2. **Ported unit tests**: `spec/` (15k LoC busted) → Rust tests for the logic-heavy modules (geometry, rendertext layout rules, gesture state machine, docsettings, settings migrations, cache).
3. **Property tests vs C oracle**: `ko-canvas` ops vs `blitbuffer.c`; font shaping vs current Lua pipeline.
4. **Fuzz/edge**: malformed documents (EPUB/PDF/CBZ), huge TOCs, Unicode torture strings, corrupted caches.
5. **CI**: macOS: build + golden suite (headless) + unit. `aarch64-unknown-linux-musl`: build + unit (no golden on CI without a device; on-device smoke via a scripted test mode that prints checksums).
6. **Manual A/B**: side-by-side Lua vs Rust on real Kindle for refresh feel, gestures, boot time — a weekly ritual until M6.

---

## 9. Risks & mitigations

| # | Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| 1 | Kindle fb/input from a new static binary doesn't work as expected (FW quirks, permissions) | Med | High | **S1 in week 1–2 of M0**; reuse the proven C drivers (don't rewrite fb/evdev); keep `koreader.sh`/launcher flow identical |
| 2 | CREngine/k2pdfopt C++ build/ABI friction from Rust | Low–Med | High | Don't touch their builds; bindgen only on the existing C surface; M0 spikes S2/S3 prove linkage early |
| 3 | Text layout divergence (CJK, RTL, fallbacks) breaks "pixel-identical" golden diffs | Med | Med | Same C shaping libs both sides; S4 spike; waivers for intentional diffs; `rendertext` port reviewed line-by-line |
| 4 | Plugin long tail balloons scope (48k LoC) | High | Med | Strict M4 ordering, feature flags, mlua shim as valve; parity matrix makes gaps explicit |
| 5 | E-ink "feel" regression (refresh cadence, ghosting, flashing) | Med | High (users will notice) | Port UiManager refresh policy verbatim; on-device A/B in M5/M6; golden suite includes refresh-mode assertions |
| 6 | "Rewrite in progress" — no shippable state for many months | Med | High | M1 ships a *usable* PDF reader on macOS at ~month 3; each milestone ends with a runnable binary; Lua version stays the reference, not abandoned |
| 7 | Static musl binary size / boot time on Kindle | Low | Med | C engines dominate size either way; LTO/strip; lazy-load mupdf/cre; boot benchmark from M5 |
| 8 | SDL3 vs winit ecosystem churn for the emulator | Low | Low | M0 spike decides; emulator is also a *test* target, golden harness doesn't depend on windowing |
| 9 | Solo-dev bus factor on a 2-year project | Med | High | ADRs + `PORTING.md` mapping from day 1; CI enforces; milestone binaries reduce coordination cost for future contributors |

---

## 10. Open questions (close in M0)

1. **Emulator windowing**: winit+softbuffer (preferred) vs sdl3 crate?
2. **MuPDF binding**: crates.io `mupdf-sys` vs wrapping `wrap-mupdf.c` (behavior-match)?
3. **mlua shim**: in for v1 (plugin continuity) or out (clean break)?
4. **CJK font path**: keep `openlipclua` island vs ship CJK fonts + standard fallback?
5. **Kindle matrix**: which FWs/models for v1 (suggest: PW3+ aarch64; PW2/legacy only if community pressure)?
6. **Settings format**: TOML vs JSON vs keep-Lua-tables-via-mlua (we say TOML + importer)?
7. **Djvu/pic formats**: same effort as PDF/EPUB in M1/M2, or defer DjVu to M3?

---

## 11. First two weeks (concrete)

- W1: create `koreader-rs` (private repo); workspace + CI (macOS + musl cross); vendor `base/` as submodule; `ko-sys` build.rs driving `base` CMake for `TARGET=emulator` and `TARGET=kindlehf`-equivalent; bindgen skeleton for mupdf + cre + freetype/harfbuzz.
- W1: Spike S2 (mupdf render) + S4 (shaping diff) — both pure-emulator, no device needed.
- W2: Spike S1 — borrow/flash a real Kindle; minimal Rust static binary using the C `input.c`/fb path; capture one touch event + one fb write; document FW gotchas in an ADR.
- W2: golden-harness v0 — script: "launch Lua emulator → open PDF sample → next page ×5 → screenshot at each step", automated diff report.
- End of W2: go/no-go on D1–D7; ADRs merged; M1 kickoff.

---

*Appendix: Lua→Rust module map to be maintained in `PORTING.md` during the port (module, status: unmapped/porting/done/dropped, Rust path, notes).*
