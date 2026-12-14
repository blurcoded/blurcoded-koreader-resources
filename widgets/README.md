# Widgets

Standalone, reusable Lua UI components meant to be `require`d from plugins or patches.

| Folder | Component |
|---|---|
| `icon-picker/` | Pick an icon from a set |
| `color-wheel/` | Color selection |
| `toast/` | Toast banners |
| `popup/` | Popups / dialogs |
| `slider/` | Sliders |
| `button/` | Buttons |
| `image-picker/` | Image file picker |

Each widget folder should contain the module (`<name>.lua`), a README with its API and a short usage example, and ideally have no dependencies beyond KOReader core (`ui/widget/*`).
