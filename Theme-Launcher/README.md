# Theme Launcher

<p align="center">
  <img src="icon.png" width="128" alt="Theme Launcher Icon">
</p>

A centralized launcher for all of the theme utilities in this repository. It presents a single `fzf` menu from which you can launch the Cursor Switcher, Live Wallpaper Picker, GRUB Theme Switcher, Lockscreen Selector, or SDDM Theme Switcher.

---

## Requirements

- [`fzf`](https://github.com/junegunn/fzf)
- Bash

The following applications should already be installed in the expected locations:

```text
~/Custom_Apps/
├── Cursor-Switcher/
├── Grub-Theme-Switcher/
├── Live-Wallpaper/
├── Lockscreen-Selector/
└── SDDM-Theme-Switcher/
```

The SDDM Theme Switcher is launched from:

```text
~/.local/share/qylock/sddm.sh
```

---

## Install

The launcher expects to live in:

```text
~/Custom_Apps/Theme-Launcher/
```

Make it executable if necessary:

```bash
chmod +x ~/Custom_Apps/Theme-Launcher/theme-launcher
```

Run it directly:

```bash
~/Custom_Apps/Theme-Launcher/theme-launcher
```

Or bind it in Hyprland:

```ini
bind = SUPER, T, exec, ~/Custom_Apps/Theme-Launcher/theme-launcher
```

---

## Usage

Launch the script and select one of the available utilities:

- 🖱 Cursor Theme
- 🖼 Live Wallpaper
- 💻 GRUB Theme
- 🔒 Lockscreen
- 🖥 SDDM Theme

Press <kbd>Enter</kbd> to launch the selected utility or <kbd>Esc</kbd> to exit.

---

## Create a Terminal Command

You can launch the Theme Launcher from anywhere by adding it to your shell's `PATH`.

### Fish

Add this to `~/.config/fish/config.fish`:

```fish
fish_add_path ~/Custom_Apps/Theme-Launcher
```

Reload Fish:

```fish
source ~/.config/fish/config.fish
```

---

### Bash

Add this to `~/.bashrc`:

```bash
export PATH="$HOME/Custom_Apps/Theme-Launcher:$PATH"
```

Reload Bash:

```bash
source ~/.bashrc
```

---

### Zsh

Add this to `~/.zshrc`:

```zsh
export PATH="$HOME/Custom_Apps/Theme-Launcher:$PATH"
```

Reload Zsh:

```zsh
source ~/.zshrc
```

---

### Any Terminal Emulator

Terminal emulators such as Kitty, Alacritty, Ghostty, WezTerm, GNOME Terminal, Konsole, Foot, or Warp all use your shell's `PATH`.

Once you've completed one of the steps above, simply run:

```bash
theme-launcher
```

from any terminal.

---

## Notes

- The launcher simply starts the selected utility—it does not modify any configuration itself.
- Each utility remains independent and can still be run directly.
- New utilities can be added by editing the `case` statement inside `theme-launcher`.