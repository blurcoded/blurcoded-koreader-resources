# Patches

KOReader *user patches* — Lua files dropped into `koreader/patches/` and run at startup.

- `koreader/` — standalone patches that modify KOReader itself.
- `plugins/<plugin>/` — patches that modify an existing third-party plugin.

## Conventions

- Filename: `<priority>-<short-name>.lua`, e.g. `2-hide-status-bar-clock.lua`. KOReader runs patches in order; the leading number sets the priority (see KOReader's user-patches docs for what each early number means).
- Start each file with a header comment: what it does, KOReader version tested, plugin + version (if any), author, date.
- One concern per patch where possible.
