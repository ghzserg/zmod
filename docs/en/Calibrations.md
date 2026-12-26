<h1 align="center">Calibrations</h1>

A macro is a small program written in Klipper/Gcode language.

It can be called from:

- A GCODE file
- The Fluidd/Mainsail console (press the English letter `C` in Fluidd)

!!! note
    *The value in parentheses is the default value*

---

!!! tip
    [Printer Calibration for Beginners](/SetupCalibrations/#printer-calibration-for-beginners)

---

### BED_LEVEL_SCREWS_TUNE

Bed screw leveling calibration ([guide](https://www.klipper3d.org/Manual_Level.html#adjusting-bed-leveling-screws-using-the-bed-probe)).
Parameters:

- `EXTRUDER_TEMP` — extruder temperature (default: `240`)
- `BED_TEMP` — bed temperature (default: `80`)

Measures the distance between the nozzle and bed screws, provides adjustment instructions, saves temperatures to avoid reheating, and waits for user confirmation. Users must manually reset temperatures after completion.

---
### CALIBRATE_DOCK

Extruder dock calibration for Creator 5 / Creator 5 Pro (without the native screen). [CALIBRATE_DOCK](C5PRO.md#extruder-dock-calibration).

---

### LOAD_CELL_TARE

Reset load cell weight. Used during bed calibration.

---
### PID_TUNE_BED

Bed PID calibration.

- `TEMPERATURE` — bed temperature (default: `80`)

Automatically calls `SAVE_CONFIG` after calibration. See also [NEW_SAVE_CONFIG](/Main/#new_save_config).

To disable auto-save, use:
```gcode
PID_CALIBRATE HEATER=heater_bed TARGET={temperature}
```

---
### PID_TUNE_EXTRUDER

Extruder PID calibration.
Parameters:

- `TEMPERATURE` — extruder temperature (default: `245`)
- `COOLER` — fan speed (0-100, default: `100`)

Calibrate PID at your printing temperature and cooling settings.
Automatically calls `SAVE_CONFIG` after calibration.

To disable auto-save, use:
```gcode
PID_CALIBRATE HEATER=extruder TARGET={temperature}
```

---
### ZSHAPER

Input shaper calibration.
Results are stored on the "Configuration" tab -> `mod_data`:

- `calibration_data_x.png`
- `calibration_data_y.png`
- CSV files

Read [fix_scv](/Global/#fix_scv)

[Graph visualization tool](https://github.com/theycallmek/Klipper-Input-Shaping-Assistant/releases).

---
### BELT_WARMUP

Moves the carriage after belt tensioning to settle the belts before measuring again. The carriage moves along X, Y and diagonals, then stops at the left edge, halfway along Y.

- `LOOPS` — number of cycles (1–10, default: 3).

Supports AD5M, AD5M Pro, AD5X, C5 and C5 Pro with stock or Z-Mod Klipper. On C5/C5 Pro the tool is docked first. Clear the build plate before starting. Cannot run during printing or pause.

Example: `BELT_WARMUP LOOPS=3`.

Original implementation by [@DimaM32 (Telegram)](https://t.me/DimaM32).

---

### BELTS_SHAPER_CALIBRATION

CoreXY belt frequency analysis using a half-axis test.

- `SPECTROGRAM` — `0` = disable spectrogram, `1` = enable (default: `1`)

**Requirements:**

- 256 MB RAM
- Enabled SWAP

---
### KAMP

!!! note "Fast KAMP"
    KAMP is enabled automatically and works without slow object exclusion. For 3MF the KAMP data is available instantly, for G-code — after the file is scanned.

Adaptive bed mesh calibration with nozzle cleaning.
Parameters:

- `EXTRUDER_TEMP` — extruder temperature (default: `240`)
- `BED_TEMP` — bed temperature (default: `80`)

**Usage in Orca:**
Add as the first line:
```gcode
KAMP EXTRUDER_TEMP=[nozzle_temperature_initial_layer] BED_TEMP=[bed_temperature_initial_layer_single]
```

**Recommended:** Use [START_PRINT](/Main/#start_print) with `SAVE_ZMOD_DATA PRINT_LEVELING=1 USE_KAMP=1` and `SAVE_ZMOD_DATA CLEAR=LINE_PURGE` to utilize purge areas.

[Bed leveling options](/FAQ/#what-options-are-available-for-bed-leveling)

---
### AUTO_FULL_BED_LEVEL

Full bed leveling with nozzle cleaning.
Parameters:

- `EXTRUDER_TEMP` — extruder temperature (default: `230`)
- `BED_TEMP` — bed temperature (default: `80`)
- `PROFILE` — mesh profile name (default: `auto`)
- `SAVE` — automatically save the bed mesh (default: `1`)

**Usage in Orca:**
```gcode
AUTO_FULL_BED_LEVEL EXTRUDER_TEMP=[nozzle_temperature_initial_layer] BED_TEMP=[bed_temperature_initial_layer_single]
M190 S[bed_temperature_initial_layer_single]
M104 S[nozzle_temperature_initial_layer] T{single_extruder_multi_material ? 0 : initial_extruder}
```

**Recommended:** Use [START_PRINT](/Main/#start_print) with `SAVE_ZMOD_DATA PRINT_LEVELING=1`.

When the mesh calibration is performed, the starting zero is calibrated.

[Bed leveling options](/FAQ/#what-options-are-available-for-bed-leveling)

---

### LOAD_ZOFFSET_NATIVE 

Move the z-offset from the native screen to screenless mode. _Not required for Creator 5 / Creator 5 Pro._

[How Z-Offset Works on Your Printer](/SetupCalibrations/#how-z-offset-works-on-your-printer)
