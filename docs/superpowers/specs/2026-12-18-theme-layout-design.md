# Theme layout translation — design

## Intent

RustCord already translates a Discord CSS theme's colours, fonts, wallpaper and
some class-based surfaces through `rencord::theme`. Its layout variables are
still reported as untranslatable layout warnings, so a theme such as
`system24` only changes colours in RustCord. This change reads the layout
variables that have a sensible native equivalent and applies them to RustCord's
own measurements.

Unsupported layout variables (for example `--app-margin` from Translucence and
`--server-listing-width` from NotAnotherAnimeTheme) keep warning: silently
ignoring them would make a theme look more translated than it is.

## Supported CSS variables

| Variable(s) | Native measurement | Default | Clamp |
|---|---|---|---|
| `--custom-app-top-bar-height`, `--top-bar-height` | Title bar height | 32 px | 24–48 px (also at least the window controls' height) |
| `--custom-channel-textarea-text-area-height`, `--chatbar-height` | Composer row height | 56 px | 40–96 px |
| `--gap` | Space between main panels and inset of the floating user panel | 0 px | 0–24 px |
| `--custom-guild-list-padding` | Top/bottom padding inside the server rail | 0 px | 0–32 px |
| `--custom-guild-list-width` | Server rail width | 72 px | 56–96 px |
| `--window-control-size` | Caption glyph box (and twice its size for the clickable button width) | 10 px glyph, 46 px button | glyph 8–18 px, button 24–46 px |
| `--window-controls-padding` | Right inset of the window buttons | 0 px | 0–16 px |
| `--dms-icon-svg-size` | Home / Direct Messages icon size inside its tile | 60 % (24/40 px) | 35–100 % or 8–48 px |

`--custom-guild-list-width` in midnight/system24 is
`calc(var(--guildbar-avatar-size) + ...)`, and `--guildbar-avatar-size` is a
Discord base variable that themes do not ship. The resolved expression is
therefore broken (`calc( + 12px * 2 + 2px * 2)`). The variable is still
consumed as supported, but the width falls back to RustCord's 72 px rail
instead of producing a warning.

Derived variables are resolved through the existing `var()`/`calc()` resolver.
`--custom-app-top-bar-height` and `--custom-channel-textarea-text-area-height`
take priority over their `--top-bar-height` / `--chatbar-height` sources when
both are present.

## Architecture

`rencord::theme::Translation` gains a `layout: Layout`.

- `Layout` is plain data (f32 pixels, small enums) with `Default` matching
  RustCord's current measurements, so themes without supported layout variables
  are unchanged.
- `Layout::applied: Vec<LayoutToken>` lists the translated measurements for the
  Settings theme report (label, CSS variable, applied value).
- Layout parsing lives next to the existing colour translator in
  `crates/rencord/src/theme.rs` and reuses `resolve()` / `eval_calcs()`.
- `layout_warnings` skips variables the layout parser consumed; everything else
  still warns.
- `apps/rustcord/src/style.rs`'s `Theme` carries a `Layout` (cloned from
  `Translation` in `apply_theme`). UI code reads `t.layout.*` instead of
  compile-time constants where a measurement is theme-controlled.

## UI consumers

- Title bar: height, window button width/padding, caption glyph scale.
- Server rail: width, top/bottom padding.
- Main panel layout: `--gap` insets the major panel surfaces and the floating
  user panel, and updates list bottom spacing. The gap strip is painted with
  the theme's spacing/secondary shade (`bg_secondary_alt`, transparent under a
  layered/wallpaper theme).
- Composer: row/button height and text-edit vertical margin.
- Home button: logo size from `dms_icon_size`, capped to the tile.
- Settings → Themes: new description text and a small "Layout from the theme"
  table after the colour table; warnings remain for unsupported variables.

## Non-goals

- Arbitrary CSS layout/positioning/`@container` rules.
- Hot-reloading or applying theme layout variables that have no native
  RustCord counterpart.
- Pixel-perfect reproduction of every Discord class rule in system24.
