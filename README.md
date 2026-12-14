# blurcoded-koreader-resources

Resources, patches, and other things I want to easily access for use in KOReader on my KLC. Plugins are not my own; patches are my own. Developed with the assistance of Claude Code.

Includes fonts, sleep screens, icons, color palettes, Lua patches and reusable widgets.

> **Status:** early setup. Most folders are empty placeholders for now.

## Layout

```
.
├── fonts/                     # Typefaces, one folder per family (+ license)
│   ├── display/
│   ├── sans/
│   ├── serif/
│   └── mono/
├── sleep-screens/             # Screensaver images
│   ├── opaque/                #   full-bleed images
│   └── transparent/           #   PNG overlays with alpha
├── icons/                     # Icon sets
│   ├── full-sets/             #   KOReader + plugins, complete
│   ├── koreader-only/         #   KOReader built-in icons only
│   └── koreader-plus-plugins/ #   KOReader + specific plugins
├── color-palettes/            # Palettes (format TBD)
├── patches/                   # KOReader user patches (Lua)
│   ├── koreader/              #   standalone patches to KOReader itself
│   └── plugins/               #   patches to existing plugins
│       ├── simpleui/
│       ├── zenos/
│       ├── cyber-ui/
│       ├── bookshelf/
│       ├── bookends/
│       └── aleph/
├── widgets/                   # Reusable Lua UI components for plugins
│   ├── icon-picker/
│   ├── color-wheel/
│   ├── toast/
│   ├── popup/
│   ├── slider/
│   ├── button/
│   └── image-picker/
└── docs/                      # Install notes, device tips
```

Each folder has its own README with conventions for what goes in it.

## Installing things on the device

Paths are relative to the Kobo's root (`/mnt/onboard/` when connected over USB).

| Resource | Where it goes |
|---|---|
| Fonts | `fonts/` (Kobo-wide) or `.adds/koreader/fonts/` |
| Sleep screens | Any folder; point KOReader's *Screen → Sleep screen → Wallpaper* setting at it |
| Color palettes | `.adds/koreader/palettes/` |
| Icons | `.adds/koreader/icons/` (files override built-ins by name) |
| Patches | `.adds/koreader/patches/` — restart KOReader to apply |
| Widgets | Bundled inside the plugin/patch that uses them |

Exact paths can vary by install method — check before copying.

## Conventions

- **Folder names:** lowercase, hyphenated (`cyber-ui`, `image-picker`).
- **Patches:** `<priority>-<short-name>.lua`, with a header comment noting what it does and the KOReader / plugin version it was tested on.
- **Plugin patches:** go in `patches/plugins/<plugin>/`. New plugin → new folder.
- **Third-party assets:** always include the original license and a source link.

## Licensing

- My own work (patches, widgets, palettes): [MIT](LICENSE).
- Third-party fonts, icons and images are **not** covered by the MIT license. They keep their original licenses, which are included in each item's folder.

## Credits

KOReader: <https://github.com/koreader/koreader>. Plugin authors are credited in each plugin's patch folder.
