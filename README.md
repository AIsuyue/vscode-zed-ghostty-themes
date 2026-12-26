# vscode-zed-ghostty-themes

[![Open ThemeForge Studio](https://img.shields.io/badge/Live_Studio-ThemeForge-2563eb?style=for-the-badge)](https://suyuelab.com/themeforge/?ref=gh_themeforge_repo)
[![VS Code to Ghostty](https://img.shields.io/badge/Converter-VS_Code_%E2%86%92_Ghostty-0f172a?style=for-the-badge)](https://suyuelab.com/vscode-theme-to-ghostty-config/?ref=gh_themeforge_repo)
[![VS Code to Zed](https://img.shields.io/badge/Converter-VS_Code_%E2%86%92_Zed_v0.2.0-0f172a?style=for-the-badge)](https://suyuelab.com/vscode-theme-to-zed-converter/?ref=gh_themeforge_repo)
[![License: MIT](https://img.shields.io/badge/License-MIT-10b981?style=for-the-badge)](./LICENSE)

Five MIT-licensed, WCAG 2.1 AA-verified developer color themes packaged identically for **VS Code / Cursor**, **Zed Editor (`schema v0.2.0`)**, and **Ghostty**, plus a practical [VS Code -> Zed & Ghostty key mapping cheat sheet](./MAPPING.md).

Built to solve a small, recurring annoyance: keeping the exact same palette and contrast across your editor and terminal without hand-porting VS Code keys, Zed tree-sitter syntax captures, and Ghostty's opaque ANSI/selection config.

**Online studio (free, client-side, zero login):** [**Open ThemeForge**](https://suyuelab.com/themeforge/?ref=gh_themeforge_repo) — drop any raw VS Code JSONC theme (`//` & `/* */` comments and trailing commas handled cleanly), auto-fix WCAG 2.1 AA contrast in OKLCH, and export `.vsix` (preserving imported keys, or 120 keys for built-in presets), Zed `v0.2.0`, and Ghostty config locally.

![ThemeForge 14-second interactive workflow: JSONC import to WCAG AA auto-fix and Zed v0.2.0 / Ghostty export](./assets/themeforge-en-demo-14s.gif)

---

## Before & After: 1-Click OKLCH WCAG 2.1 AA Auto-Fix

Import any raw VS Code JSONC theme (with comments and trailing commas), audit low-contrast pairs, auto-fix to WCAG 2.1 AA in perceptual OKLCH space, and export to `.vsix`, Zed v0.2.0, and Ghostty locally:

![ThemeForge before and after WCAG 2.1 AA auto-fix comparison](./assets/themeforge-before-after-split.png)

---

## Presets Included

Every preset passes **19/19 WCAG 2.1 AA** contrast checks (editor text, syntax tokens, UI chrome, and terminal ANSI slots).

| Preset | Mode | Bg / Fg | Min / Avg Contrast | VS Code | Zed v0.2.0 | Ghostty |
| --- | --- | --- | --- | --- | --- | --- |
| **Obsidian Amber** | Dark | `#13161b` / `#e4e7ed` | `5.20:1` / `11.04:1` | [JSON](./themes/vscode/obsidian-amber-color-theme.json) | [JSON](./themes/zed/obsidian-amber.json) | [Config](./themes/ghostty/obsidian-amber) |
| **Nordic Fjord** | Dark | `#1d232c` / `#e1e7f0` | `5.25:1` / `9.70:1` | [JSON](./themes/vscode/nordic-fjord-color-theme.json) | [JSON](./themes/zed/nordic-fjord.json) | [Config](./themes/ghostty/nordic-fjord) |
| **Tokyo Dusk** | Dark | `#161824` / `#dfe4f7` | `5.29:1` / `10.30:1` | [JSON](./themes/vscode/tokyo-dusk-color-theme.json) | [JSON](./themes/zed/tokyo-dusk.json) | [Config](./themes/ghostty/tokyo-dusk) |
| **Forest Moss** | Dark | `#181d1a` / `#e1e5dc` | `5.31:1` / `10.13:1` | [JSON](./themes/vscode/forest-moss-color-theme.json) | [JSON](./themes/zed/forest-moss.json) | [Config](./themes/ghostty/forest-moss) |
| **Paper & Ink** | Light | `#fbf9f5` / `#23252a` | `5.30:1` / `8.77:1` | [JSON](./themes/vscode/paper-ink-color-theme.json) | [JSON](./themes/zed/paper-ink.json) | [Config](./themes/ghostty/paper-ink) |

---

## Quick Install

### Zed Editor

Copy any file from `themes/zed/` into Zed's local themes directory:

```bash
mkdir -p ~/.config/zed/themes
cp themes/zed/obsidian-amber.json ~/.config/zed/themes/
```

Then open the Theme Selector in Zed (`Cmd/Ctrl + K`, `Cmd/Ctrl + T`) and choose **Obsidian Amber**.

### Ghostty

Copy any file from `themes/ghostty/` into Ghostty's themes directory:

```bash
mkdir -p ~/.config/ghostty/themes
cp themes/ghostty/obsidian-amber ~/.config/ghostty/themes/
```

Add the theme name to `~/.config/ghostty/config`:

```ini
theme = obsidian-amber
```

### VS Code / Cursor

The files in `themes/vscode/` are standard 120-key VS Code theme definitions (`colors` + `tokenColors`). You can either:

1. Drop them into a local theme extension folder (`~/.vscode/extensions/<your-theme>/themes/`) with a minimal `package.json`, **or**
2. Open the preset in [ThemeForge](https://suyuelab.com/themeforge/?ref=gh_themeforge_repo) and download an install-ready `.vsix` locally in your browser (no `vsce` or login required), then run:

```bash
code --install-extension obsidian-amber.vsix
# or for Cursor:
cursor --install-extension obsidian-amber.vsix
```

---

## Key Mapping Cheat Sheet

Porting your own VS Code theme to Zed or Ghostty? See [MAPPING.md](./MAPPING.md) for:

- Core UI chrome & cursor mappings (`editor.*`, `sideBar.*`, `titleBar.*`)
- Full 16-slot ANSI terminal palette mapping
- TextMate `tokenColors` scopes -> Zed v0.2.0 tree-sitter `syntax` keys
- Alpha-compositing note for converting VS Code `#rrggbbaa` selections into opaque Ghostty `#rrggbb`

---

## Online Preview, OKLCH Tuning & Custom Conversion

All presets in this repository were generated from [ThemeForge](https://suyuelab.com/themeforge/?ref=gh_themeforge_repo), a free client-side studio (zero login, zero upload) where you can:

- Import any existing VS Code JSONC theme and convert it to [Zed v0.2.0](https://suyuelab.com/vscode-theme-to-zed-converter/?ref=gh_themeforge_repo) or [Ghostty](https://suyuelab.com/vscode-theme-to-ghostty-config/?ref=gh_themeforge_repo)
- Adjust global lightness, chroma, hue shift, and warmth in OKLCH
- Run a 19-point WCAG 2.1 AA contrast audit with one-click minimal-shift auto-fix
- Export VS Code JSON, installable `.vsix`, Zed JSON, and Ghostty config in one click

---

## License

[MIT](./LICENSE) — free to copy, fork, bundle, and remix.
