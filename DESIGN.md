# Design notes

The popup is a small utility, so the styling aims for calm and readable over decorative.

**Idea.** Every collected item is a spreadsheet row on its way to Google Sheets. Rows are numbered in tabular monospace, URLs are set in monospace, and the single accent color is an emerald green that nods to Sheets.

## Tokens (`popup.css` `:root`)

| Role | Light | Dark |
|---|---|---|
| Ground | `#f5f6f8` | `#101318` |
| Surface | `#ffffff` | `#171b21` |
| Ink | `#141820` | `#e9ecf0` |
| Muted | `#5b6472` | `#9ba4b1` |
| Line | `#e3e6eb` | `#262c35` |
| Accent | `#0e7a4f` | `#3cc48a` |
| Danger | `#c2352b` | `#f07468` |

Dark mode follows the system `prefers-color-scheme` setting.

## Type

- UI: Segoe UI Variable / system sans. Body 13px, secondary 12px, smallest label 10.5px (uppercase, tracked).
- Data: system monospace (Cascadia Mono, Consolas) for URLs, row numbers and counts.

## Shape and motion

- Radius: 6px small controls, 8px buttons and rows, 12px cards, 16px dialogs.
- One ease, `cubic-bezier(.2,.7,.2,1)`, 140ms for state changes.
- Primary controls lift 1px on hover and settle on press. Selected rows get an accent bar that grows in from the center.
- Dialogs fade and rise 8px. Toasts slide up from the footer.
- Everything is reduced to near-instant under `prefers-reduced-motion`.

## Components

- **Header:** icon, name, one-line purpose, Shortcuts button, item count.
- **Tabs:** segmented control (Link Collector / Repeater).
- **Actions:** Copy All (primary), Copy & Clear (secondary), Clear (danger outline).
- **Settings card:** shuffle mode, Randomize and Copy Selected on top; blank-row switch and selection controls below.
- **Rows:** custom checkbox, row number, value + type label, copy and delete icon buttons.
- **Dialogs:** clear confirmation (danger) and keyboard shortcuts (definition lists grouped by keyboard and right-click menu).
- **In-page notice** (`content.js`): dark pill, bottom right, with an accent dot. It resets inherited page styles with `all: initial` so host sites cannot restyle it, and inverts in dark mode.
