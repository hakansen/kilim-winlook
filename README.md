# kilim-winlook

**English** · [Türkçe](README.tr.md)

Components for [kilim](https://github.com/Tuntii/kilim), the GUI framework of the [iyi](https://iyi.dev) language, that make a window look like one of Windows' own: Segoe UI at 9 pt, the user's accent colour, light and dark mode. With a grouped table and a tray icon. Windows only.

This is not an official part of kilim, which runs on Windows without it.

| Light | Dark |
|---|---|
| ![The gallery, light](docs/light.png) | ![The gallery, dark](docs/dark.png) |

A whole program made with them: [Port Killer in iyi](https://github.com/hakansen/port-killer-iyi).

## Use

In your project, with iyi 0.22.0:

```powershell
iyi get github.com/hakansen/kilim-winlook
iyi get github.com/tuntii/kilim
```

The typeface goes before the window, the look after it:

```crystal
module main

import github.com/tuntii/kilim
import github.com/tuntii/kilim/kilim/widget::{Widget}
import github.com/hakansen/kilim-winlook/ui/button::{button, ButtonVariant}
import github.com/hakansen/kilim-winlook/ui/card::{card}
import github.com/hakansen/kilim-winlook/ui/windows::{use_segoe_ui, look_native}

use_segoe_ui
win = Kilim.window("App", 400, 240, Kilim.column([
  card("Hello", [button("Delete", ButtonVariant::Destructive) { nil }] of Widget),
] of Widget, padding: 24))
look_native(win, 400, 240)
win.run
```

`iyi run gallery.iyi` here shows them all.

| Module | What it has |
|---|---|
| `ui/windows` | `use_segoe_ui`, `look_native`, `to_corner`, `first_instance?`, `accent` |
| `ui/theme` | `theme(accent, extra_rules)`, the light and dark colours |
| `ui/tray` | `Tray.new(win, ico, tip)`, `.item(text) { }`, `.separator`, `.on_click =`, `.notify(title, text)`, `.remove` |
| `ui/table` | `table(columns, rows, on_select, on_action)`, `.fill(rows, groups)`, `.selected`, `.on_group_action =`, `.sort_by(i)` |
| `ui/dialog` | `dialog(win.ui, title, content, action:, cancel:, destructive:) { true }`; stays open while the block returns `false` |
| `ui/icon` | `icon_button(REFRESH, "Refresh") { }`, `search_box("Search")`, from Segoe MDL2 Assets |
| `ui/input` | `input(label, placeholder, hint:, mask:)`, `.text`, `.complete?`, `.error = "..."` |
| `ui/money` | `money_input(label, hint:, currencies:, on_change:)`, `.amount` in the smallest unit, `.currency` |
| `ui/button`, `ui/badge`, `ui/card` | `button(text, variant, small:, disabled:) { }`, `badge(text, variant)`, `card(title, children, description:)` |

Masks and amounts are kilim's own mask field, with a label, an error and a list of currencies around it. The window's icon, on top and taskbar button are kilim's too: `win.icon`, `win.on_top`, `taskbar: false`.

Give a cell its number when its text would sort wrongly: `cell("₺1,250", 1250.0)`. A column can be `bold:`, `muted:` or `right:`. `on_action` puts a ✕ at the end of each row.

## Limits

- A screen reader reads the table's headings but not its rows.
- The table's columns cannot be resized with the mouse, and one row is selected at a time.
- Text is sorted in Turkish order: ç after c, ı before i.
- The window is drawn at 0.8 of kilim's scale to get 9 pt text, so sizes in your own style rules are 0.8 as large.
- Tried on Windows 10 only.

## Tests

```powershell
iyi test test
```

## Thanks

[kilim](https://github.com/Tuntii/kilim) by Tuntii and [iyi](https://github.com/iyilang/iyi) by Serdar Doğruyol and contributors, both Apache-2.0.

## License

[MIT](LICENSE)
