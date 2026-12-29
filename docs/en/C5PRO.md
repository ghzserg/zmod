# Creator 5 / Creator 5 Pro { #creator5 }

<a id="creator5-pro"></a>

!!! note
    This document is relevant for Creator 5 and Creator 5 Pro

## Important features

- The printer always works with **4 colors** (T0, T1, T2, T3). All four slots are available in the selection menu.
- To turn on the camera, use `CAMERA_ON VIDEO=video67`.
- Klipper may crash. Solution: `Process Profile` -> `Other` -> `Output G-code` -> `Exclude models` — uncheck the checkbox.
- Instead of the `CLOSE_DIALOGS` macro (slow closing), always use `FAST_CLOSE_DIALOGS` (fast closing).
- The `NEW_SAVE_CONFIG` macro does not work.
- No support for Klipper 14; contributions are welcome.
- On Creator 5 / Creator 5 Pro the Z-offset with the native screen and in screenless mode is the same — they are fully synchronized. If the native screen is disabled, you can change the Z-offset during printing via GuppyScreen, HelixScreen, Fluidd or Mainsail — it will be saved.
- With an eMMC capacity of at least 10 GB, you can [expand the userdata partition](System.md#expand_emmc) using `EXPAND_EMMC`.

---

## How to prepare a file in Orca

- [Send files to print via Octo/Klipper.](/Recommendations/#send-files-via-octoklipper-for-printing)
- [Orca Slicer Profiles](https://github.com/ghzserg/zmod_preprocess/tree/main/profiles/)
- [Z-Mod Printer Agent — automatic G-code setup](OrcaSlicer.md#automatic-g-code-setup)
- [It is strongly recommended to enable the preprocessor](/Global/#force_md5)

### Chamber preheating (M191) { #chamber_preheat }

With the native screen disabled, `M191 S60 R40` heats the chamber to 60 °C but resumes G-code execution at 40 °C.

`S` is the target temperature, `R` is the minimum waiting temperature (0 to S). Without `R`, the waiting threshold is S−3 °C (not below 0). `R0` disables waiting.

In OrcaSlicer, add before `START_PRINT`:

```gcode
M191 S{chamber_temperature[initial_extruder]} R{chamber_minimal_temperature[initial_extruder]}
```

---
## COLOR
## How to use the color and filament type selection menu

<img width="794" height="900" alt="image" src="../../images/e5a72e1c-5274-449d-8a47-1d3f5b649550.png" />

<img width="554" height="502" alt="{7A4A77A2-1F88-4110-9502-24FA941B9A67}" src="../../images/fd77a89c-08d6-4da5-8eac-3017ca563657.png" />

Select the spool you want to work with (for example, spool 2):

<img width="559" height="466" alt="{355F6AEF-00B2-4EFE-841E-23516CAC64FA}" src="../../images/81084141-88b8-4d65-b583-495796f0d4fa.png" />

You can perform five actions:

- Change the spool color.
- Change the plastic type (PLA, PETG, ABS, ...).
- Pick up this extruder onto the carriage.
- Load new filament into the extruder.
- Remove this extruder from the carriage.

**How to change color:**

Click "Change color". Select a color from the list. This way the printer and the native screen will understand you best.

<img width="844" height="431" alt="{A27DB9D5-1C03-43D0-AF0D-5D2E16E6FFE4}" src="../../images/d9a0ab97-3f78-4b51-b1a4-c4c2c4dc2b68.png" />

After selection you will return back, and the spool color in the list should change.

If the color did not change: close the window with the X and run the `COLOR` macro again. Sometimes the screen does not have time to refresh.

**How to change type:**
Click "Change type". Select a type from the list. Types can be edited for screenless mode.

<img width="848" height="511" alt="{95B6566B-4FC0-4811-BC6A-E65B79E3DED7}" src="../../images/f4359f48-c998-4e52-a119-e088b38f0a26.png" />

If the type did not change: close the window with the X and run the `COLOR` macro again. Sometimes the screen does not have time to refresh.

**Tip:** If several spools have the same color and type, the printer will automatically switch to the next spool when the first one runs out. This is called "endless spool mode".

---

## PRINT
## Print menu

This window opens automatically when you start printing, if the `SAVE_ZMOD_DATA SILENT=0` parameter is set by default.

Alternative: with the [ORCA_FF](/Global/#orca_ff) parameter, spools for colors are chosen right in OrcaSlicer or Flash Studio when sending a print.

For spool selection in original OrcaSlicer, you can also use [Z-Mod Printer Agent](OrcaSlicer.md).

<img width="851" height="582" alt="{8C3C174F-A553-405C-8228-7BC8EB293094}" src="../../images/d8089f7d-fcf5-4a47-b664-a27db8b7e9d8.png" />

**How to understand what is written here:**

- In the left column are tool numbers and colors from the file passed from the slicer.
- In the right column are spool numbers and colors loaded/used on the printer.
- `Cube.gcode` – this is the name of the file being printed.
- `1: PETG ->` – this is the first color from the file (orange PETG). It is printed with filament from spool 3 (orange PETG).
- `2: PLA ->` – this is the second color (gray PLA). It is printed with filament from spool 4 (blue PLA). Because there are no other PLA plastics in the printer.
- `3: PETG ->` – the third color (black PETG), printed from spool 3 (orange PETG). Because there are no other PETG plastics in the printer.
- `4: PETG-CF ->` – the fourth color (blue PETG-CF), printed from spool 1 (black PETG-CF). Because there are no other PETG-CF plastics in the printer.

If the image looks like this:

<img width="837" height="571" alt="{013853B5-7E63-4AA0-9C1E-2243920F9FAD}" src="../../images/a1bdc9e5-314d-4e69-9a73-5010faf4b233.png" />

This means that you have disabled the auto color matching option and/or file scanning. You can click the `AUTO_SELECT_COLORS` button or enable it in global parameters:
```
SAVE_ZMOD_DATA SCAN_FILE_COLORS=1 AUTO_ASSIGN_COLORS=1
```

[It is strongly recommended to enable the preprocessor](/Global/#force_md5)

---

### Bed mesh building and AUTO PA

There are two important buttons in the print menu:

**Leveling (Bed mesh):**

- `Probe bed mesh` — before printing, automatic bed mesh building will be performed.
- `Do not probe bed mesh` — the previously saved mesh will be used.

**Auto PA (Automatic Pressure Advance selection):**

- If the `Auto PA` button is active (green), then **before printing** the printer will automatically select the optimal Pressure Advance value for each used extruder.
- The process takes several minutes, but significantly improves the quality of corners and thin elements.
- **By default, the measured PA value is limited to 0.04, so Auto PA is only recommended for PLA. For other materials, disable Auto PA and use the PA values from the slicer.**
- If `Auto PA` is off, the PA values from the slicer will be used.

See [`zmod_color` settings](#zmod_color) for the Auto PA options.

**Purging all extruders without Auto PA.** By default only the first extruder is purged at print start. To purge all used extruders, enable the global parameter [PURGE_ALL_EXTRUDERS](/Global/#purge_all_extruders): `SAVE_ZMOD_DATA PURGE_ALL_EXTRUDERS=1`

---

## Fine tuning

Does not work with the factory screen view, so you first need to [turn off the native printer screen](/System/#display_off) using the `DISPLAY_OFF` macro.

**How to find these settings:**

1. Click the "Configuration" tab.
2. Find and open the `mod_data` folder.
3. In this folder, find and open the `filament.json` file.

<img width="480" height="826" alt="{F5EAE8D4-1A9F-4E6C-99A1-B609A331E82D}" src="../../images/4b7b5f91-b3ff-4c75-824d-4ec06e2ac6de.png" />

In this file, for each plastic type (PLA, ABS, PETG, etc.) there is a list of numbers. Here is what they mean:

| Parameter | Default | Description |
|---|---|---|
| `temp` | 220 | Temperature to which the nozzle is heated to change filament. The value depends on the material type |
| `temp_manual` | 250 | Purge temperature in manual mode (when loading through the menu). |
| `temp_wait` | 120 | Idle temperature — the nozzle cools down to it after purging. |
| `filament_drop_length` | 50 | **Drop length.** How many millimeters of plastic the printer will extrude into the trash bin before printing; `0` disables moving to the trash bin. |
| `filament_full_length` | 600 | **Tube length.** Maximum length of filament consumed after the runout sensor triggers. |
| `filament_tube_length` | 295 | Filament loading length when inserting a new spool. |

In screenless mode, during automatic filament replacement, the printer tries to initiate the change on sparse infill within the last 50 mm of this length. With 600 mm, this is possible from 550 mm onward. If there is no suitable infill or the feature type is unknown, the full configured length is used. Manual mode (`Manual`) is unchanged.

**Default temperatures for different materials:**

| Material | `temp` | `temp_manual` | `temp_wait` |
|---|---|---|---|
| PLA | 220 | 250 | 120 |
| PETG | 240 | 270 | 140 |
| PLA-CF | 220 | 250 | 120 |
| PETG-CF | 240 | 270 | 140 |
| ABS | 250 | 280 | 150 |
| ASA | 250 | 280 | 150 |
| SILK | 220 | 250 | 120 |
| PET-CF | 270 | 300 | 170 |
| PAHT-CF | 280 | 310 | 180 |
| S-PAHT | 280 | 310 | 180 |
| S-MULTI | 270 | 300 | 170 |
| PA-CF | 270 | 300 | 170 |
| HIPS | 250 | 280 | 150 |
| PVA | 220 | 250 | 120 |
| TPU-90A | 220 | 250 | 120 |
| TPU-95A | 220 | 250 | 120 |
| TPU-64D | 220 | 250 | 120 |
| BVOH | 210 | 240 | 110 |
| ASA-CF | 290 | 320 | 190 |
| ASA-GF | 250 | 280 | 150 |
| ABS-GF | 250 | 280 | 150 |
| PPA-CF | 290 | 320 | 190 |
| PPS-CF | 290 | 320 | 190 |

### Advanced parameters

| Parameter | Default | Description |
|---|---|---|
| `trash_x` | 275.0 | X coordinate of the trash bin. |
| `trash_y` | 254.0 | Y coordinate of the trash bin. |
| `trash_z` | 10.0 | Z coordinate of the trash bin. |
| `wiper_x` | 266.50 | X coordinate of the nozzle cleaning place (rubber). |
| `wiper_y` | 13.80 | Y coordinate of the nozzle cleaning place. |
| `wiper_z` | 1.0 | Z coordinate of the nozzle cleaning place. |
| `fan_speed` | 255.0 | Fan speed (from 0 to 255) when cooling the nozzle after purging. |

> **Warning!** Changing parameters in the advanced section may lead to incorrect printer operation, filament jams or breakdowns. Change them only if you fully understand what each parameter is responsible for and what the consequences may be.

---

## Global parameters

To prevent the color selection window from showing at the start of printing, use the global parameter
**SILENT**:
- `0` — show the window (default)
- `1` — do not show the window, use previously set colors
- `2` — do not show the window; if auto-matching fails, show the selection menu
```
SAVE_ZMOD_DATA SILENT=1
```

---

To enable scanning of gcode files for information about tools, colors and materials, use the parameter
**SCAN_FILE_COLORS**.
```
SAVE_ZMOD_DATA SCAN_FILE_COLORS=1
```
You can also set the value:
- `0` — disable the parameter
- `1` — full scan of the Gcode file
- `2` — check only the data prepared by the slicer script, without scanning the entire file
**!If file scanning is disabled**, the printer does not know how many extruders are used, so **Auto PA will be run for all spools**

!!! note
    For 3MF files, auto-matching and scanning are enabled automatically

---

To enable **automatic color matching** from the gcode file with physical spools, use the parameter
**AUTO_ASSIGN_COLORS**. For this function to work, file scanning must be enabled.
```
SAVE_ZMOD_DATA AUTO_ASSIGN_COLORS=30
```
You can configure your own values for aborting printing in silent mode by adding the following numbers:
- `1` — printing continues even if auto color assignment failed
- `2` — At least one material does not match (for example, gcode says ABS, but you only have PLA loaded)
- `4` — At least one color does not match at all (usually because file scanning is disabled)
- `8` — At least one color matches poorly
- `16` — The same physical spool was assigned to more than one tool index in the file
For example, using the value `30` will abort printing in silent mode if any problems with automatic assignment occur, and `AUTO_ASSIGN_COLORS=6` (2+4) will abort printing if at least one material does not match + at least one color does not match at all.

!!! note
    For 3MF files, auto-matching and scanning are enabled automatically


---

To automatically turn off heating of unused hotends during multi-color printing, use the parameter **unused_extruders_off_time**. It sets the timeout (in minutes) after which heating of an idle hotend will be turned off to avoid filament degradation and unnecessary energy use.

```
SAVE_ZMOD_DATA unused_extruders_off_time=5
```

Details: [UNUSED_EXTRUDERS_OFF_TIME](/Global/#unused_extruders_off_time).

You can set the following values (in minutes):
* `0` — function disabled (hotend heating is not turned off during idle)
* `5`, `10`, `20`, `40`, `60` — time after which heating of the unused hotend will be turned off

**Important:** For this option to work correctly, **Ooze prevention** must be enabled in the slicer (`Print settings` > `Multimaterial` > `Ooze prevention`). Without it, the printer cannot correctly handle the temperature modes of idle hotends during filament change.

<img width="375" height="143" alt="{2CA02C09-7658-478E-A2A3-F7A9E9A077F2}" src="../../images/6340a479-62a8-4476-93f1-c4054a279618.png" />

[`RESTORE_T_ACCEL`](Global.md#restore_t_accel) controls whether acceleration and SCV are restored after a filament change with the native screen disabled.

---

### Z-Mod Klipper C5

Use [KLIPPER_C5](Global.md#klipper_c5) to switch the host Klipper version. `1` selects Z-Mod Klipper C5 (default); `0` selects stock Klipper. No MCU firmware change is required.

```gcode
SAVE_ZMOD_DATA KLIPPER_C5=1
```

Reboot the printer.

---

## `zmod_color` settings: tool changes, Auto PA and filament types { #zmod_color }

These settings are only for use with the **native screen disabled** (`DISPLAY_OFF`).

In Fluidd, open `mod_data/user.cfg` and add the options you want under a single `[zmod_color]` section. Restart Klipper. Z-Mod updates preserve this file.

| Option | Default | Purpose |
| --- | --- | --- |
| `pa_min` | `0.010` | Lower Auto PA limit, at least 0.01. |
| `pa_max` | `0.040` | Upper Auto PA limit, 0.02–0.100 and at least `pa_min`. |
| `pa_count` | `3` | Number of Auto PA passes, from 1 to 10. |
| `orca_lanes` | `True` | Publish filament color and type to Moonraker for OrcaSlicer. Requires the native screen to be disabled. Publishing is skipped when HelixScreen manages colors. Sync requires the `Moonraker` printer agent. |
| `filament_TYPE` | depends on type | Purging temperature for type `TYPE`, in °C. Loading uses +30 °C and standby uses −100 °C relative to this value. |
| `hide_filament_types` | empty | Comma-separated types to hide from the selection menu. |
| `retry` | `5` | Number of attempts to pick up or park an extruder in its dock (parking pocket). |
| `t_accel` | `8000` | Carriage acceleration during extruder pickup and docking, mm/s². |
| `t_end_accel` | `20000` | Carriage acceleration after extruder pickup or docking, mm/s². |
| `t_travel_speed` | `500` | Fast carriage approach speed to the dock, mm/s. |
| `t_dock_speed` | `90` | Carriage speed when entering the dock, mm/s. |
| `t_undock_speed` | `80` | Carriage speed when leaving the dock, mm/s. |
| `t_grab_exit_speed` | `25` | Slow exit after `MOTOR_GRAB2`, mm/s. |
| `t_return_speed` | `500` | XY return after a tool change with the native screen disabled, mm/s. |
| `plate_z` | `0.061` | Z correction for plate thickness, mm. |

In OrcaSlicer, “Sync filament” is available when connected via [Octo/Klipper](/Recommendations/#send-files-via-octoklipper-for-printing) with the `Moonraker` printer agent.

Auto PA uses steps of 0.005. Disable the native screen to add or hide filament types. The example adds the `NEWTYPE` type.

```ini
[zmod_color]
filament_NEWTYPE: 300
hide_filament_types: PLA-CF,PETG-CF,SILK
```

---

## AFC panel

The IFS slots (AD5X) and toolheads (Creator 5 Pro) are shown in Fluidd and Mainsail as a standard AFC panel. Works both with and without the native screen.

<img width="875" height="327" alt="AFC" src="../../images/fd2e6473-9a05-4f93-b47b-211243470e4a.png" />

### Enabling

`SAVE_ZMOD_DATA AFC=1`, then restart Klipper. To disable: `SAVE_ZMOD_DATA AFC=0`.

### Features

- Color, type and filament presence in each slot.
- Change color and type, load and unload right from the panel.
- Lane selection window before printing in Fluidd (1.37.3+) and Mainsail: the mapping of file tools to slots is sent together with the print command, and the color selection window does not appear after it. The map can also be changed during a print.
- Mappings are kept between prints by default. To reset them after print completion or cancellation, set `SAVE_ZMOD_DATA AFC_RESET=1`. Mappings are always preserved on print errors and Klipper restarts. See [AFC_RESET](/Global/#afc_reset).
- The AFC window has "Bed mesh" and "Auto PA" (Creator 5 Pro only) toggles. They change the global settings immediately, before you press "Print".
- Printing via the FlashForge protocol (OrcaSlicer, Flash Studio) uses the mapping from the slicer and starts right away, with the usual preparation (KAMP, MD5 check).
- Printing without a mapping (OrcaSlicer via Moonraker, GuppyScreen, KlipperScreen, macros) shows the color selection window or runs automatic matching, depending on the settings, just as without AFC.
- The infinite spool button reports that the replacement is picked by filament type and color.

Spool assignments and filament usage tracking: [Spoolman](/Spoolman/#spoolman-and-afc).

### zmod_afclite plugin

The zmod_afclite plugin has been removed and replaced by built-in AFC support. On update:

- if the plugin was enabled, it is disabled and AFC is enabled automatically;
- the plugin is removed from the Moonraker configs and its directory is deleted.

### Acknowledgements

Thanks to [DIEHARDave](https://github.com/DIEHARDave) for the [zmod_afclite](https://github.com/DIEHARDave/zmod_afclite) plugin, which showed the way and the solution.

---

## VDS dryer (vds_sync plugin) { #vds }

The external [vds_sync](https://github.com/EdenNelson/vds-sync/blob/main/Readme.md) plugin connects the FlashForge VDS dryer to Klipper. It sets each dryer chamber's material on the native screen from the filament in the tools fed from that chamber, so the screen offers that material's recommended drying temperature and time. Drying is started on the screen as usual or with `VDS_START`; setting the material never starts it.

### Enabling

1. Run `PLUGINS` and enable `vds_sync`.
2. Run `VDS_MAP` and choose, for each tool, the chamber its spool sits in (A, B or none). At most 2 spools per chamber.
3. Pick a material once on the dryer screen (this creates `device_config.conf`).

### Commands

- `VDS_SYNC` — set the chamber materials now.
- `VDS_AUTO_SYNC ENABLE=1` — set the material by itself after a filament load or unload and after a material change (also a button in the `VDS_MAP` window).
- `VDS_STATUS`, `VDS_START`, `VDS_STOP`, `VDS_DEHUMIDIFY` — dryer status and control from Fluidd and Mainsail. Status for Home Assistant: `printer.vds_sync`.

### Features

- Works with and without the native screen. With the native screen the dryer port is shared: for each exchange the native screen program is paused, usually for under 1 s (at most about 1.5 s). The plugin leaves the port alone while printing and for 60 s after the printer was busy.
- When a chamber holds different filaments, the material with the lowest drying temperature is chosen. Temperatures and times come from the native screen's table.
- Without the native screen only `device_config.conf` is written; the screen reads it at its next start.
- Tested on Creator 5 Pro with firmware 2.0.2. Creator 5 and firmware 1.9.9 and 2.0.0 should work but are not tested.

More: [plugin description](https://github.com/EdenNelson/vds-sync/blob/main/Readme.md).

---

## Add your own colors

For these settings to work, you need to turn off the native printer screen using the `DISPLAY_OFF` macro.

To add or rename a color, open `mod_data/color/en.json` (use your language instead of `en`) and add a new color or rename an existing one.

For the color name to be displayed, the color name must start with an underscore `_`.

**Important:** the first 24 colors (indices 0–23) must retain their original HEX codes and order, as shown below. You may rename them, but append new colors only to the end of the list. On C5/C5 Pro, filament colors are stored by palette index. If you previously changed the color order, restore it and select the filament colors again for all extruders.

The native firmware supports only the first 24 colors. When starting with the native screen enabled, assigned custom colors are replaced with the stock black (`161616`, index 23).

**Example:**
```json
{
   "ffffff": "white",
   "fef043": "bright yellow",
   "dcf478": "light green",
   "0acc38": "green",
   "067749": "dark green",
   "0c6283": "blue-green",
   "0de2a0": "turquoise",
   "75d9f3": "light blue",
   "45a8f9": "blue",
   "2750e0": "dark blue",
   "46328e": "purple",
   "a03cf7": "bright purple",
   "f330f9": "magenta",
   "d4b0dc": "lilac",
   "f95d73": "pink",
   "f72224": "red",
   "7c4b00": "brown",
   "f98d33": "orange",
   "fdebd5": "beige",
   "d3c4a3": "light brown",
   "af7836": "terracotta",
   "898989": "gray",
   "bcbcbc": "light gray",
   "161616": "black",
   "fffff1": "_transparent"
}
```

The label `_transparent` will be displayed on the buttons.

---

## Extruder dock calibration

> Works only **without the native screen** (`display_off` mode), while idle.

`CALIBRATE_DOCK` determines the X and Y coordinates of the selected extruder's dock. Use this macro if an extruder is difficult to pick up or park, for example after repairing the tool-changing mechanism. This is not nozzle offset calibration (`CALIBRATE_EXTRUDERS`).

**How to run:**

1. Lower the bed, clear the carriage's travel area, turn off all nozzle heaters and let the nozzles cool below 50 °C. The carriage must be empty and all four extruders must be parked.
2. Run `CALIBRATE_DOCK` from the calibration menu or the Fluidd/Mainsail console. Select T0, T1, T2 or T3.
3. Once the motors are disabled, manually move the carriage fully onto the selected extruder without excessive force.
4. Remove your hands from the printer and click Start. Do not touch the carriage during automatic measurement.
5. The printer picks up the extruder, measures its X and Y positions, returns it to its dock and saves the coordinates automatically. The result dialog shows the old and new values and the difference in millimeters.
6. Click Close or Next to select another extruder.

Before automatic measurement begins, you can cancel the procedure with Cancel. If the carriage remains at a dock, do not start a print until you have made sure all tools are parked and the carriage is empty.

You can select a tool directly with the `T` parameter (0–3); manual positioning and confirmation are still required:

```
CALIBRATE_DOCK T=0
```

The automatic part takes about 30 seconds per extruder. You do not need to calibrate all four in succession.

---

## Extruder calibration

> Works only **without the native screen** (`display_off` mode).

Extruder calibration allows the printer to know the exact position of each of the four nozzles relative to each other. This is necessary for high-quality multi-color printing.

**When to calibrate:**
- After replacing or repairing an extruder.
- If you notice that colors do not align on the model (offset in X, Y or Z).

**How to run:**

1. **Remove the build plate** from the bed!
2. Run the `CALIBRATE_EXTRUDERS` macro from the menu or enter in the console:
   ```
   CALIBRATE_EXTRUDERS
   ```
3. A confirmation window will appear. Click `OK`.

**What will happen:**

- The printer will perform homing (G28).
- Heat the bed to 65°C.
- Take the selected extruders in turn (all four by default).
- For each extruder: heat the nozzle, perform a purge, clean against the rubber, then use sensors to determine the exact X, Y and Z coordinates.
- The results are automatically written to `rw/extruder.json`.
- At the end, the printer will output the found offsets for each extruder to the console.

**Selective calibration:**

Use `T0`, `T1`, `T2`, `T3` to select extruders: `1` — calibrate (default), `0` — skip. The TS measuring station is always calibrated. If `extruder.json` is read successfully, existing offsets of skipped extruders are preserved.

Only T2:

```
CALIBRATE_EXTRUDERS T0=0 T1=0 T3=0
```

Only T0 and T3:

```
CALIBRATE_EXTRUDERS T1=0 T2=0
```

**Additional parameters** (for advanced):

| Parameter | Default | Description |
|---|---|---|
| `BED_TEMP` | 65.0 | Bed temperature during calibration |
| `SEARCH` | 14.0 | Sensor search radius (mm) |
| `HOVER` | 0.6 | Hover height above the point |
| `SAFE_Z` | 10.0 | Safe Z height |

**Example with parameters:**

```
CALIBRATE_EXTRUDERS BED_TEMP=70 SEARCH=12
```

> **Warning!** Do not interrupt calibration. The process takes several minutes.

---

## VFA calibration

> Works only **without the native screen** (`display_off` mode).

VFA (Vertical Fine Artifacts) calibration allows reducing vertical artifacts on the print surface caused by stepper motor resonances.

**How to run:**

Enter in the console:
```
CALIBRATE_VFA T=0
```

Where `T=0` is the extruder number (0–3) that will be used during calibration.

With an up-to-date Z-Mod version supporting alternative calibration, you can explicitly select the algorithm:

- `CALIBRATE_VFA T=0 ALTERNATIVE=0` — stock (recommended).
- `CALIBRATE_VFA T=0 ALTERNATIVE=1` — algorithm from OpenCreator.

Both variants automatically save the results with `SAVE_CONFIG` after successful calibration and graph generation. No manual save is needed. Without `ALTERNATIVE`, the configuration setting is used (stock by default).

**What will happen:**

- The printer will take the specified extruder.
- Reset all G-code offsets.
- Move the head to the bed center (X130 Y130).
- Run the selected VFA algorithm (on native Klipper without Z-Mod support, run the factory calibration).
- Return the extruder to its place.
- Generate graphs when using Z-Mod Klipper, save the configuration (`SAVE_CONFIG`), and restart Klipper.

> **Tip:** It is recommended to perform VFA calibration when visible vertical stripes appear on the print surface.

[VFA study: stock algorithm versus the algorithm from OpenCreator, results and recommendations](vfa.md).

### Temporarily disabling VFA compensation { #vfa_settings }

`DISABLE_VFA_SETTINGS` — disable VFA compensation.

`ENABLE_VFA_SETTINGS` — restore the previous coefficients.

These commands are available in Z-Mod Klipper outside printing and pause. Configuration settings and Input Shaper are unchanged. Compensation is enabled again after restarting Klipper. Enable compensation before VFA calibration; `VFA_GRAPH` can also run with compensation disabled.

### VFA diagnostics (`VFA_GRAPH`) { #vfa_graph }

The `VFA_GRAPH` command checks how effective VFA calibration is by measuring vibrations with and without compensation. It does not change calibration settings.

Requires a Z-Mod Klipper version that supports `VFA_GRAPH`. Clear the build plate before starting. The test cannot run while printing or paused.

In Fluidd, click **VFA_GRAPH** in the calibration section, or enter the following in the console:

```gcode
VFA_GRAPH
```

By default, the test uses tool T0, both X and Y motors, both directions, and speeds from 20 to 320 mm/s in 10 mm/s steps.

Optional parameters:

- `T=0` — tool number (0–3).
- `AXIS=XY` — both motors; `X` or `Y` — one motor.
- `MIN_SPEED=20`, `MAX_SPEED=320`, `STEP=10` — speed range and step. Maximum allowed speed is 400 mm/s, subject to the current printer limit.
- `REPEAT=1` — number of repeats (1–10). Use `REPEAT=3` for a more reliable comparison.
- `ADAPTIVE=1` — adaptive pass length; `ADAPTIVE=0` — full diagonal.

Example of an extended test:

```gcode
VFA_GRAPH MAX_SPEED=400
```

Find the results under **Configuration → mod_data/vfa/YYYYMMDD_HHMM**. Acceleration graphs, estimated sensor displacement graphs and measurement CSV files are saved for each motor, along with the overall summary `summary.json`.

Red curves show vibrations without compensation, green curves with compensation. Lower amplitudes are better. Longitudinal vibrations are parallel to the toolhead trajectory; transverse vibrations are perpendicular to it. The overall result is based on the median transverse displacement amplitudes up to 400 Hz.

Orange shading marks frequencies above 400 Hz, where the sensor may underestimate amplitudes. Measurements are limited to 720 Hz and 45% of the actual sampling rate. The console and graphs list speeds with a notable increase in transverse vibration (at least 20% and 0.05 µm, up to 400 Hz). Crosses mark these points on the displacement graphs. These thresholds flag problematic points; they do not represent sensor accuracy.

[Detailed VFA diagnostics documentation](https://github.com/ghzserg/zmod_klipper_c5/blob/main/docs/VFA_GRAPH.md)

---

## `T_INFO` macro

The `T_INFO` macro shows the current state of all extruders and printer sensors.

**How to run:**
```
T_INFO
```

**What will be output to the console:**

```
// T0: home
// T1: HEAD
// T2: home
// T3: home
// Door: Close
// Top: Close
// Offset: X=0.000 Y=0.000 Z=0.061 (0.000)
```

**How to read:**

- `home` — the extruder is in its place (in the dock, or parking pocket).
- `HEAD` — the extruder is installed on the print head.
- `?` — undefined state (sensors did not trigger).
- `ERROR (both)` — error: the extruder is both home and on the head (sensor desync).
- `Door` — front door state (`Close` / `Open`).
- `Top` — top cover state (`Close` / `Open`).
- `Offset` — current G-code offsets along the X, Y, Z axes.

---

## Ventilation modes

Creator 5 Pro is equipped with a chamber ventilation system with several fans. Proper ventilation control is critically important for the print quality of different materials.

**External intake (PLA, TPU):**

The `AIR_CIRCULATION_EXTERNAL` macro turns on chamber exhaust and fresh air supply. It is needed for PLA and TPU so the plastic cools quickly and does not soften from chamber heat.
```
AIR_CIRCULATION_EXTERNAL
```
| Fan | Speed |
|---|---|
| `chamber_fan` (exhaust) | 0.5 |
| `chamber_cool_fan` (cooling) | 0.7 |
| `chamber_heat_fan` (heating) | 0.0 |
| `chamber_loop_fan` (circulation) | 0.0 |

**Internal circulation (ABS, ASA):**

The `AIR_CIRCULATION_INTERNAL` macro turns on internal circulation and chamber heating. It is needed for ABS and ASA to avoid delamination and warping from temperature changes.
```
AIR_CIRCULATION_INTERNAL
```
| Fan | Speed |
|---|---|
| `chamber_fan` (exhaust) | 0.0 |
| `chamber_cool_fan` (cooling) | 0.0 |
| `chamber_heat_fan` (heating) | 0.9 |
| `chamber_loop_fan` (circulation) | 0.3 |

**Stopping ventilation:**
The `AIR_CIRCULATION_STOP` macro completely turns off all chamber fans.
```
AIR_CIRCULATION_STOP
```

### Where to add ventilation macros

> **Recommendation:** It is best to add ventilation macro calls to the **filament code** in the slicer. This will ensure automatic mode switching when the material changes.

**In OrcaSlicer:**

1. Open filament settings.
2. Go to the "Filament Settings" tab.
3. In the **Filament start G-code** field, add the needed macro:
   - For PLA: `AIR_CIRCULATION_EXTERNAL`
   - For ABS: `AIR_CIRCULATION_INTERNAL`
   - For TPU: `AIR_CIRCULATION_EXTERNAL`

**Example for PLA:**
```
; Filament start gcode
AIR_CIRCULATION_EXTERNAL
```

**Example for ABS:**
```
; Filament start gcode
AIR_CIRCULATION_INTERNAL
```

Thus, during multi-color printing with different materials, ventilation will automatically switch to the required mode for each extruder.

---

## Print acceleration

To disable the firmware slowdowns on short perimeters, open the Fluidd web interface -> left column -> `Configuration` tab -> `mod_data`/`user.cfg` and add three lines:

```
[printer]
short_move_limit: False
short_extrude_move_limit: False
```

Starting with factory firmware 1.9.9, this setting significantly speeds up printing, but can cause printer crashes when printing with fuzzy skin.

---

## virtual_sdcard settings

Options for C5/C5 Pro with or without the native screen.

| Option | Z-Mod default | `False` | `True` |
| --- | --- | --- | --- |
| `enable_speed_return` | `False` | The head returns to the model after picking up the hotend along the path and at the speed set by the slicer. | Returns at 600 mm/s along a path chosen by the firmware. Collisions with the edges of the prime tower are possible. |
| `enable_preheat` | `False` | Disables predictive G-code scanning, reducing CPU and disk load. OrcaSlicer calculates preheating more accurately. | Enables built-in predictive nozzle preheating when more than two nozzles are used within a short time. The printer cannot heat more than two nozzles simultaneously. |
| `ignore_fan_when_chamberHeat` | `True` | Exhaust fan commands from the print file run as usual. | When `M141` or `M191` with a temperature above zero is executed from the print file, the exhaust fan is turned off and subsequent `M106 P3` commands from the file are ignored until `M141 S0` or `M191 S0`. |

The exhaust fan blocking state is preserved during a pause and reset when a new file is loaded. Manual exhaust fan control and control of other fans are not blocked.

To change the options, add the required lines to `mod_data/user.cfg`. For example, to disable all three functions:

```
[virtual_sdcard]
enable_speed_return: False
enable_preheat: False
ignore_fan_when_chamberHeat: False
```

If the `[virtual_sdcard]` section already exists in this file, add the options to the existing section. Save the file and restart Klipper after printing has finished.

---

## Disabling the open door notification

To remove notifications about an open cover or door in screenless mode:

Add to `mod_data/user.cfg`:

```
[gcode_button topDoor]
press_gcode:
release_gcode:

[gcode_button frontDoor]
press_gcode:
release_gcode:
```

---

## Disabling the color selection window when inserting filament

To stop the color and type selection window from appearing when filament is inserted in screenless mode:

Add to `mod_data/user.cfg`:

```
[gcode_macro _SENSOR_INSERT_HANDLER]
gcode:
```
