
# Dual Monitor via Sunshine and Moonlight

A complete guide to setting up and running a smooth, 60fps wireless or wired extended secondary monitor to a Windows laptop. This guide covers using either a **Linux (Hyprland)** or **Windows** machine as the main host PC.

---

## Requirements

**The Client (2nd Monitor):**
*   **Client PC:** A laptop running Windows.
*   **Software:** [Moonlight Streaming Client](https://moonlight-stream.org/).

**The Host PC (Choose Your OS):**
*   **Linux Host:** Running Hyprland (Wayland), with `sunshine` installed.
*   **Windows Host:** Running Windows, with Sunshine and [IddSampleDriver](https://github.com/georgeTheGeek/IddSampleDriver) installed.

---

## Phase 1: Client Setup (Windows Laptop)

Regardless of what your main PC runs, you need to prepare the laptop to act as the viewer.

1.  Download the Windows installer from [moonlight-stream.org](https://moonlight-stream.org/).
2.  Install and launch **Moonlight**.
3.  Click the **Add PC manually** button (the computer icon with a plus sign).
4.  Enter your Host PC's IP address (e.g., `10.0.0.1` for a direct Ethernet cable, or your local Wi-Fi IP).
5.  Moonlight will display a **4-digit PIN**. Leave this screen open.

---

## Phase 2: Host Setup

Follow the section that matches your main desktop PC.

### Option A: Linux Host (Hyprland)

**1. Clone or Download the Repository**
Clone the repository or download the ZIP file, then navigate into the project directory:

```bash
git clone https://github.com/Radical-Ghost/Custom_Apps
cd "Dual Monitor Setup"

```

**2. Make Scripts Executable and Add to PATH**
Grant execution permissions to all script files in the directory:

```bash
chmod +x dual-monitor-setup start-dual-monitor stop-dual-monitor

```

If you are using the **fish** shell, add the directory to your path so you can run the commands from anywhere:

```bash
fish_add_path ~/Custom_Apps/Dual\ Monitor\ Setup/

```

---

**3. First-Time Setup**
Run the initial setup script:

```bash
dual-monitor-setup

```

> **Note:** The setup script automatically configures Sunshine, creates the `HEADLESS-1` virtual monitor, and starts the Sunshine server in the background. You do not need to run `start-dual-monitor` separately after completing the first-time setup.

---

**4. Workspace Management (Hyprland Config)**
For cleaner window management, lock workspaces 1–5 to your primary laptop screen (`eDP-1`) and workspaces 6–10 to the secondary virtual screen (`HEADLESS-1`). Add the following rules to your Hyprland configuration (e.g., inside `custom/rules.lua`):

```lua
hl.workspace_rule({ workspace = "1", monitor = "eDP-1", default = true })
hl.workspace_rule({ workspace = "2", monitor = "eDP-1" })
hl.workspace_rule({ workspace = "3", monitor = "eDP-1" })
hl.workspace_rule({ workspace = "4", monitor = "eDP-1" })
hl.workspace_rule({ workspace = "5", monitor = "eDP-1" })

hl.workspace_rule({ workspace = "6", monitor = "HEADLESS-1", default = true })
hl.workspace_rule({ workspace = "7", monitor = "HEADLESS-1" })
hl.workspace_rule({ workspace = "8", monitor = "HEADLESS-1" })
hl.workspace_rule({ workspace = "9", monitor = "HEADLESS-1" })
hl.workspace_rule({ workspace = "10", monitor = "HEADLESS-1" })

```

---

**5. Daily Usage**

After the initial setup, you only need to run these commands whenever you want to toggle your second monitor:

* **To Start:** Run `start-dual-monitor` to create the `HEADLESS-1` screen and start Sunshine.
* **To Stop:** Run `stop-dual-monitor` to close Sunshine and remove the virtual display when you are finished.


---

### Option B: Windows Host

**1. Install Virtual Display Driver**
Download and install **IddSampleDriver** on your Windows host PC. This forces Windows to create a headless/virtual monitor device.

**2. Configure Sunshine**

1. Open the **Sunshine Web UI** on your Windows host: `https://localhost:47990`
2. Log in and navigate to the **Audio/Video** tab.
3. Under **Display Id** or **Output Name**, select your newly created virtual monitor.
4. Set **Maximum Bitrate** to `0` (this allows Moonlight to manage high-quality bandwidth).
5. Untick **Stream Audio** if you do not want system audio to stream to the laptop.
6. Click **Save** and restart the Sunshine server via the Troubleshooting tab or by restarting the Windows service.

---

## Phase 3: Pair and Connect

1. On your Host PC, open the Sunshine Web UI (`https://localhost:47990`).
2. Navigate to the **PIN** tab.
3. Type in the **4-digit PIN** that Moonlight is currently displaying on your laptop.
4. Once paired, click the newly unlocked PC icon in Moonlight and select **Desktop**.

Your host PC's virtual monitor will load on the laptop as a crisp, low-latency extended display!

> **Shortcut:** Press `Ctrl + Alt + Shift + Q` in Moonlight on the laptop to safely quit the stream at any time.

---

## Configuration & Troubleshooting

If your stream appears compressed, blurry, or laggy, ensure your settings match:

* **Maximum Bitrate (Sunshine):** Must be set to `0`. If set to a resolution like 1080, it will choke the bandwidth to 1 Mbps.
* **Video Bitrate (Moonlight):** Click the Settings Gear in Moonlight. Set between **30–50 Mbps** (crank to 80+ Mbps if using a direct Ethernet cable).
* **Resolution (Moonlight):** Match your laptop screen's actual native physical resolution (e.g., `1080p` or `1366x768`).
* **Networking:** Using a physical Ethernet cable connection directly between the two devices entirely eliminates latency, stuttering, and frame drops compared to Wi-Fi.

```

```