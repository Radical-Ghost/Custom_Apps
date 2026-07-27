# Lockscreen Selector

<p align="center">
  <img src="icon.png" width="128" alt="Lockscreen Selector Icon">
</p>

A simple lockscreen-theme picker for Hyprland. It lets you switch between the default End-4 lockscreen and installed Qylock themes using `fzf`, updates your `hypridle` configuration, and restores the selected lockscreen automatically.

---

## Requirements

- Hyprland
- `hypridle`
- [`fzf`](https://github.com/junegunn/fzf)
- `notify-send`
- `sed`
- Qylock installed
- Quickshell Lockscreen installed

The script expects the following locations:

```text
~/.local/share/qylock/themes/
~/.local/share/quickshell-lockscreen/lock.sh
~/.config/hypr/hypridle.conf
```

---

## Install

The script expects to live in:

```text
~/Custom_Apps/Lockscreen-Selector/
```

Make it executable if necessary:

```bash
chmod +x ~/Custom_Apps/Lockscreen-Selector/select.sh
```

Run it directly:

```bash
~/Custom_Apps/Lockscreen-Selector/select.sh
```

Or bind it in Hyprland:

```ini
bind = SUPER, L, exec, ~/Custom_Apps/Lockscreen-Selector/select.sh
```

---

## Usage

1. Launch `select.sh`.
2. Choose a lockscreen using `fzf`.
3. Press <kbd>Enter</kbd>.
4. The selected lockscreen is applied immediately.
5. `hypridle` is restarted automatically.

Press <kbd>Esc</kbd> to exit without making any changes.

---

## Supported Lockscreens

The selector automatically includes:

- End-4 Default
- Every theme found in:

```text
~/.local/share/qylock/themes/
```

Themes are detected automatically.

---

## How it works

When **End-4 Default** is selected:

- Restores End-4's original lock command inside:

```text
~/.config/hypr/hypridle.conf
```

When a **Qylock** theme is selected:

- Saves the selected theme to:

```text
~/.config/qylock/theme
```

- Updates the lock command inside:

```text
~/.config/hypr/hypridle.conf
```

to use:

```text
~/.local/share/quickshell-lockscreen/lock.sh
```

Finally, the script restarts:

```text
hypridle
```

so the change takes effect immediately.

---

## Customization

If your files are stored elsewhere, edit these variables near the top of the script:

```bash
THEMES="$HOME/.local/share/qylock/themes"
HYPRIDLE="$HOME/.config/hypr/hypridle.conf"
QYLOCK="$HOME/.local/share/quickshell-lockscreen/lock.sh"
QYCONFIG="$HOME/.config/qylock/theme"
```

---

## Notes

- The script automatically discovers newly installed Qylock themes.
- Only the `$lock_cmd` entry inside `hypridle.conf` is modified.
- End-4's original lock command is preserved and can be restored at any time by selecting **End-4 Default**.
- Theme names are formatted automatically to improve readability in the selector.