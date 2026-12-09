# Incremental "Oxidation" Plan — Rust islands in KOReader for performance

> Companion to `RUST_PORT_PLAN.md`. Goal: performance gains **in the existing codebase**,
> incrementally, with minimal modification. The Lua version stays the host and the
> differential oracle. Islands accumulate into the `ko-*` crates of the full port later.

---

## 1. The key insight: the FFI seam already exists

KOReader's architecture already isolates performance-critical work behind
`base/ffi/*.lua` modules that speak C (loaded into the single static `luajit`
binary on both emulator and Kindle). **Oxidation = adding Rust to that same
seam.** No new runtime, no embedding changes, no call-site changes:

```
   before:  Lua app  ──ffi.c──>  C libs (mupdf, freetype, blitbuffer, ...)
   after:   Lua app  ──ffi.c──>  C libs  +  Rust staticlibs ("islands")
```

Each island is a Rust crate compiled to `staticlib` (+ `cdylib` for the
dynamic mac build), linked into the existing `luajit` binary, exposing a
`#[no_mangle] extern "C"` API. The pure-Lua module it replaces becomes a
**~20-line facade**: same filename, same public API, internals delegate via
`ffi.C.ko_*`. Example: `frontend/ui/geometry.lua` is required by **96 files** —
the facade pattern means *all 96 stay untouched*.

Build integration is small:
- `base/Makefile.defs` / CMake already computes link flags for all C deps —
  add the Rust staticlibs there (a `build.rs`/`make` hook drives `cargo`).
- Kindle: Rust std built for the same musl targets the C toolchain uses
  (`aarch64-unknown-linux-musl` etc.) — the binary is already fully static.
- macOS emulator: same (single binary) or cdylib next to it.

**Runtime A/B switch**: KOReader has `userpatch.lua` — register an optional
early patch that swaps the Lua implementation for the island behind a
`G_reader_settings` flag (e.g. `perf.rust_geometry = true`). A regressed
island can be disabled on-device without a rebuild. Roll islands out per-user
the same way.

---

## 2. Design rules (violate these and you lose to boundary cost)

1. **Chunky calls.** One FFI call per text block / per cache operation with
   buffers in/out — never per-character or per-item. The LuaJIT↔C boundary +
   GC is exactly what we're removing.
2. **Pure functions first.** Islands that are pure (in → out) get free
   differential testing: generate random inputs in Lua, compare Lua vs Rust
   output, assert equality. Layout islands compare *rendered pixels* (same C
   font/shaping libs on both sides ⇒ deterministic).
3. **Keep the Lua API identical.** Facades only. No behavioral surprises —
   the 15k-line `spec/` suite keeps passing unmodified.
4. **Rust side**: `panic = "abort"`, no unwinding across FFI, no `Box`/arena
   leaks across the boundary (caller-allocated or returned-length patterns),
   `no_std`-friendly where possible to keep static build size sane.
5. **Measure before and after, per island, on both targets** (Step 0 infra).

---

## 3. Step 0 — Measurement infrastructure (1–2 weeks) *do this first*

There is no profiler in the current tree (the old `gears/profile.lua` is gone;
only `dbg.lua` debug guards remain). Without numbers, ordering is guesswork.

- **Scripted benchmark suite** driven by the existing `base/ev_replay.py`
  event-replay mechanism (headless emulator target), recording wall-clock at
  defined points via `os.clock()`/logger timestamps:
  | ID | Benchmark |
  |---|---|
  | B1 | Cold start: launch → book open → first page rendered |
  | B2 | Page turn ×N: reflowed EPUB / PDF / reflowed+OCR PDF |
  | B3 | Scroll burst (fast scroll 20 pages, settle) |
  | B4 | Settings load (realistic 200-entry `settings.reader.lua`) + save |
  | B5 | Filemanager: navigate 5k-book library, sort by title/author/date |
  | B6 | In-book search (100k-word doc, 10 queries) |
  | B7 | Open large EPUB (TOC + cover extraction) |
- **Runs on**: macOS (fast dev iteration) + one real Kindle (where the
  interpreter pain is visible). Store baselines in CI; every island PR must
  attach before/after for its relevant B*.
- **Plumbing proof**: one trivial island (e.g. `ko_geometry.rectUnion`)
  end-to-end on both targets, wired behind a `userpatch` toggle.

Exit: baseline table, CI tracking, proven island mechanism.

---

## 4. Where to start (ranked: gain ÷ change-risk)

### Tier 1 — warm-up islands (pure functions, trivially testable)
| Island | Replaces | Why | Effort |
|---|---|---|---|
| **`ko_geometry`** | rect math in `frontend/ui/geometry.lua` (96 require sites, facade-only change) | Runs **every frame** in UIManager flush (dirty-rect intersect/union/grow). Pure functions ⇒ differential tests are one-liners. Validates the whole mechanism. | 1–2 wks |
| **`ko_dirtymap`** | dirty-rect merge/scheduling in `uimanager.lua` flush path | Same per-frame cadence; pure rect algebra. | (fold into above) |
| **`ko_unicode`** | per-char loops in `frontend/languagesupport.lua` (276 LoC) | Search/bookmark/dictionary normalization does char-by-char Lua+FFI work. String in → string out. 2 require sites. | 1–2 wks |

### Tier 2 — the big startup win
| Island | Replaces | Why | Effort |
|---|---|---|---|
| **`ko_settings`** (Lua-aware) | the `dofile`/`loadfile` parsing in `luasettings.lua`, `luadefaults.lua`, `luadata.lua` + the deep-default-merge | **Every startup parses generated Lua files as code** — full Lua parse + JIT compile + table churn, incl. the elaborate `*Entry({...})` self-describing format (trivially structured: a sequence of function calls — a hand-rolled Rust parser is ~200 lines and strictly safer than `dofile`). Rust builds the settings table **natively via the Lua C API** (bind ~6 `lua_State` functions: newtable/setfield/pushnumber/pushstring/seti…) — same `G_reader_settings` object model, zero API change. This is the single largest measurable win on **Kindle cold start (B1/B4)**. | 2–4 wks |

### Tier 3 — steady-state hot path
| Island | Replaces | Why | Effort |
|---|---|---|---|
| **`ko_lru`** | `base/ffi/lru.lua` (pure-Lua double-linked-list LRU) | Sits on the **reflowed-document page path** (`credocument.lua`), `cache.lua`, filemanager sort. Table alloc + linked-list ops per tile access. Same tiny API (`new/get/set/del/flush`); Rust slab-backed LRU. 3 require sites. | 1 wk |
| **`ko_rendertext`** | layout orchestration in `frontend/ui/rendertext.lua` (321 LoC) | Per-word measurement + per-char shaping coordination in Lua over C (harfbuzz/freetype). Move the line-building loop to Rust: shaped runs in (already from C), line/position arrays out, one call per text block. Used by `textwidget`, `textboxwidget`, `bookmapwidget` — i.e. **menus, dialogs, filemanager lists, bookmap**: the always-visible text UI. Golden-test: rendered output must be pixel-identical (same C font libs). | 4–8 wks |

### Tier 4 — profile-driven, after Tiers 1–3
Whichever B* still shows Lua-bound time: likely candidates —
`sort.lua` comparison/metadata glue, xtext DOM manipulation (EPUB TOC/cover
extraction in `credocument`/`documentregistry`), `doccache.lua` glue around
ljsqlite3, `gesturedetector.lua` state machine (1,540 LoC — only if B3 says so),
filemanager dir-scan orchestration.

### Do NOT start here
- **CREngine (EPUB/FB2/MOBI typesetting), MuPDF (PDF), k2pdfopt, tesseract** —
  already C/C++; oxidising the Lua glue around them is Tier 3/4, but the
  engines themselves are the *ceiling*, not the problem.
- **Plugins** — 48k LoC of Lua *logic*, mostly cold (network, menu wiring).
- **HTTP/JSON** — lua-rapidjson + luasocket; not Lua-bound.
- **The UI widget tree itself** — retained-mode object churn is a rewrite-scale
  change, not an island-scale one. Defer to the full port.

---

## 5. Honest expectations

The Lua-bound fraction of a KOReader page turn is **not** the typesetter (that's
C++). Realistic, measured-after gains:

- **Kindle cold start (B1)**: settings island alone should cut Lua-side startup
  by a large slice of the interpreter phase; expect **20–50% wall-clock**
  improvement launch→book on mid-range Kindles (dominated by what remains:
  plugin load, font scan, first-page typeset).
- **Page turns (B2/B3)**: LRU + geometry + rendertext islands together: expect
  **10–30%** on the Lua-bound portion; less perceptible on fast Kindles, more on
  older ones.
- **Per-island**: 1.5–3× on the function itself (typical LuaJIT-interpreted
  loops vs Rust, minus boundary cost).
- macOS: absolute wins smaller (faster CPU, less JIT pressure) but the same
  bench suite tracks them.

If Step 0's numbers contradict these guesses, the numbers win — that's the
point of doing Step 0 first.

---

## 6. Testing per island

- **Differential unit tests** in `spec/` (busted): for each public function,
  N random/edge inputs, assert Rust output == Lua output (pure) or
  pixel-identical rendered frames (layout).
- **Golden-frame harness** (shared with `RUST_PORT_PLAN.md` §8): scripted
  sessions, framebuffer diff at defined points.
- **CI**: bench suite runs on every PR touching an island; regressions > noise
  floor block merge (noise floor calibrated in Step 0).
- **On-device**: weekly A/B on the Kindle matrix until Tier 3 is done.

---

## 7. Sequence & relationship to the full port

```
Step 0  (1–2 wks)  bench infra + trivial island plumbing, both targets
Tier 1  (2–4 wks)  geometry/dirtymap, unicode        ← pure functions
Tier 2  (2–4 wks)  settings parser (Lua C API)       ← biggest startup win
Tier 3  (6–10 wks) lru, rendertext                   ← steady-state wins
Tier 4  (ongoing)  profile-driven islands
```

Every island is a Rust crate with a defined C interface and a passing
differential suite — i.e. it **is** a `ko-*` crate from `RUST_PORT_PLAN.md`
(§5), just deployed in-place instead of in a new repo. Oxidation is therefore
not a detour from the full port: it's the port's foundation, de-risked
incrementally, shipping perf gains from month one.
