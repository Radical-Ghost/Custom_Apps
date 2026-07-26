# Cursor Switcher

A small Hyprland cursor-theme picker. It uses `fzf` to choose a cursor theme, applies the choice immediately, and updates your Hyprland startup commands so the selection is restored after login.

## Requirements

- Hyprland, including `hyprctl`
- [`fzf`](https://github.com/junegunn/fzf)
- `awk` and `notify-send` (normally supplied by standard Linux packages)
- A Hyprland startup file at `~/.config/hypr/hyprland/execs.lua`

## Install

The script currently expects this repository to live at:

```text
~/Custom_Apps/Cursor-Switcher
```

Make the launcher executable if needed:

```bash
chmod +x ~/Custom_Apps/Cursor-Switcher/cursor-switch
```

Run it directly, or bind it to a Hyprland key:

```bash
~/Custom_Apps/Cursor-Switcher/cursor-switch
```

Example binding:

```ini
bind = SUPER, C, exec, ~/Custom_Apps/Cursor-Switcher/cursor-switch
```

## Usage

1. Run `cursor-switch`.
2. Search for a theme with `fzf` and press <kbd>Enter</kbd>.
3. The script runs `hyprctl setcursor <theme> 32` immediately.
4. It replaces (or appends) the cursor command in `~/.config/hypr/hyprland/execs.lua` so the theme is applied at startup.

Press <kbd>Esc</kbd> to cancel without changing anything.

## Included themes

- Camellya-Red
- Camellya-White
- Cantarella
- Cartethyia
- Furina
- Jinshi
- Mavuika
- Phoebe
- Shorekeeper
- SpaceCore-Blue
- SpaceCore-Purple
- SpaceCore-Red
- Zani

Each theme includes an `index.theme` file and its cursor files in `themes/<theme>/cursors/`.

## Add a theme

Place an Xcursor-compatible theme under `themes/`:

```text
themes/
└── MyTheme/
    ├── index.theme
    └── cursors/
```

It will appear automatically the next time you run the picker. The directory name must match the cursor theme name you want Hyprland to apply.

## Customize the paths or size

At the top of [`cursor-switch`](./cursor-switch), change these values if your files live elsewhere:

```bash
ICON_DIR="$HOME/Custom_Apps/Cursor-Switcher/themes"
EXECS="$HOME/.config/hypr/hyprland/execs.lua"
```

The cursor size is currently `32`. Change both occurrences of `32` in the script if you prefer another size.

## Notes

- The script rewrites only lines in `execs.lua` that contain `hyprctl setcursor`; if none are found, it appends a startup cursor command.
- It creates `execs.lua.tmp` in the same directory during the update, then atomically moves it into place.
- Ensure your `execs.lua` is valid Lua before running the script.
