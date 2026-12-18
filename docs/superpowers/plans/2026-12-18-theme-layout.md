# Theme Layout Translation Implementation Plan

> Work inline on branch `rencord-theme-layout`; test each step before moving on.

**Goal:** Translate supported CSS layout variables into native RustCord layout measurements instead of only emitting layout warnings.

**Spec:** `docs/superpowers/specs/2026-12-18-theme-layout-design.md`

## Tasks

- [ ] **Task 1 — Translator layout data and parsing** (`crates/rencord/src/theme.rs`)
  - Add `Layout`, `LayoutToken`, `IconSize`, `BackgroundFit` and defaults matching current RustCord measurements.
  - Add length/percent parsing using `resolve()` + `eval_calcs()` with safe clamping and fallbacks.
  - Consume supported variables in `layout_warnings`; keep unsupported ones warning.
  - Add unit tests: system24-like variable set (11 warnings consumed, values applied), clamping, invalid/missing derived width fallback, icon/background parsing, unsupported warnings preserved.

- [ ] **Task 2 — Thread layout through `Theme`**
  - Add `pub layout: rencord::theme::Layout` to `Theme` (`apps/rustcord/src/style.rs`), initialized in `preset`.
  - In `apply_theme` (`apps/rustcord/src/app.rs`), copy `report.layout` into `self.theme.layout`.

- [ ] **Task 3 — Apply measurements in UI**
  - Title bar height, window control width/padding/glyph scale (`ui/mod.rs`).
  - Server rail width and top/bottom padding (`ui/mod.rs`, `ui/sidebar.rs`).
  - Main panel gap margins + gap paint + floating user panel inset (`ui/mod.rs`).
  - Composer height and text margin (`ui/chat.rs`).
  - Home/DMs icon size (`ui/home_button.rs`, `ui/sidebar.rs`).

- [ ] **Task 4 — Settings report and i18n**
  - Update Themes description text.
  - Show applied layout tokens table in theme report.
  - Update `en-US.json` / `es-ES.json` strings.

- [ ] **Task 5 — Verification**
  - `cargo test -p rencord`
  - `cargo build -p rustcord`
  - Launch an isolated test instance (`RUSTCORD_KEEP_OTHERS`) with system24 theme and inspect title bar, rail padding, gaps, home icon, composer, window controls, and Settings report via windows-mcp.
  - Commit changes on `rencord-theme-layout` (WASM merge fix already committed separately).
