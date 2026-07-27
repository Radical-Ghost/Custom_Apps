# Live Wallpaper

<p align="center">
  <img src="icon.png" width="128" alt="Live Wallpaper Icon">
</p>

A simple live wallpaper picker for Hyprland. It uses `fzf` to choose a video, stops the currently running wallpaper, and starts the selected one using `mpvpaper`.

---

## Requirements

- Hyprland
- [`fzf`](https://github.com/junegunn/fzf)
- [`mpvpaper`](https://github.com/GhostNaN/mpvpaper)
- `notify-send`

The script expects your wallpapers to be stored in:

```text
~/Pictures/Wallpapers/Live/
```

---

## Install

The script expects to live in:

```text
~/Custom_Apps/Live-Wallpaper/
```

Make it executable if necessary:

```bash
chmod +x ~/Custom_Apps/Live-Wallpaper/live-wallpaper
```

Run it directly:

```bash
~/Custom_Apps/Live-Wallpaper/live-wallpaper
```

Or bind it in Hyprland:

```ini
bind = SUPER, W, exec, ~/Custom_Apps/Live-Wallpaper/live-wallpaper
```

---

## Usage

1. Launch `live-wallpaper`.
2. Select a video using `fzf`.
3. Press <kbd>Enter</kbd>.
4. The current wallpaper is stopped.
5. The selected wallpaper starts immediately.

Press <kbd>Esc</kbd> to exit without making any changes.


will automatically appear in the picker.

---

## How it works

The script:

- Scans:

```text
~/Pictures/Wallpapers/Live/
```

for supported video files.

- Displays them in an `fzf` picker.

- Stops any existing `mpvpaper` instance.

- Starts the selected wallpaper using:

```bash
mpvpaper -o "no-audio loop" <monitor> <video>
```

A notification is displayed after the wallpaper has been applied.

---

## Customization

If your wallpapers or monitor are different, edit these variables near the top of the script:

```bash
VIDEO_DIR="$HOME/Pictures/Wallpapers/Live"
MONITOR="eDP-1"
```

You can also modify the `mpvpaper` options to enable audio or use different playback settings.

---

## Notes

- Only one `mpvpaper` instance is kept running.
- Existing wallpapers are stopped before the new one is launched.
- The script starts `mpvpaper` in the background so it continues running after the selector exits.
- New wallpapers appear automatically the next time you open the picker.