# VS Code -> Zed v0.2.0 & Ghostty Key Mapping Reference

A practical field reference for porting a VS Code color theme (`colors` + `tokenColors`) to [Zed Editor](https://zed.dev/schema/themes/v0.2.0.json) (`schema v0.2.0`) and [Ghostty](https://ghostty.org/docs/config/reference).

All mappings below match the deterministic exporter used to generate the presets in `./themes/`.

---

## 1. Core Surface, Chrome & Cursor Keys

| Role | VS Code (`colors`) | Zed v0.2.0 (`style`) | Ghostty (`config`) |
| --- | --- | --- | --- |
| Editor background | `editor.background` | `editor.background`, `background` | `background` *(falls back from `terminal.background`)* |
| Editor foreground | `editor.foreground` | `editor.foreground`, `text` | `foreground` *(falls back from `terminal.foreground`)* |
| Sidebar / panel bg | `sideBar.background` | `panel.background`, `surface.background` | — |
| Titlebar / chrome bg | `titleBar.activeBackground` | `title_bar.background`, `toolbar.background` | — |
| Elevated widget bg | `editorWidget.background` | `elevated_surface.background` | — |
| Borders | `editorGroup.border` / `sideBar.border` | `border`, `border.variant` | — |
| Muted text | `descriptionForeground` / `tab.inactiveForeground` | `text.muted`, `icon.muted` | — |
| Line numbers | `editorLineNumber.foreground` | `editor.line_number`, `editor.active_line_number` | — |
| Accent / focus | `focusBorder` / `button.background` | `text.accent`, `border.focused`, `players[0].cursor` | — |
| Cursor | `editorCursor.foreground` / `terminalCursor.foreground` | `players[0].cursor` | `cursor-color` (`cursor-text` = background) |
| Selection | `editor.selectionBackground` / `terminal.selectionBackground` | `players[0].selection` | `selection-background` *(must be opaque `#rrggbb`)* |

### Gotcha: Alpha Hex (`#rrggbbaa`) in Ghostty

VS Code routinely stores `editor.selectionBackground` and `terminal.selectionBackground` as 8-digit hex with alpha (e.g., `#f2a65a38`).
Ghostty expects 6-digit `#rrggbb` values for `selection-background`. Stripping the alpha channel naively turns a subtle translucent tint into a garish solid block—composite the foreground hex over the terminal background first:

```
out = round(fg * alpha + bg * (1 - alpha))
```

---

## 2. Terminal ANSI 16-Color Slots

| Index | VS Code (`colors`) | Zed v0.2.0 (`style`) | Ghostty (`config`) |
| --- | --- | --- | --- |
| 0 | `terminal.ansiBlack` | `terminal.ansi.black` | `palette = 0=#rrggbb` |
| 1 | `terminal.ansiRed` | `terminal.ansi.red` | `palette = 1=#rrggbb` |
| 2 | `terminal.ansiGreen` | `terminal.ansi.green` | `palette = 2=#rrggbb` |
| 3 | `terminal.ansiYellow` | `terminal.ansi.yellow` | `palette = 3=#rrggbb` |
| 4 | `terminal.ansiBlue` | `terminal.ansi.blue` | `palette = 4=#rrggbb` |
| 5 | `terminal.ansiMagenta` | `terminal.ansi.magenta` | `palette = 5=#rrggbb` |
| 6 | `terminal.ansiCyan` | `terminal.ansi.cyan` | `palette = 6=#rrggbb` |
| 7 | `terminal.ansiWhite` | `terminal.ansi.white` | `palette = 7=#rrggbb` |
| 8 | `terminal.ansiBrightBlack` | `terminal.ansi.bright_black` | `palette = 8=#rrggbb` |
| 9 | `terminal.ansiBrightRed` | `terminal.ansi.bright_red` | `palette = 9=#rrggbb` |
| 10 | `terminal.ansiBrightGreen` | `terminal.ansi.bright_green` | `palette = 10=#rrggbb` |
| 11 | `terminal.ansiBrightYellow` | `terminal.ansi.bright_yellow` | `palette = 11=#rrggbb` |
| 12 | `terminal.ansiBrightBlue` | `terminal.ansi.bright_blue` | `palette = 12=#rrggbb` |
| 13 | `terminal.ansiBrightMagenta` | `terminal.ansi.bright_magenta` | `palette = 13=#rrggbb` |
| 14 | `terminal.ansiBrightCyan` | `terminal.ansi.bright_cyan` | `palette = 14=#rrggbb` |
| 15 | `terminal.ansiBrightWhite` | `terminal.ansi.bright_white` | `palette = 15=#rrggbb` |

---

## 3. Git / Diagnostic Status Keys (VS Code -> Zed)

| Role | VS Code (`colors`) | Zed v0.2.0 (`style`) |
| --- | --- | --- |
| Added / created | `gitDecoration.addedResourceForeground` | `created`, `version_control.added` |
| Modified | `gitDecoration.modifiedResourceForeground` | `modified`, `version_control.modified` |
| Deleted / error | `gitDecoration.deletedResourceForeground` / `errorForeground` | `deleted`, `error`, `version_control.deleted` |
| Conflict / warning | `gitDecoration.conflictingResourceForeground` | `conflict`, `warning` |
| Info / hint | `terminal.ansiBlue` / `focusBorder` | `info`, `hint` |

---

## 4. TextMate `tokenColors` Scopes -> Zed `syntax` Keys

VS Code uses TextMate scopes (`tokenColors[].scope`), while Zed uses tree-sitter highlight capture names (`themes[].style.syntax`).

| Zed `syntax` Key | Primary VS Code TextMate Scopes | Recommended Fallback |
| --- | --- | --- |
| `comment`, `comment.doc` | `comment`, `punctuation.definition.comment` | `text.muted` *(italic)* |
| `keyword` | `keyword`, `keyword.control`, `storage.type` | accent |
| `operator` | `keyword.operator` | `keyword` |
| `string` | `string`, `string.quoted` | `created` (green) |
| `string.escape`, `string.regex` | `constant.character.escape`, `string.regexp` | `type` |
| `number`, `boolean`, `constant` | `constant.numeric`, `constant.language` | `warning` (yellow/amber) |
| `function`, `function.method` | `entity.name.function`, `support.function` | `info` (blue) |
| `type`, `constructor` | `entity.name.type`, `entity.name.class`, `support.type` | `terminal.ansi.cyan` |
| `property`, `attribute` | `variable.other.property`, `meta.object-literal.key`, `entity.other.attribute-name` | `function` |
| `variable` | `variable`, `variable.other` | `editor.foreground` |
| `variable.special` | `variable.parameter` | `property` |
| `tag` | `entity.name.tag` | `keyword` |
| `punctuation`, `punctuation.bracket` | `punctuation` | `text.muted` |
| `title` | `markup.heading`, `entity.name.section` | `function` *(weight 700)* |

---

## Online Conversion & Customization

If you want to paste an existing VS Code JSONC theme (with comments and trailing commas), tune contrast/hue in OKLCH, run a 19-check WCAG 2.1 AA audit, or package a `.vsix` without `vsce`:

- Interactive studio: [ThemeForge](https://suyuelab.com/themeforge/?ref=gh_themeforge_repo)
- VS Code -> Zed v0.2.0 converter: [suyuelab.com/vscode-theme-to-zed-converter/](https://suyuelab.com/vscode-theme-to-zed-converter/?ref=gh_themeforge_repo)
- VS Code -> Ghostty config converter: [suyuelab.com/vscode-theme-to-ghostty-config/](https://suyuelab.com/vscode-theme-to-ghostty-config/?ref=gh_themeforge_repo)
