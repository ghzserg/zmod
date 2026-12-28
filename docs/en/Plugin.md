# Plugins in Z-Mod

Any user can create and connect their own plugin to **zmod**.

Plugins included with Z-Mod:

1. [Recommend](https://github.com/ghzserg/recommend) - Settings recommended for immediate use after installing the mod.
2. [G28_tenz](https://github.com/ghzserg/g28_tenz) – Z-axis parking using load cells
3. [Nopoop](https://github.com/ghzserg/nopoop) - Maximum waste reduction by ninjamida
4. [TimeLapse](https://github.com/ghzserg/timelapse) - Moonraker Timelapse
5. [Notify](https://github.com/ghzserg/notify) - Receive notifications in Telegram and more than 100 other services
6. [Spaghetti](#spaghetti) - Local camera-based print failure (spaghetti) detection

External plugins not developed by the Z-Mod author.

1. [Bambufy](https://github.com/function3d/bambufy/blob/master/README_ru.md) - Compatible with Bambu Studio, improves feed tower control, provides accurate time and material consumption estimates, reduces waste, supports Mainsail, quick color changes, and advanced printing features. CANNOT BE USED WITH THE NATIVE SCREEN.
2. [lessWaste](https://github.com/Hrybmo/lessWaste/blob/master/README_ru.md) - a fork of Bambufy
3. [Dryer](https://github.com/pantata/dryer) - Drying filament via heated bed
4. [IFS Jacker](https://github.com/ninjamida/ifs_jacker_plugin) - Plugin to support the [IFS Jacker hardware mod](https://github.com/ninjamida/ifs-jacker), for auto-detection of available channel count and Klipper integration for fans / LEDs / sensors connected via an IFS Jacker
5. [HelixScreen](https://github.com/prestonbrown/helixscreen) - an alternative screen implementation
6. [QuickSwap](https://github.com/ninjamida/quickswap-5x) - Plugin for faster color changing on AD5X
7. [Flook32](https://github.com/ghzserg/flook32_plugin) - Plugin for connecting the [Flook32](https://github.com/schreider/flook32) dryer [En](https://github.com/ghzserg/flook32)
8. [Print Handy](https://github.com/catduckgnaf/print-handy) - Bambu Handy for every printer: paste a model link in Discord, Telegram or Matrix and it slices, matches your Spoolman spools, asks before printing, watches the camera for spaghetti and roasts your model.
9. ~~Zmod AFC Lite~~ - removed and replaced by built-in [AFC](/Global/#afc) support.
10. [Telegram Notify](https://github.com/mlengle/telegram_notify/blob/main/Readme.md) - Telegram print notifications without the Apprise library: start, finish, error, pause, progress, camera snapshot and Z-Mod messages. Saves about 5 MB of Moonraker memory compared to notify. Do not enable together with notify.
11. [Rivet](https://github.com/lDOCI/rivet) — an alternative screen for AD5M, AD5M Pro and AD5X
12. [VDS Sync](https://github.com/EdenNelson/vds-sync) - FlashForge VDS dryer on the Creator 5 / 5 Pro: sets each dryer chamber's material on the native screen from the filament in its tools (recommended temperature and time), plus dryer status and control from Klipper. Setting the material never starts drying. [Setup](C5PRO.md#vds)

To enable the repository of external plugins, run the command `PLUGINS`.

---

## Plugin Management

**Enable plugin:**
```gcode
ENABLE_PLUGIN name=g28_tenz
```
— downloads the plugin and restarts Klipper on success.

**Disable plugin:**
```gcode
DISABLE_PLUGIN name=g28_tenz
```

---

## PLUGINS

Displays the plugin management menu.

<img width="849" height="838" alt="{9D0BE78C-816B-4F22-B3F1-8FC678AD8977}" src="../../images/a23b06e2-abe3-4ff0-93c7-079d2d057e1b.png" />

In this menu you can enable, disable and completely remove additional plugins.

- Left column (activation): click to enable or disable the plugin.
    - Green button — the plugin is active.
    - Gray button — the plugin is disabled.
- Right column (updates): enables or disables automatic updates via Moonraker.
    - UPDATE: ON — updates are enabled.
    - UPDATE: OFF — updates are disabled.

**How to completely remove a plugin:**

If you no longer need a plugin, make both of its buttons gray (disable the plugin itself and its updates), press SAVE (MOONRAKER RESTART), and then reboot the printer. The system will automatically delete its folder from `mod_data/plugins/`.

---
## Spaghetti

[Spaghetti](https://github.com/ghzserg/zmod_spaghetti/blob/main/README.md) is an experimental print failure detector based on PrintGuard Standard and Light models. The neural network runs on the printer itself, without cloud processing or an external computer.

Supported printers: AD5X, Creator 5 / Creator 5 Pro, and AD5M / AD5M Pro with upgraded RAM. At least **200 MiB of physical RAM** (excluding swap), an enabled camera and plugin version v0.1.14 or later are required. Standard AD5M / AD5M Pro with 128 MiB cannot run the detector. Both models have been tested on an AD5M with RAM upgraded to 256 MB.

**Installation:**

1. In Fluidd, run `PLUGINS`, enable updates for spaghetti and save the settings (SAVE).
2. Install spaghetti using Fluidd's update manager.
3. Reboot the printer from Fluidd's power menu. The detector starts automatically and creates its configuration file on first launch.

**Configuration:** open `mod_data/spaghetti/spaghetti.conf` in Fluidd's Configuration section.

```ini
enable = 1
light = 0
interval = 3
threshold = 0.75
consecutive = 3
gcode = _SPAGHETTI_DETECTED
```

`light = 0` selects Standard (default, including when omitted); `light = 1` selects Light (since [v0.1.21](https://github.com/ghzserg/zmod_spaghetti/releases/tag/v0.1.21)). Only the selected model is loaded into memory, and it is unloaded when not printing. Both models use the same configured threshold, consecutive frame count and interval.

Images are analyzed only while printing, by default every 3 seconds on AD5X and Creator 5 / Pro and every 10 seconds on AD5M / Pro. On AD5M / Pro, an `interval` below 5 is adjusted to 10. If analysis takes longer than the interval, the next image is captured immediately after completion. A snapshot is saved whenever the risk reaches 0.75; three consecutive frames at or above this threshold trigger a print pause and notifications (if notification plugins are configured). For logging and snapshots only, set `gcode =`. The `PAUSE=0` parameter is no longer supported.

With Spaghetti v0.1.23 and Z-Mod with the `SPAGHETTI` macro, detection opens a dialog: **OK** closes it; **Ignore until the end of printing** also disables analysis until completion or cancellation. Both leave printing paused; use RESUME/CANCEL. Ignore survives pause, resume, reload and temporary connection failures.

- `SPAGHETTI DO=START` — Start.
- `SPAGHETTI DO=STOP` — Stop.
- `SPAGHETTI DO=RESTART` — Full restart (allowed while paused, prohibited while printing).
- `SPAGHETTI DO=RELOAD` — Reload configuration or start service.
- `SPAGHETTI DO=IGNORE` — Ignore current print.

After saving settings, run `SPAGHETTI DO=RELOAD` in the Fluidd/Mainsail console. With `enable = 0` the process exits; with `enable = 1` a stopped service starts. Invalid configuration leaves previous settings active.

Logs (five files, rotated at 1 MiB) and alarm snapshots (`alerts/`) are stored in `mod_data/log/spaghetti/`. Snapshots are not deleted automatically. Update the plugin only when not printing, and reboot after updating.

**Choosing a model.** Preliminary measurements during printing on an AD5M with 256 MB RAM showed about 4.4 s per frame and 33.7 MiB PSS for Standard, and about 2.0 s and 25.3 MiB PSS for Light after the first frame. Light is approximately 2.2 times as fast and uses 25% less memory (PSS). Measurement conditions were not strictly identical; the 200 MiB RAM minimum remains unchanged for both models.

In a test of 39 timelapses (17,654 frames) with the default ROIs, a threshold of 0.75 and three consecutive frames, both models raised an alarm on 5 of 6 failed prints. Standard raised no false alarms on 33 successful prints; Light raised alarms on 4 of 33. In the Creator 5 group, Light detected both failures and Standard detected one; neither raised false alarms on 9 successful prints. Standard is recommended by default. Initially test Light without automatic pausing; the sample is small and does not guarantee performance on other prints.

The detector can miss failures and trigger false alarms; it does not replace print supervision.

[Detailed description and options](https://github.com/ghzserg/zmod_spaghetti/blob/main/README.md).

---

## Installing Classic Klipper Plugins with Python Modules

For classic Klipper plugins that work with Python modules (e.g., [klipper-led_effect](https://github.com/julianschill/klipper-led_effect)), a special installation process is required that involves creating a symbolic link to the Klipper module.

### Example: Installing led_effect

`led_effect` is a plugin for controlling WS2812 RGB LED strips through Klipper.

**Step 1: Clone the repository**

Run these commands in the chroot environment:

```bash
# For AD5M:
chroot /data/.mod/.zmod/
# For AD5X:
chroot /usr/data/.mod/.zmod/

# Same for all models:
cd /opt/config/mod_data/plugins/
git clone https://github.com/julianschill/klipper-led_effect.git
```

**Step 2: Add an entry to the Moonraker config**

In the file `mod_data/user.moonraker.conf`, add the following section:

```ini
[update_manager led_effect]
type: git_repo
channel: stable
path: /opt/config/mod_data/plugins/klipper-led_effect
origin: https://github.com/julianschill/klipper-led_effect.git
is_system_service: False
primary_branch: master
```

**Step 3: Create a symbolic link to the Klipper module**

Create a symbolic link to connect the module to Klipper:

```bash
exit
# Native Klipper
ln -s /opt/config/mod_data/plugins/klipper-led_effect/src/led_effect.py /usr/prog/klipper/klippy/extras/led_effect.py
# Klipper 14
ln -s /opt/config/mod_data/plugins/klipper-led_effect/src/led_effect.py /usr/data/zmod/klipper/klippy/extras/led_effect.py
```

Replace:

- `klipper-led_effect` with your plugin's folder name
- `led_effect.py` with the module name (may differ depending on the plugin)

**Step 4: Restart Klipper**

After creating the symbolic link, you need to restart Klipper using the restart button in the Fluidd/Mainsail web interface.

### Important Notes

> **The module must be compatible with your Klipper version**
> Ensure that the plugin version is compatible with your installed Klipper version.

---
## Creating Your Own Plugin

Plugin example: https://github.com/ghzserg/g28_tenz
(In all examples below, the name `g28_tenz` is used — replace it with your plugin’s name.)

---

### Adding a Plugin

In the file
```mod_data/user.moonraker.conf```
add the following section:

```ini
[update_manager g28_tenz]
type: git_repo
channel: dev
path: /root/printer_data/config/mod_data/plugins/g28_tenz
origin: https://github.com/ghzserg/g28_tenz.git
is_system_service: False
primary_branch: main
```

- **Plugin path**: `/root/printer_data/config/mod_data/plugins/g28_tenz`
- **Source**: `https://github.com/ghzserg/g28_tenz.git`

> Stable plugins may be included in the zmod distribution, but are updated and maintained by their respective authors.

---

### Installation Script

After calling `ENABLE_PLUGIN`, the file `install.sh` will be executed automatically.

After calling `DISABLE_PLUGIN`, the file `uninstall.sh` will be executed automatically.

### Update Script

When the Update Manager updates the plugin, `update.sh` will be executed automatically if it exists.

### Single-language Plugin
Must contain the file:
```
g28_tenz.cfg
```
All functionality goes inside this file.

### Multi-language Plugin
Files are placed in language-specific subdirectories:
```
en/g28_tenz.cfg
ru/g28_tenz.cfg
de/g28_tenz.cfg
...
```

All output strings must be escaped, for example:
```gcode
RESPOND PREFIX="info" MSG="===Cutting the filament==="
```

---

#### Translation

Translations are stored in the `translate/` directory in files like `de.csv`:

```csv
Cutting the filament;Schneiden des Filaments
```

Format:
```
English phrase;Translation in target language
```

To generate language files, run:
```bash
./Make.sh
```
The script will create the required directories and `.cfg` files.
