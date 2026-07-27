# SDDM Theme Switcher

<p align="center">
  <img src="icon.png" width="128" alt="SDDM Theme Switcher Icon">
</p>

This folder does **not** contain the SDDM Theme Switcher itself.

The switcher is provided by the **Qylock** project and should be used from its original installation directory.

---

## Install

Clone the Qylock repository:

```bash
git clone https://github.com/Darkkal44/qylock.git ~/.local/share/qylock
```

The relevant structure should look like:

```text
~/.local/share/qylock/
├── sddm.sh
├── themes/
├── ...
```

---

## Launch

Run the switcher directly from the Qylock directory:

```bash
~/.local/share/qylock/sddm.sh
```

Or create a launcher that points to:

```text
~/.local/share/qylock/sddm.sh
```

---

## Notes

- This repository only provides the application icon and launcher.
- The actual SDDM Theme Switcher is maintained by the Qylock project.
- Keeping the script inside the Qylock directory ensures all required themes and supporting files remain in their expected locations.