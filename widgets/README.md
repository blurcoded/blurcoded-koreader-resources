# Widgets

Standalone, reusable Lua UI components, kept here as one shared library.

They are not installed on their own. When a plugin needs a widget, a patch for that plugin copies or bundles it in. This folder is the one master copy; update widgets here first, then refresh the patches that use them.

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
