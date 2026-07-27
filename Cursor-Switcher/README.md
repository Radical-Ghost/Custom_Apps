# Cursor Switcher

<p align="center">
  <img src="icon.png" width="128" alt="Cursor Switcher Icon">
</p>

A small Hyprland cursor-theme picker. It uses `fzf` to choose a cursor theme, applies the selection immediately, and updates your Hyprland environment so the chosen cursor is restored automatically after every login.

---

## Requirements

- Hyprland
- `hyprctl`
- [`fzf`](https://github.com/junegunn/fzf)
- `notify-send`
- `awk`
- Cursor themes installed in:

```text
~/.icons/
```

- End-4's Lua-based Hyprland configuration (or another configuration using `env.lua`).

---

## Install

The script expects to live in:

```text
~/Custom_Apps/Cursor-Switcher/
```

Make it executable if necessary:

```bash
chmod +x ~/Custom_Apps/Cursor-Switcher/cursor-switch
```

Run it directly:

```bash
~/Custom_Apps/Cursor-Switcher/cursor-switch
```

Or bind it in Hyprland:

```ini
bind = SUPER, C, exec, ~/Custom_Apps/Cursor-Switcher/cursor-switch
```

---

## Usage

1. Launch `cursor-switch`.
2. Select a cursor theme using `fzf`.
3. Press <kbd>Enter</kbd>.
4. The cursor changes immediately.
5. The selected theme is written to:

```text
~/.config/hypr/hyprland/env.lua
```

so it is automatically restored on the next login.

Press <kbd>Esc</kbd> to exit without making any changes.

---

## How it works

The script:

- Reads every cursor theme from:

```text
~/.icons/
```

- Applies the selected theme immediately using:

```bash
hyprctl setcursor <theme> 32
```

- Updates the following entries inside:

```text
~/.config/hypr/hyprland/env.lua
```

```lua
hl.env("XCURSOR_THEME", "Theme")
hl.env("HYPRCURSOR_THEME", "Theme")
```

If either entry is missing, it is automatically added.

---

## Customization

If your files are stored elsewhere, edit these variables near the top of the script:

```bash
ICON_DIR="$HOME/.icons"
ENV_LUA="$HOME/.config/hypr/hyprland/env.lua"
```

The cursor size is currently set to **32**. Change both occurrences of `32` in the script to use another size.

---

## Notes

- The script preserves the rest of `env.lua` and only updates the cursor-related `hl.env()` entries.
- A temporary file (`env.lua.tmp`) is created during the update before replacing the original.
- Your cursor themes must be valid Xcursor themes installed under `~/.icons`.