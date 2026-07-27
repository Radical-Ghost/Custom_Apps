# GRUB Theme Switcher

<p align="center">
  <img src="icon.png" width="128" alt="GRUB Theme Switcher Icon">
</p>

A simple GRUB theme picker for Linux. It scans installed GRUB themes, lets you select one using `fzf`, updates your GRUB configuration, and regenerates `grub.cfg` automatically.

---

## Requirements

- GRUB
- [`fzf`](https://github.com/junegunn/fzf)
- `sudo`
- `grub-mkconfig`

The script expects your GRUB themes to be stored in:

```text
/boot/grub/themes/
```

---

## Install

The script expects to live in:

```text
~/Custom_Apps/GRUB-Theme-Switcher/
```

Make it executable if necessary:

```bash
chmod +x ~/Custom_Apps/GRUB-Theme-Switcher/grub-theme-switcher
```

Run it directly:

```bash
~/Custom_Apps/GRUB-Theme-Switcher/grub-theme-switcher
```

Or bind it in Hyprland:

```ini
bind = SUPER SHIFT, G, exec, ~/Custom_Apps/GRUB-Theme-Switcher/grub-theme-switcher
```

---

## Usage

1. Launch `grub-theme-switcher`.
2. Select a GRUB theme using `fzf`.
3. Press <kbd>Enter</kbd>.
4. The selected theme is written to your GRUB configuration.
5. `grub.cfg` is regenerated automatically.

Press <kbd>Esc</kbd> to exit without making any changes.

---

## Theme Detection

The selector automatically scans:

```text
/boot/grub/themes/
```

Themes may be organized as either:

```text
theme-name/
└── theme.txt
```

or

```text
theme-name/
└── variant/
    └── theme.txt
```

Nested themes are displayed as:

```text
Theme (Variant)
```

The currently active theme is marked with:

```text
★
```

inside the selector.

---

## How it works

The script:

- Reads the current theme from:

```text
/etc/default/grub
```

- Scans all installed `theme.txt` files.

- Displays them in an `fzf` picker.

- Updates:

```text
GRUB_THEME="..."
```

inside:

```text
/etc/default/grub
```

- Regenerates:

```text
/boot/grub/grub.cfg
```

using:

```bash
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

A notification is displayed after the new theme has been applied.

---

## Customization

If your GRUB installation uses different locations, edit these variables near the top of the script:

```bash
THEME_DIR="/boot/grub/themes"
GRUB_CFG="/etc/default/grub"
```

---

## Notes

- Only the `GRUB_THEME` entry inside `/etc/default/grub` is modified.
- The script regenerates `grub.cfg` automatically after every change.
- If the selected theme is already active, the script exits without making any changes.
- Theme folders are detected automatically, so newly installed themes appear the next time you open the selector.