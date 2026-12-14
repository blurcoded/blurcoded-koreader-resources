# Color palettes

> **Status:** plan only. Nothing is built yet.

Palettes for KOReader on a color e-ink screen (Kobo Libra Colour). They aren't tied to any one plugin.

## Goals

- Tap a color to copy its hex code, then paste it into the current text box or anywhere else.
- Apply several colors at once in plugins where a palette makes sense, e.g. a home screen whose widgets can each be a different color.

## How it's split

- **Palette data** lives here, in `color-palettes/`: one file per palette.
- **One palette widget** lives in `widgets/` and shows the palettes.
- Plugins only ever get colors back from the widget, so neither the data nor the widget needs to know about any particular plugin.

## File format

One Lua file per palette, e.g. `color-palettes/dusk.lua`. KOReader can load Lua directly, it's easy to edit by hand, and comments are allowed.

```lua
return {
  name  = "Dusk",
  colors = {                      -- order matters
    { name = "ink",   hex = "#1E1B2E" },
    { name = "rose",  hex = "#C8506A" },
    { name = "sage",  hex = "#6E9C7A" },
    { name = "sand",  hex = "#E3C9A0" },
  },
  roles = {                       -- optional labels for what each color is for
    background = "sand", accent = "rose", text = "ink", secondary = "sage",
  },
}
```

- **Hex strings (`#RRGGBB`) are the standard format.** They're what gets copied and pasted. Code converts them to KOReader's color type when it loads the palette.
- **`colors` is an ordered list.** A plugin can apply colors in order: widget 1 gets color 1, and so on. That works anywhere without setup.
- **`roles` is optional.** It labels colors (`background`, `accent`, `text`, `secondary`, ...). A plugin can match its own widgets to those labels, so a palette can be applied sensibly to a screen with several widgets.
- **File names** are lowercase and hyphenated, matching the palette's `name`.

## The palette widget

For now it only reads palettes. It doesn't create or edit them on the device; to add or change a palette, edit its file here and copy it over.

It does three things:

1. **Copy:** tap a color to copy its hex code to KOReader's clipboard and show a short "copied" banner (using the toast widget).
2. **Paste into the current text box:** if a text box is open, the chosen code goes straight in.
3. **Choose for a plugin:** a plugin opens the widget and gets back a single color, a list of colors, or the whole palette with its roles.

## Making palettes work on color e-ink

- Colors look paler on the device than on a computer screen, so use more saturated colors than look right on a monitor.
- Night mode inverts colors, so check each palette with it on.
- Make sure colors differ in brightness, not just hue, so they stay readable in grayscale or when faded.

## Installing

Copy palette files to `.adds/koreader/palettes/` on the device. The widget loads every `.lua` file in that folder.
