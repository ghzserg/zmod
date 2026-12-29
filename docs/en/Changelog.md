# Changelog

- [Version History](#version-history)
    - [Version 1.7.9](#version-179)
    - [Version 1.7.8](#version-178)
    - [Version 1.7.7](#version-177)
    - [Version 1.7.6](#version-176)
    - [Version 1.7.5](#version-175)
    - [Version 1.7.4](#version-174)
    - [Version 1.7.3](#version-173)
    - [Version 1.7.2](#version-172)
    - [Version 1.7.1](#version-171)
    - [Version 1.7.0](#version-170)
    - [Version 1.6.6](#version-166)
    - [Version 1.6.5](#version-165)
    - [Version 1.6.4](#version-164)
    - [Version 1.6.3](#version-163)
    - [Version 1.6.2](#version-162)
    - [Version 1.6.1](#version-161)
    - [Version 1.6.0](#version-160)
    - [Version 1.5.4](#version-154)
    - [Version 1.5.3](#version-153)
    - [Version 1.5.2](#version-152)
    - [Version 1.5.1](#version-151)
    - [Version 1.5.0](#version-150)
    - [Version 1.4.3](#version-143)
    - [Version 1.4.2](#version-142)
    - [Version 1.4.1](#version-141)
    - [Version 1.4.0](#version-140)
    - [Version 1.3.1](#version-131)
    - [Version 1.3.0](#version-130)
    - [Version 1.1.2](#version-112)
    - [Version 1.1.1](#version-111)
    - [Version 1.1.0](#version-110)
    - [Version 1.0.5](#version-105)
    - [Version 1.0.4](#version-104)
    - [Version 1.0.0](#version-100)
    - [Version 0.2.4](#version-024)
    - [Version 0.2.3](#version-023)
    - [Version 0.2.2](#version-022)
    - [Version 0.2.1.1](#version-0211)
    - [Version 0.2.1](#version-021)
    - [Version 0.2.0](#version-020)
    - [Version 0.1.8](#version-018)
    - [Version 0.1.7](#version-017)
    - [Version 0.1.6](#version-016)
    - [Version 0.1.5](#version-015)
    - [Version 0.1.4](#version-014)
    - [Version 0.1.3](#version-013)
    - [Version 0.1.1](#version-011)
    - [Version 0.0.9-fix](#version-009-fix)
    - [Version 0.0.9](#version-009)

---

## Version History

### Version 1.7.9 { #version-179 }

* AD5X: support for firmware 3.1.9
* AD5M / AD5M Pro: added [RUNOUT_LEN](Global.md#runout_len) instead of the 30-second delay. Filament runout pauses on sparse infill when possible.
* C5 / C5 Pro: automatic filament replacement on runout takes place on sparse infill when possible.
* Printers running stock Klipper offer to switch to Z-Mod Klipper after initial setup is complete.
* C5 / C5 Pro: The console correctly reports which Klipper version is in use.
* Z-Mod Printer Agent correctly identifies printer models from OrcaSlicer’s built-in Flashforge profiles.
* After detecting a defect, [Spaghetti](Plugin.md#spaghetti) pauses printing and offers to disable detection for the rest of the current print. Resume printing manually. Requires Spaghetti v0.1.23.
* `SPAGHETTI DO=RELOAD` applies Spaghetti v0.1.23 settings without restarting the running detector.
* C5 / C5 Pro without the stock screen: tool changes preserve the acceleration restored by the macro.
* GuppyScreen 0.1.63: starting a print from the display opens the print status screen as soon as the start is confirmed. After completion or cancellation, the Print tab returns to the home screen.
* C5 / C5 Pro without the stock screen: `M104` and `M109` without a `T` parameter target the installed tool’s heater, even when the command includes a comment.
* If a plugin is missing, the message explains how to open the plugin manager with `PLUGINS`.
* Fixed connections through Z-Mod Link after updating Moonraker.
* Fixed the include order in `printer.cfg`: `plugins.cfg` loads after the other configuration files, and `user.cfg` loads last.
* C5 / C5 Pro: stock-screen filament types from PAHT-CF onwards are identified correctly instead of shifted or shown as PLA. Added default temperatures for PAHT-CF, BVOH, ASA-CF, ASA-GF, ABS-GF, PPA-CF and PPS-CF. If S-PAHT through TPU-64D were saved to slots without the stock screen, select them again after updating.
* AD5X now supports [Rivet](System.md#display_off) with IFS controls.
* C5 / C5 Pro: the [vds_sync](C5PRO.md#vds) plugin in the plugin catalog: sets the FlashForge VDS dryer's chamber materials on the native screen from the filament in the tools. By @EdenNelson
* Added [`BELT_WARMUP`](Calibrations.md#belt_warmup) to run belt warm-up moves after tensioning. The macro is available in the calibrations section of Fluidd and Mainsail.
* Z-Mod Printer Agent 0.1.15 matches user filament presets to spools by Spoolman ID. In OrcaSlicer 2.5.4, synchronize filaments manually first.
* Z-Mod Printer Agent 0.1.16 requests the OrcaSlicer tools permission at registration on builds that support the API.
* Fluidd 1.39.0: the AFC spool selection dialog opens before printing even if the file metadata has yet to load.
* Fluidd 1.39.0: the file browser uses pagination, with 50 files per page by default.
* Fluidd 1.39.0: fixed file uploads and downloads when Moonraker requires login.
* Moonraker: scripts calling Klipper commands over HTTP must use `POST`. Status queries still support `GET`.

### Version 1.7.8
18.12.2026

#### Highlights

* **Added [Spaghetti](Plugin.md#spaghetti) — local print failure detection with automatic pause and Standard/Light selection (at least 200 MiB RAM).**
* **Created the experimental [Z-Mod Printer Agent](OrcaSlicer.md) for OrcaSlicer: [automatic G-code setup](OrcaSlicer.md#automatic-g-code-setup), [print submission and filament mapping](OrcaSlicer.md#printing), [printer control](OrcaSlicer.md#printer-control).**
* **Added [CANCEL](Main.md#cancel) on the new Klipper: immediate heater shutdown, cancellation of temperature waits, print preparation, printing and bed mesh calibration. The cancel buttons in Fluidd, Mainsail and GuppyScreen use the new mechanism.**
* **Reworked power-loss print recovery (`ZRESTORE`), including tool and height restoration.**
* **Faster MD5 verification for G-code and 3MF, including reprints of extracted 3MF jobs when verification is enabled.**
* **Fast KAMP reads first-layer bounds from 3MF metadata or the `ZMOD_BOUNDS` G-code header without scanning the entire file.**
* **C5 / C5 Pro: Experimental [eMMC expansion](System.md#expand_emmc) from 10 GB (`EXPAND_EMMC`).**
* **C5 / C5 Pro: Added extruder dock calibration (`CALIBRATE_DOCK`), also available from the Tune tab in GuppyScreen.**
* **AD5X: Added a [purge volume test for color changes](AD5X.md#ifs_purge_test) (`IFS_PURGE_TEST`).**

#### Z-Mod

* Support for stock firmware 2.0.2 (C5 / C5 Pro).
* Fixed MIDI playback failing to start on printers with a broken library link.
* AD5X / C5 / C5 Pro: Fixed incorrect note pitches during MIDI playback.
* Fixed a Klipper startup error caused by a stale configuration reference after interrupted plugin removal.
* AD5M / AD5M Pro / AD5X: Z-offset adjusted from Z-Mod during printing is saved to the native screen when [LOAD_ZOFFSET=1](Global.md#load_zoffset), LAN mode is enabled, and the temporary automatic offset correction is zero.
* Fixed USB camera capture format selection when using uStreamer.
* C5 / C5 Pro: `M141` and `M191` control chamber heating with the stock screen disabled. The `R` parameter of `M191` sets the minimum chamber temperature before printing continues.
* Fixed bed mesh checks and `START_PRINT` parameter handling.
* Fixed delayed parking and return speed when resuming a print.
* Fixed restoration of motion limits and Pressure Advance.
* C5 / C5 Pro: Canceling the extruder calibration dialog no longer disables the filament motion sensors.
* After initial preparation, long print startup steps run in the background. A pending start can be canceled.
* An already extracted 3MF job can start if the local Moonraker service refuses the connection.
* Plugins can run actions before parking on print cancellation through the `_BEFORE_CANCEL_PRINT` hook.
* C5 / C5 Pro: Custom palette colors are available with the stock screen disabled and no longer prevent the stock screen from starting.
* C5 / C5 Pro: The active object is restored when resuming after a failed tool pickup.
* Removed `SKIP_LEVELING` from `START_PRINT`.

#### Klipper

* AD5M / AD5M Pro / AD5X: `delayed_gcode` template errors are shown in the console.
* AD5M / AD5M Pro / AD5X: Endstops that have already started are released if homing setup fails.
* C5 Pro: Fixed handling of long intervals between steps and renewal of endstop synchronization (TRSYNC).
* C5 Pro: Reduced duplicate work when multiple clients subscribe to the same Klipper status data.
* C5 / C5 Pro: Repeated fan speed commands are combined while skipping an excluded object to reduce load on the MCU queue.

#### GuppyScreen

* Screen sleep timeout changes take effect immediately. `None` disables the timer.
* AD5X / C5 Pro: Assign [Spoolman](Spoolman.md) spools to empty slots in Fluidd and GuppyScreen, including by ID.
* Larger buttons and slot picker entries in the Spoolman window.
* Negative time remaining on the print screen and mini panel shows how far a print has run past its estimate.
* On printers with a single light, the Home icon shows its state and can toggle it with one tap using the saved brightness.
* Tap the thumbnail frame to open the object exclusion map even when the job has no thumbnail.

#### Moonraker

* Fixed a Klipper status subscription error when connecting during Klipper startup.
* Fixed thumbnails disappearing during metadata refresh when reprinting 3MF jobs.
* AD5M / AD5M Pro: Moonraker retrieves metadata for the current G-code while printing or paused, even when file watching is disabled.

#### Orca FF

* AD5X / C5 / C5 Pro: OrcaSlicer receives exact spool colors from Spoolman/AFC for automatic filament mapping.

#### Fluidd

* The AFC panel displays the colors of multicolor filament from Spoolman.
* Fixed interface recovery after a Klipper restart ([#2081](https://github.com/fluidd-core/fluidd/pull/2081)).
* CPU load is calculated using the actual interval between Klipper samples.
* Fixed component recovery when updates are disabled ([#2089](https://github.com/fluidd-core/fluidd/pull/2089)).
* Fixed cancellation of AFC spool selection ([#2090](https://github.com/fluidd-core/fluidd/pull/2090)).

#### Mainsail

* AFC auto-mapping before printing considers material, remaining filament and color distance across the full slot assignment.
* The AFC panel shows the colors of multicolor filament on spools.

#### OrcaSlicer

* Fixed the “Plugin Not Identified” warning when saving a project with Z-Mod Printer Agent in OrcaSlicer 2.6.
* `Configure Z-Mod G-code` applies the printer profile’s G-code settings and enables 3MF sending after confirmation.
* When sending G-code or 3MF, Z-Mod Printer Agent adds missing color data and MD5 checksums.
* Z-Mod Printer Agent follows the printer profile’s 3MF sending setting.
* Starting a print and sending printer controls no longer block the OrcaSlicer interface while waiting for the printer.
* AD5X / C5 / C5 Pro: Change the material and color of physical slots from OrcaSlicer for spools without a Spoolman assignment.

* In official OrcaSlicer 2.6.0: full first-layer bounds in 3MF metadata, including supports, skirt, brim and wipe tower, for KAMP and nozzle cleaning without the plugin ([#17719](https://github.com/OrcaSlicer/OrcaSlicer/pull/17719)).
* Fixed first-layer bounds for grouped objects ([#17885](https://github.com/OrcaSlicer/OrcaSlicer/pull/17885)).
* Support for upload directories in printer agent dialogs ([#18225](https://github.com/OrcaSlicer/OrcaSlicer/pull/18225)).
* Fixed filament mapping dialog for agents with a single logical extruder ([#18224](https://github.com/OrcaSlicer/OrcaSlicer/pull/18224)).
* The built-in Moonraker agent starts prints via `/printer/print/start`, including printer-side 3MF preparation ([#18247](https://github.com/OrcaSlicer/OrcaSlicer/pull/18247)).
* Current chamber temperature on C5 / C5 Pro and hiding the external spool on C5 / C5 Pro and AD5X with IFS ([#18248](https://github.com/OrcaSlicer/OrcaSlicer/pull/18248)).
* Fixed spool material selection for third-party agents, including 0.25 mm nozzles ([#18259](https://github.com/OrcaSlicer/OrcaSlicer/pull/18259)).

#### Documentation

* Code blocks now have a copy button.

### Version 1.7.7
01.12.2026

#### Z-Mod

* Support for stock firmware 5.2.0 (AD5M / AD5M Pro) and 2.0.1 (C5 / C5 Pro).
* Fixed 3MF printing. Printing starts after the metadata has been refreshed.
* Fixed moves during pauses, filament changes and nozzle cleaning. Repeated `PAUSE` commands are ignored.
* C5 / C5 Pro: Added automatic recovery from extruder docking errors.
* C5 Pro: Fixed Z-offset reset for the currently installed extruder.
* C5 / C5 Pro: Fixed filament motion sensor handling during purging, PA calibration, manual tool pickup and print resumption.
* AD5X: Automatic filament loading no longer starts during a print.
* AD5X / C5 Pro: The file list and G-code previews update automatically.
* AD5M / AD5M Pro: Added the alternative Rivet screen (`DISPLAY_OFF RIVET=1`).
* C5 / C5 Pro: Faster Auto PA and improved restoration of settings after calibration.
* C5 / C5 Pro: Added the [`RESTORE_T_ACCEL`](Global.md#restore_t_accel) setting for restoring acceleration after a filament change.
* C5 / C5 Pro: With the stock screen disabled, you can adjust [tool-change speed and acceleration](C5PRO.md#zmod_color), including XY return speed.
* AD5X / C5 Pro: AFC treats unknown filament type `?` as PLA. Use [`AFC_RESET`](Global.md#afc_reset) to configure when mappings reset.
* C5 Pro: Added the `AUTOINSERT` option to control automatic filament loading.
* C5 Pro: Added the `TEMP_WAIT` parameter to `T_IN_ZCOLOR`.
* The `PLUGINS` menu now prevents enabling incompatible plugins. QuickSwap and NoPoop can be used together.
* Fixed processing of Input Shaper calibration files.
* AD5M / AD5X: `UPDATE_MCU` accepts `FORCE=native`, `FORCE=new` and the existing numeric values.
* Fixed timezone changes via `SET_TIMEZONE` in both the host system and the Z-Mod environment.
* Fixed SSH key validation and key display in `ZLINK`.
* The `recommend` plugin is automatically added to the update manager.

#### Klipper

* AD5M / AD5X: Upgraded from Klipper 13 to 14. The `klipper13` setting migrates to `klippernew` automatically.
* AD5M / AD5X: Increased the motion planning buffer to reduce the risk of `Timer too close` errors.
* AD5M / AD5X / C5 Pro: Increased the timing margin for homing and probing. Fixed LED and fan control after system delays.
* AD5M / AD5X: Fixed startup on N32G455 boards. When starting, Klipper now automatically recovers an MCU left in shutdown.
* C5 Pro: Fixed a hang when communication with the MCU is lost.
* C5 Pro: Previously armed endstops are released if homing initialization fails.
* AD5X: Improved G-code processing through `virtual_sdcard` and fixed version selection for Klipper 14.
* C5 / C5 Pro: Fixed and sped up the default VFA calibration, improved recovery from errors, and added [vibration graphs (`VFA_GRAPH`)](C5PRO.md#vfa_graph) in Fluidd. The [OpenCreator algorithm](vfa.md) is optional.
* C5 / C5 Pro: [Temporarily disable VFA compensation](C5PRO.md#vfa_settings).
* C5 Pro: New Klipper shapers (`KLIPPER_C5`) are enabled by default.
* AD5M / AD5M Pro / AD5X: Added experimental automatic PA calibration without printing a test model (`TEST_PA`, `TEST_PA_EMPTY`). Results must be verified and are not applied automatically. On AD5M / AD5M Pro, check manually whether filament is present in the extruder.
* C5 Pro: Fixed PID coefficient calculation during `PID_CALIBRATE`.
* C5 Pro: Macro errors now show the line and cause. Fixed logging after MCU disconnection.
* C5 Pro: Fixed displayed velocity in Motion Report after a move completes.

#### GuppyScreen

* Blocked unsafe operations while printing or paused; the Resume button is protected against repeated taps.
* On AD5M, GuppyScreen RSS dropped from 12,504 to 6,220 KB (−50% compared with Z-Mod 1.5.1).
* Reduced screen redraws during printing.
* Redesigned navigation and the main screens. Stop is always visible, Home shows a clock and sensor tiles, and Print has a file shortcut and an ETA.
* AD5X: Fixed IFS channel detection and loading, unloading and ColdPull using the single physical extruder T0. T0–T3 display the actual IFS state; channels are managed through COLOR.
* Fixed preservation of absolute and relative coordinate modes during manual moves.
* Fixed thumbnail and file-metadata errors, and the active extruder temperature display on AD5X.
* The object-exclusion map now fits automatically, supports zoom and one-finger panning, and highlights current and excluded objects. Exclusion confirmation is optional.
* Improved extruder controls and enlarged the IFS channel indicators on AD5X.
* Consistent filament colors on Home, Extrude and PID screens. The color strips always show filament colors; temperature chart colors are configurable.
* Updated fan, acceleration, retraction and LED sliders. Up to five fans fit on one screen.
* Updated temperature charts with a dotted grid, adjustable temperature scale and a larger PID chart.
* AD5M Pro / C5 Pro: Moved air circulation controls to the Fans screen and highlighted the active mode.
* Simplified Fine Tune, Retract and Limits. Added step selection and resets for Z-offset and PA.
* Screw adjustment moved to Bed Mesh and shows how far to turn each screw and in which direction.
* Added confirmed deletion of G-code files, including files in subfolders.
* C5 Pro: Added a Remove tile to detach the extruder from the carriage.
* Restored six interface color themes.
* Fixed translations of labels, measurement units and sensor names.

#### Moonraker

* File scanning no longer blocks Moonraker's event loop. Service and temporary directories are excluded from scans. Fixed errors when files or directories are removed during scanning.
* Fixed estimated print-time parsing from G-code.
* GuppyScreen restarts automatically after an update. The new `post_update_gcode` option runs a macro after a web component update.

#### Orca FF

* `orca_ff` memory usage dropped from 17 to 2 MB on all models.

#### Fluidd

* Updated to version 1.38.1.

#### OrcaSlicer

* Fixed uploading files with Russian and other non-ASCII characters in their names via the local Flashforge API [#17254](https://github.com/OrcaSlicer/OrcaSlicer/pull/17254).
* Added a Flow Calibration switch before printing on Creator 5 / 5 Pro [#17237](https://github.com/OrcaSlicer/OrcaSlicer/pull/17237).

#### Documentation

* The complete Z-Mod manual is available for download as a PDF in four languages.

**Thanks to everyone who contributed to Z-Mod 1.7.7:**

* @mlengle
* @DIEHARDave
* @lDOCI
* @Marzipanschwein
* @Lexapskov
* @ninjamida

Special thanks to @mlengle for the new GuppyScreen interface.

### Version 1.7.6
11.11.2026

* AD5X / Creator 5 / Creator 5 Pro: new global parameter [ORCA_FF](/Global/#orca_ff) — native screen emulator. Spools for colors are chosen right in the slicer when sending a print, not in the Fluidd menu. Also works with Flash Studio (host type `FlashForge`)
* AD5X / Creator 5 Pro: [filament sync with OrcaSlicer](/AD5X/#filament-sync-with-orcaslicer) — slots are published to Moonraker (`orca_lanes` parameter), and the "Sync filament" button pulls filament colors and types; OrcaSlicer requires the `Moonraker` printer agent
* AD5X / Creator 5 Pro: the [AFC panel](/Global/#afc) is built into Z-Mod: slots, color, type and Spoolman spools in Fluidd and Mainsail, lane selection window before printing. The zmod_afclite plugin is removed, its settings, spools and weights are migrated automatically. Thanks to @DIEHARDave for the zmod_afclite plugin and panel fixes
* AD5M / AD5M Pro: [eMMC speed-up](/FAQ/#emmc-speed-up-on-ad5m--ad5m-pro) — HS52 mode at 50 MHz, reading about 2 times faster (~11 → ~22 MB/s). Optional DDR52 — up to ~44 MB/s
* AD5M / AD5M Pro: [+7 MB of RAM](/FAQ/#extra-ram-extra_ram) (extra_ram). Method suggested by @mlengle
* Creator 5 / Creator 5 Pro: new global parameter [KLIPPER_C5](/Global/#klipper_c5) — shapers from Klipper 13
* C5Pro: the range and number of passes of [Auto PA](/C5PRO/#bed-mesh-building-and-auto-pa) are configurable (`pa_min`, `pa_max`, `pa_count`)
* Wi-Fi: connection watchdog, fixed loss of IPv4 after a short disconnect, adapter power saving turned off on AD5M and AD5X. By @mlengle
* Camera: own mjpg-streamer for all printers. By @mlengle
* Printer screen streaming now works on AD5M / AD5M Pro too
* Z-Mod: the [PLUGINS](/Global/#plugins) menu in 12 languages
* AD5M / AD5M Pro: the [telegram_notify](https://github.com/mlengle/telegram_notify) plugin in the plugin catalog. By @mlengle
* HelixScreen: user files are kept across Moonraker updates. By Preston Brown
* Z-Mod: KAMP — the travel speed in Line_Purge and Smart_Park is configurable (`variable_travel_speed`), halved by default
* Z-Mod: speed, acceleration and SCV limits are saved at the start of START_PRINT and restored at the end (previously only on Creator 5 Pro)
* Z-Mod: [_USER_PREPARE_PRINT](/Main/#_user_prepare_print) and `_PREPARE_PRINT` receive the call parameters
* Z-Mod: the `ping` command is available in the Z-Mod environment
* Z-Mod: 3MF — fixed plate detection for AD5M, AD5X and Creator 5, the plate number is ignored for non-3MF files
* AD5X: support for firmware 3.1.8
* Removed the MF_GCODE macro
* Bug fixes

### Version 1.7.5
28.10.2026

* Z-Mod: 3MF support
* Z-Mod: With 3MF, color mapping is instant — the [preprocessor](/Global/#force_md5) is no longer needed
* Z-Mod: Fast KAMP — enabled automatically and works without slow object exclusion. For 3MF the KAMP data is available instantly, for G-code — after the file is scanned
* C5Pro: Support for up to 100 colors in a file, mapped to 4 extruders
* New macro [PLUGINS](/Global/#plugins) — plugin management menu
* New macro [_USER_PREPARE_PRINT](/Main/#_user_prepare_print) — called before the file is sent to print
* New global parameter [PURGE_ALL_EXTRUDERS](/Global/#purge_all_extruders) — purge all used extruders at print start
* New global parameter [UNUSED_EXTRUDERS_OFF_TIME](/Global/#unused_extruders_off_time) — turn off heating of idle extruders after a set time
* The support Telegram bot [@zmod_help_bot](https://t.me/zmod_help_bot) is now AI-powered
* Fluidd: 3MF support
* Mainsail: 3MF support
* Moonraker: 3MF support
* Bug fixes

**Upstream contributions:**

* Fluidd: prompt action button grouping [#1977](https://github.com/fluidd-core/fluidd/pull/1977)
* Mainsail: HEX colors in the third parameter of macro prompts, together with @function3d [#2687](https://github.com/mainsail-crew/mainsail/pull/2687)
* OrcaSlicer (coming in 2.5.0, currently in beta):
    * Exclude-object outline tolerance is now a user setting [#16503](https://github.com/OrcaSlicer/OrcaSlicer/pull/16503)
    * Tolerance set to 0.2 mm for AD5M/AD5M Pro, AD5X, Creator 5 / 5 Pro — fewer outline points, more objects per plate without "Timer too close" [#16687](https://github.com/OrcaSlicer/OrcaSlicer/pull/16687)
    * Post-processing scripts are applied to G-code packed into .gcode.3mf [#16464](https://github.com/OrcaSlicer/OrcaSlicer/pull/16464)
    * Fixed the first-layer bbox in plate_N.json being shifted on every plate after the first [#16860](https://github.com/OrcaSlicer/OrcaSlicer/pull/16860)

### Version 1.7.4
24.09.2026

* C5Pro: Everything that works on AD5X works here too, except for Klipper 13 
* C5Pro: Added a mode without the native screen 
* C5Pro: Added calibrations: extruders, VFA 
* C5Pro: Printer screen broadcast 
* AD5X: Printer screen broadcast 
* GuppyScreen: Support for multiple extruders


### Version 1.7.3
09.09.2026

* Alpha support for Creator 5 / Creator 5 Pro (no support for headless mode or Klipper 13, not all macros tested)
* AD5M: Support for native firmware 5.1.9
* AD5X: Polling cycle speedup from @ninjamida

### Version 1.7.2
16.08.2026

* Updated Fluidd/Mainsail/Klipper


### Version 1.7.1
14.05.2026

* Updated Fluidd/Mainsail/Klipper
* GuppyScreen config auto-restore if cleared by user
* Klipper protection against OOM-killer
* Console output for `BED_MESH` load/clear events
* `dmesg` logging to config archive
* Fixed Wi-Fi functionality
* `SAVE_CONFIG...` status indicator during saving
* Load cell freeze/stall monitoring
* Bed lowers by 5mm on pause via native screen
* `IP` macro – outputs IP address to console after startup
* Rebranding: `ZMOD` → `Z-Mod`

### Version 1.7.0
15.03.2026

* Updated Fluidd/Mainsail/Klipper
* [NoPoop 2](/AD5X/#slicer-controlled-purge) by @ninjamida
* HelixScreen - alternative screen. (`ENABLE_EXTRA_PLUGINS`, `DISPLAY_OFF HELIX=1`)
* Special thanks to @xyzroe for their great help with this release

### Version 1.6.6
27.01.2026

* Updated Fluidd/Mainsail/Klipper
* Updates for Klipper, Fluidd, Mainsail, and Moonraker are independent of mod updates

### Version 1.6.5
14.01.2026

* Updated Fluidd/Mainsail/Klipper
* Additional camera settings are available
* Automatic Z-Offset tuning

### Version 1.6.4
11.12.2025

* Improved ease of setup and use
* Updated Fluidd/Mainsail/Klipper
* Notify plugin
* IFS crackling noise removed

### Version 1.6.3
25.11.2025 — Z-Mod is one year old!

* [zmod.link](https://zmod.link/link/) | [ZLINK](/Zmod/#zlink) — remote printer access via cloud
* Macro [SCREEN](/System/#screen) — capture a screenshot of the printer’s display
* Macro [LOAD_ZOFFSET_NATIVE](/Calibrations/#load_zoffset_native) — transfer Z-offset settings from the native screen to screenless mode
* [AD5X](/AD5X/): Added global parameter [REMOVE_FILAMENT](/Global/#remove_filament) — unload filament after print completion
* Added [recommended settings plugin](https://github.com/ghzserg/recommend)
* Czech language support added
* MCU version check for Klipper 13 implemented
* [AD5X](/AD5X/): Added leveling button
* [AD5X](/AD5X/): Fixes for Klipper 13
* [AD5X](/AD5X/): Nozzle cleaning improvements
* [AD5X](/AD5X/): Eliminated IFS grinding noise
* ```CAMERA_ON VIDEO=video99``` — test all available cameras
* Update check after print completion
* When performing bed leveling via Fluidd/Mainsail, load cells are zeroed — but the user must manually clean the nozzle and preheat the bed beforehand
* Fixed `PURGE_LINE` — no longer prints over supports
* Fixed collision with frame edge on reprint
* Fixed load cell display — prevents absurd multi-ton readings
* Fixed chamber fan shutdown after print completion
* Fixed remaining time display in GuppyScreen for non-Russian locales

### Version 1.6.2
27.10.2025

* [Plugin Support](/Plugin/)
* [g28_tenz Plugin](https://github.com/ghzserg/g28_tenz) - Z-Axis Parking Using Load Cells
* [bambufy Plugin](https://github.com/function3d/bambufy) - Compatible with Bambu Studio and Orca Slicer, improves prime tower control, provides accurate time and material consumption estimates, reduces waste, supports quick color changes, and offers advanced printing features. From @function3d
* [nopoop Plugin](https://github.com/ghzserg/nopoop) - Maximum Waste Reduction by @ninjamida
* Fluidd: Color Support
* Mainsail: Color Support From @function3d, Fixed 404 Errors After Refreshing
* Guppy: Color Support. Fixed HA Integration.
* Added automatic connection of flash drives when working with Guppy
* Added [WiFi](/Global/#wifi) enabling directly without using the native screen
* [AD5X](/AD5X/): Solved the problem with the trash bin and filament cutting in new revisions
* [AD5X](/AD5X/): Color support when restoring print
* [AD5X](/AD5X/): Ability to create [custom filament types and colors](/AD5X/#7-add-or-remove-filament-types) when working without a native screen
* Updated Klipper and Moonraker
* Added support for ens160.py by @minicx
* Added Portuguese language
* Bug fixes
* Improved compatibility with the latest versions of the native firmware

### Version 1.6.1
06.09.2025

- [AD5X](/AD5X/) - Klipper 13 support. [UPDATE_MCU](/System/#update_mcu)
- [AD5X](/AD5X/) - Temperature sensor in the head
- [AD5X](/AD5X/) - Work without a native screen. IFS works fully, with configurable purge amount
- Minor fixes

### Version 1.6.0
14.08.2025

- AD5M - Klipper 13 support. [UPDATE_MCU](/System/#update_mcu)
- AD5M - Temperature sensor in the head
- Minor fixes

Thanks for MCU support to [@darksimpson](https://github.com/darksimpson)

Thanks for load cell support to [@minicx](https://github.com/loss-and-quick/)

### Version 1.5.4
28.06.2025

- AD5X - sound works
- AD5X - load cells and nozzle collision control work
- AD5X - Telegram bot works
- AD5X - filament presence sensor works
- AD5X - bed PID calibration works
- AD5X - nozzle cleaning during bed mesh probing is restored
- AD5X - the mod operation on firmware 1.0.9, 1.1.0, 1.1.1 has been tested
- AD5X - created a [flash drive that installs screen version 1.0.7 and all other modules version 1.1.1](/Native_FW/)
- AD5X - created a [flash drive for resetting the printer to factory settings](/Native_FW/)
- AD5X - created a [flash drive for activating the mod after updating the native firmware](/Native_FW/)

### Version 1.5.3
03.06.2025

* Fixed Klipper bug [#119](https://github.com/ghzserg/zmod/issues/119), which required avoiding non-Latin characters in object names
* Nozzle control is now enabled when printing from the screen immediately
* Minor cosmetic fixes

### Version 1.5.2
15.05.2025

* Documentation structure update, thanks to @TMTYD
* New RESTORE_TAR_CONFIG macro
* Guppy display fix
* **AD5X** HOME bug fix
* Moonraker update
* Parking acceleration change
* CHINA_CLOUD enabled by default

### Version 1.5.1
23.04.2025

- **AD5X**: support for AD5X-1.0.8-1.0.5-20250418 firmware
- **AD5X**: fix _LINE_PURGE
- **AD5X**: support for updating the MCU IFS
- **AD5X**: fix MESH_TEST
- **AD5X**: fix _SMART_PARK
- **AD5X**: fix driver_fan
- **AD5X**: fix _HOME
- Cosmetic fixes CHECK_MD5
- Return chamber_fan to Moonraker
- Fix object exclusion
- Fix guppyscreen for different languages

### Version 1.5.0
17.04.2025
Interface language support:

- Z-Mod - English, German, French, Italian, Spanish, Chinese, Japanese, Korean
- GuppyScreen - English, German, French, Italian, Spanish

### Version 1.4.3
23.03.2025

- Automatic webcam configuration.
- Notification when switching web interfaces.
- **AD5X**: Fixed fast dialog closing.
- **AD5X**: Fixed parking.
- Fixed screen shutdown issue on newer printer revisions.

### Version 1.4.2
19.03.2025

- Enhanced [nozzle collision detection](/Global/#nozzle_control) with optional pause instead of shutdown. Issue [#23](https://github.com/ghzserg/zmod/issues/23).
- Nozzle control does not work on AD5X, see [#75](https://github.com/ghzserg/zmod/discussions/75#discussion-8196449)
- Improved system check functionality.
- Updated Fluidd color scheme.
- Added global parameter [SAVE_MOONRAKER](/Global/#save_moonraker) for custom macro button layouts.
- **AD5X**: GuppyScreen support.
- **AD5X**: New [COLOR](/Filament/#color) macro for filament type/color management.
- Revised pre-print bed testing with [MESH_TEST](/Global/#mesh_test).
- Fixed:
    - [#13](https://github.com/ghzserg/zmod/issues/13) (Mid-air printing after KAMP).
    - [#14](https://github.com/ghzserg/zmod/issues/14) (Print recovery via stock screen).
    - [#31](https://github.com/ghzserg/zmod/issues/31) (GuppyScreen freezes).
    - [#25](https://github.com/ghzserg/zmod/issues/25) (AD5X bed calibration).
    - [#26](https://github.com/ghzserg/zmod/issues/26) (AD5X belt spectrogram).
    - [#27](https://github.com/ghzserg/zmod/issues/27) (AD5X installer errors).

### Version 1.4.1
09.03.2025

- During Z-Mod installation, the MD5 checksum of the unpacked files is verified. When copying files from the flash drive to the file system, the printer occasionally corrupts files.
- The CHECK_SYSTEM macro now includes system self-check
- The power button now works on the Pro version
- Non-MJPEG cameras can be used
- Alpha support for FF5X:
  Known features:

  - No Entware, so NEW_SAVE_CONFIG and CLOSE_DIALOGS don't work
  - No music playing
  - No bed PID calibration, because the bed is not PID-controlled
  - When activating the camera, specify VIDEO3
  - No load cells, as a result there is no bed protection and no load cell reset.
  - No filament motion sensor accessible from Klipper

### Version 1.4.0
04.03.2025

- Updated Moonraker, Fluidd, Python
- [Print recovery after power loss](/Zmod/#zrestore)
- [Belt spectrogram](/Macros/#belts_shaper_calibration)
- Loaded plate control: checks that the bed mesh roughly matches the currently loaded plate
- Support for the [filament motion sensor](/Global/#motion_sensor)
- GuppyScreen: object exclusion, error output, firmware retraction, PID calibration, weight reset, FF5M Pro support
- Run a macro on the [next layer](/Macros/#set_pause_next_layer) or [on a specific layer](/Macros/#set_pause_at_layer)
- Logging of all native screen messages in Klipper and of the responses to them
- New shaper calibration algorithm; shaper graphs take SCV into account
- MUTE macro - mute sound until reboot
- New parameter - [native screen off timeout](/Global/#display_off_timeout)
- New file `mod_data/power_off.sh` - lets you write code that runs when the printer is turned off
- Smart parking is enabled when KAMP is used
- Fixed removing, disabling and fully removing the mod
- Fixed pre-cleaning
- Fixed nozzle collision control. It works only while printing.
- Fixed moving the print head with buttons in Fluidd/GuppyScreen
- Fixed pause in screenless mode
- Fixed KAMP

### Version 1.3.1

- GuppyScreen improvements: COLDPULL, PID control, firmware retraction, shaper calibration, belt calibration, cosmetic fixes
- Nozzle control now works only while printing
- BELTS_SHAPER_CALIBRATION
- Improved screenless mode
- Improved slow dialog closing and NEW_SAVE_CONFIG

### Version 1.3.0
08.02.2025

- [GuppyScreen](/System/#display_off) support
- Klipper 12, [in test mode](/Macros/#update_mcu) (disabled by default). Not working in it: extruder heating, extruder temperature, load cells.
- SSH client and SSH server `dropbear` replaced with the current version.
- `mjpg_streamer` replaced with a version with Alexander's patch, reducing memory usage by 2-4 times.
- Fixed object exclusion by Igor Polunovskiy (supports are now taken into account).
- Shaper graphs take SCV into account ([square_corner_velocity](https://www.klipper3d.org/Config_Reference.html#printer)) [FIX_SCV](/Global/#fix_scv).
- [CHECK_SYSTEM](/System/#check_system) - added checks of file and directory permissions, link checks and recovery.
- Removed the SOFT_REMOVE macro.
- Updated Moonraker, Fluidd, Mainsail

### Version 1.1.2
03.02.2025

- New macro [CHECK_SYSTEM](/System/#check_system) - check the printer operating system for file corruption.
- New macro [NOZZLE_CONTROL](/Global/#nozzle_control) - emergency shutdown of the printer if a part detaches or the nozzle hits the bed.
- New macro [UPDATE_MCU](/Macros/#update_mcu) - update the printer MCU.
- New global flag [NICE](/Global/#nice) - set the Klipper process priority, 1 - lowest, 40 - highest (20).
- New global flag [FIX_E0011](/Global/#fix_e0011) - fix the E0011 error as well as `Communication timeout during homing`
- Cleaning deleted files from the printer file system speeds up EMMC.
- Lots of small fixes

### Version 1.1.1
24.01.2025

- Fixed an ordering problem when a callback blocks in the button handler [#6440](https://github.com/Klipper3d/klipper/pull/6440), found by [Alexander K](https://github.com/drA1ex) - [LOAD_CELL_TARE](/Macros/#load_cell_tare) now works as intended.
- Removed global parameters: `ALTER_CELL_TARE`, `IGNORE_CELL_TARE`, `CELL_WEIGHT`
- Increased the zsend timeout. Additional messages are shown.
- G28 now homes Z first, then X and Y
- New macro [CAMERA_RESTART](/Macros/#camera_restart) - restart the alternative camera implementation
- Fixed print cancellation code in screenless mode
- EXCLUDE_OBJECT_DEFINE implementation by Igor Polunovskiy
- On a repeated print, the motors are not disabled and the printer does not reboot, even if this is set in the global parameters
- The [TEST_EMMC](/Macros/#test_emmc) macro shows EMMC wear
- Fixed disabling of the Chinese clouds

### Version 1.1.0
15.01.2025

- Updated Moonraker
- Significantly faster Moonraker startup
- Hidden `level_h1`, `level_h2`, `level_h3`, `power_off`, `clear_power_off`, `level_clear`, `check_level_pin_alt`
- Load cell reset in screenless mode uses Igor Polunovskiy's implementation
- Load cell reset now only on a heated bed
- New global parameter `ALTER_CELL_TARE`. Allows working around the load cell reset error.
- New global parameter `CELL_WEIGHT` sets the weight at which load cell calibration is skipped
- New global parameter [CHINA_CLOUD](/Global/#china_cloud) - allows disabling the Chinese clouds
- Rewrote the printer config update
- Cooling fans now work correctly on the Pro version. Default angles are 165/105
- Extruder calibration now sets the cooling fan speed
- Time and timezone in Moonraker now match Klipper time
- The native firmware version is shown on the `System Information` tab.
- The mod is less talkative

### Version 1.0.5
13.01.2025

- Added a parameter to [AUTO_REBOOT](/Global/#auto_reboot) that allows restarting the firmware
- G28 in macros is called only when needed
- The MD5 algorithm has been almost completely rewritten. MD5 verification now works from anywhere and does not require heating the bed or extruder
- Improved the [MEM](/Macros/#mem) macro: now shows the memory of Moonraker, Klipper, the screen and how SWAP is used
- The Klipper process has a higher priority than other processes
- The global parameter [PRINT_LEVELING](/Global/#print_leveling) now also works in screenless mode
- The [BED_LEVEL_SCREWS_TUNE](/Calibrations/#bed_level_screws_tune) macro now uses the temperature correctly
- The [TEST_EMMC](/Macros/#test_emmc) macro can test EMMC, USB flash and RAM.
- Swap can now (but doesn't have to) be placed on a USB flash drive
- Macro [CLEAR_EMMC](/System/#clear_emmc) - clear logs and/or GCODE
- Fix for [E0017](/Global/#fix_e0017)

### Version 1.0.4
05.01.2025

- Support for [firmware retraction](/FAQ/#what-is-firmware-retraction)
- Fix for [E0017](/Global/#fix_e0017)
- Driver cooling fans turn on automatically when the motors are enabled. Solves calibrating shapers without driver cooling on stock.
- New macro [TEST_EMMC](/Macros/#test_emmc) - writes SIZE MB to EMMC and reports the read/write speed.
- New macro [CLEAR_EMMC](/System/#clear_emmc) - clears EMMC.
- Automatic [bot restart when working over SSH](/Macros/#zssh_on)
- [Automatic cleanup](https://github.com/ghzserg/zmod_ff5m/blob/1.4/telegram/docker-compose.yml) of videos older than 10 days in the bot.
- Setting the [required timezone](https://github.com/ghzserg/zmod_ff5m/blob/1.4/telegram/docker-compose.yml) in the bot
- Automatic fallback from KAMP purge [LINE_PURGE](/Global/#clear) to _CLEAR2 if no objects are found
- Fixed [SKIP_ZMOD](/Macros/#skip_zmod)
- Updating Fluidd/Mainsail no longer requires a reboot
- Switching from Fluidd to Mainsail no longer requires a reboot
- Z-Mod reports files that use arcs
- Fixed the `addMD5.sh` script
- Fixed driver cooling control in screenless mode
- The `auto` bed mesh is loaded at printer startup in screenless mode

### Version 1.0.0
23.12.2024

- New update and installation system; almost any update can now be received over the network
- New [CAMERA_ON](/Zmod/#camera_on) parameter, VIDEO - video device (video0)

### Version 0.2.4
21.12.2024

- Z-Mod automatically reports whether an update from a flash drive is needed - now in red
- If bed mesh probing with the native screen is used (PRINT_LEVELING=1), the FORCE_LEVELING, FORCE_KAMP, SKIP_LEVELING, MESH parameters of START_PRINT are ignored
- Pause in the far right corner, even when printing from the screen
- The PRECLEAR parameter now also works when printing with bed mesh probing from the screen
- Changed the installation algorithm: after a successful installation you no longer have to remove the flash drive - the printer reboots and deletes the installation file itself.

### Version 0.2.3
19.12.2024

- Z-Mod automatically reports whether an update from a flash drive is needed
- Improved the [M600](/Macros/#m600) macro - filament change with pause during printing
- Improved MD5 control - a message is now shown if MD5 is not found

### Version 0.2.2
17.12.2024

- New macro [FAST_CLOSE_DIALOGS](/Macros/#fast_close_dialogs) - quickly closes native screen dialogs. Used to close the window at the end of a print or when a print is cancelled. *For fast closing, go to "Settings" -> "WiFi icon" -> "Network Mode" on the printer screen and enable "Local Network Only".* Implementation: @darksimpson
- New macro `LEVELING_PRINT_FILE` - print a file with bed mesh probing from the native screen. *For LEVELING_PRINT_FILE, go to "Settings" -> "WiFi icon" -> "Network Mode" on the printer screen and enable "Local Network Only"*
- New macro [COLDPULL](/Filament/#coldpull) - cold pull (nozzle cleaning) without force. Implementation of [this algorithm](https://t.me/FF_5M_5M_Pro/2836/447172)
- New [SAVE_ZMOD_DATA](/Global/#save_zmod_data) parameters:
    - [PRINT_LEVELING](/Global/#save_zmod_data) - probe the bed mesh with the native screen for every print 0-no, 1-yes (0). *For bed mesh probing from the native screen, go to "Settings" -> "WiFi icon" -> "Network Mode" on the printer screen and enable "Local Network Only"*
    - [USE_KAMP](/Global/#save_zmod_data) - where possible, use an adaptive bed mesh (KAMP) instead of a full bed mesh 0-no, 1-yes (0). *Allows using KAMP when the bed mesh is probed over the network from the native screen*
    - [CLOSE_DIALOGS](/Global/#save_zmod_data) - automatically close dialogs at the end of a print and on cancel 0-no, 1-yes slowly, 2-yes quickly. *For fast closing, go to "Settings" -> "WiFi icon" -> "Network Mode" on the printer screen and enable "Local Network Only"* (0).
    - [USE_SWAP](/Global/#save_zmod_data) - use SWAP 0-no, 1-yes (1). *If your CPU has not been re-soldered, SWAP is mandatory*

### Version 0.2.1.1
10.12.2024

- Asynchronous MIDI playback algorithm
- Installation fix
- Fixed SHUTDOWN from the main menu
- New script [addMD5.sh](https://github.com/ghzserg/zmod_ff5m/blob/1.4/addMD5.sh) - MD5 control for macOS/Linux - thanks to Alexander
- New parameter [STOP_MOTOR](/Global/#save_zmod_data) - automatically disable motors 25 seconds after a print ends/is cancelled.
- New parameter [AUTO_REBOOT](/Global/#save_zmod_data) - automatically restart the printer 1.5 minutes after a print.
- New parameter [PRECLEAR](/Global/#save_zmod_data) - use nozzle pre-cleaning in START_PRINT
- New music: BattleCity, IndianaJones, WeWillRockYou by [@drmax_gc](https://t.me/drmax_gc)

### Version 0.2.1
10.12.2024

- Shaper graphs right from the printer. Macro [ZSHAPER](/Calibrations/#zshaper)
- Fixed an error in screenless mode

### Version 0.2.0
09.12.2024

- Updated Fluidd/Mainsail
- Added mc, opkg, gdb
- Reboot via the Fluidd top menu
- Bug fixes
- Major rework of the [START_PRINT](/Main/#start_print) macro
- Macro [NEW_SAVE_CONFIG](/Macros/#new_save_config) - save changes/restart Klipper without freezing the native screen. Implementation: @darksimpson
- Macro [CLOSE_DIALOGS](/Macros/#close_dialogs) - close windows at the end of a print and on cancel. Implementation: @darksimpson
- Macro [STOP_ZMOD](/Macros/#stop_zmod) - stop Moonraker
- Macro [START_ZMOD](/Macros/#start_zmod) - start Moonraker
- Macro [SAVE_ZMOD_DATA](/Global/#save_zmod_data) - save Z-Mod parameters
    - CLOSE_DIALOGS - automatically close dialogs at the end of a print and on cancel 0-no, 1-yes (0)
    - NEW_SAVE_CONFIG - use the alternative NEW_SAVE_CONFIG for PID calibration 0-no, 1-yes (0)
    - LED - LED brightness at power-on (50)
    - MIDI_ON - play MIDI at power-on ("")
    - MIDI_START - play MIDI at print start ("")
    - MIDI_END - play MIDI at print end ("")

### Version 0.1.8
04.12.2024

- Telegram bot connection support
- Macro [ZSSH_ON](/Macros/#zssh_on) - ZSSH_ON SSH_SERVER SSH_PORT SSH_USER VIDEO_PORT MOON_PORT
- Macro [ZSSH_OFF](/Macros/#zssh_off) - disable the SSH client
- Macro [ZSSH_RESTART](/Macros/#zssh_restart) - restart the SSH client

### Version 0.1.7
03.12.2024

- Many macro fixes
- Macro [STOP_ZMOD](/Macros/#stop_zmod) - temporarily stops Fluidd/Mainsail and Moonraker

### Version 0.1.6
02.12.2024

- Fixed the log location
- Fixed the [LOAD_CELL_TARE](/Macros/#load_cell_tare) macro
- Fixed the extruder and bed PID calibration macro
- Macro [CLEAR_NOZZLE](/Macros/#clear_nozzle) - nozzle cleaning, as in the native firmware
- Macro [KAMP](/Calibrations/#kamp) extruder_temp=[nozzle_temperature_initial_layer] bed_temp=[bed_temperature_initial_layer_single]. Adaptive bed mesh with nozzle cleaning.
- [AUTO_FULL_BED_LEVEL](/Calibrations/#auto_full_bed_level) - macro completely rewritten

### Version 0.1.5
30.11.2024

- Added Mainsail. Switch via the WEB macro
- STOP macro - disables motors, added to the end gcode
- Macro [ZSHAPER](/Calibrations/#zshaper) - shaper calibration and CSV export to /mod_data in the configuration. Further analysis via [Klipper-Input-Shaping-Assistant](https://github.com/theycallmek/Klipper-Input-Shaping-Assistant/releases)
- Macro [LOAD_CELL_TARE](/Macros/#load_cell_tare) - load cell reset
- Fixed bed calibration. You can now set the bed and extruder temperature for calibration. Default 120/80
- Fixed turning the screen off in screenless mode. It turns off after 4 minutes.

### Version 0.1.4
29.11.2024

- Added camera control from the mod. Saves memory and allows working with the camera when the screen is off. The camera resolution can also be changed. (The implementation was inspired by Pavel Mironov)
- Fixed an installer bug that in the previous version could remove [heater_bed] from the configuration files
- New installation images. Made by [@drmax_gc](https://t.me/drmax_gc)
- Macros are sorted into categories and translated into Russian
- Macro [DATE_GET](/Macros/#date_get) - show the current time
- Macro [DATE_SET](/Macros/#date_set) - set the current time
- Macro [CAMERA_ON](/Zmod/#camera_on) - use the alternative camera implementation
- Macro [CAMERA_OFF](/Macros/#camera_off) - disable the alternative camera implementation

### Version 0.1.3
28.11.2024

- Added MIDI playback. Files are stored in mod_data/midi - accessible via the "Configuration" tab. Thanks to [@drmax_gc](https://t.me/drmax_gc)
- Macro [PLAY_MIDI](/Macros/#play_midi). Plays a melody: PLAY_MIDI FILE=Pain-Shut-your-mouth.mid
- Macro `SOFT_REMOVE`. Removes only Z-Mod, keeps audio, md5, root
- Moonraker settings are preserved after an update
- User settings for Klipper moved to mod_data/user.cfg
- User settings for Moonraker moved to mod_data/user.moonraker.conf
- When the screen is turned off, it shows a message that the screen is off. Thanks to @drmax_gc
- Fixed bed calibration via macro. The bed now heats up.
- Fixed bed adjustment via macro. The bed now heats up.

### Version 0.1.1
27.11.2024

- Support for working with the native display turned off. This saves 20 MB of RAM. To enable this mode, call the DISPLAY_OFF macro. Klipper restarts and uses alternative configuration files. It is recommended to probe the bed mesh and save it to the default profile. After a reboot, the screen becomes unavailable after 5 minutes and the bed mesh from the default profile is loaded.
- Macro [MEM](/Macros/#mem) - shows how much memory is used and by which application.
- Macro [DISPLAY_ON](/System/#display_on) - returns the screen to the standard mode, the printer reboots
- Macro [LED](/Macros/#led) - turns the light on at 50%
- Macro [LED_ON](/Macros/#led_on) - turns the light on at 100%
- Macro [LED_OFF](/Macros/#led_off) - turns the light off

### Version 0.0.9-fix
25.11.2024

- Fixed an installation error.

### Version 0.0.9
25.11.2024

- Pause during printing, handled via the native screen
- Resume after pause, handled via the native screen
- Print cancellation, handled via the native screen
- [REBOOT](/Macros/#reboot) - macro to reboot the printer
- [SHUTDOWN](/Macros/#shutdown) - macro to turn off the printer
- [SKIP_ZMOD](/Macros/#skip_zmod) - macro to reboot without starting Moonraker and Fluidd
- [REMOVE_ZMOD](/Macros/#remove_zmod) - macro to remove the mod
- Fixed: "After a pause caused by the filament motion sensor, printing resumes but prints in the air about 3 cm above where it should"
