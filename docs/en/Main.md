<h1 align="center">Main</h1>

A macro is a small program written in Klipper/Gcode language.

It can be called from:

- A GCODE file
- The Fluidd/Mainsail console (press the English letter `C` in Fluidd)

!!! note
    *The value in parentheses is the default value*

---

### START_PRINT

Replaces the default start G-code.
**For printers with a native screen**, add `M140`/`M190 S[bed_temp]` and `M109`/`M104 S[nozzle_temp]`.

Parameters:

- `EXTRUDER_TEMP` — extruder temperature (default: `245`)
- `BED_TEMP` — bed temperature (default: `80`)
- `MESH` — bed mesh profile name to load (empty = no mesh is loaded; if the profile does not exist, it will be created)
- `FORCE_LEVELING` — force bed leveling (default: `False`)
- `FORCE_KAMP` — build an adaptive bed mesh (KAMP, default: `False`).
  *Recommended to add `SAVE_ZMOD_DATA CLEAR=LINE_PURGE` to use purge areas for KAMP.*

- `Z_OFFSET` — set Z offset (default: `0.0`)
- INTERNAL - For the PRO version when operating without the native screen, 1 - enable internal recirculation (0)
- EXTERNAL - For the PRO version when operating without the native screen, 1 - enable external recirculation (0)

**Notes:**

- Any calibration (e.g., `FORCE_KAMP`/`FORCE_LEVELING`) triggers [CLEAR_NOZZLE](/Main/#clear_nozzle).
- [`ZSSH_RELOAD`](/Zmod/#zssh_reload) is called during `START_PRINT` to restore SSH if needed.

In OrcaSlicer, [Z-Mod Printer Agent](OrcaSlicer.md) can [configure G-code automatically](OrcaSlicer.md#automatic-g-code-setup). A manual example follows.

**Start G-code for OrcaSlicer (with or without the native screen):**
Replace the entire current start G-code with:
```gcode
START_PRINT EXTRUDER_TEMP=[nozzle_temperature_initial_layer] BED_TEMP=[bed_temperature_initial_layer_single]
{single_extruder_multi_material ? "; T0" : "T" + initial_extruder}
M190 S[bed_temperature_initial_layer_single]
M104 S[nozzle_temperature_initial_layer] T{single_extruder_multi_material ? 0 : initial_extruder}
SET_PRINT_STATS_INFO TOTAL_LAYER=[total_layer_count]
```

**Layer tracking in Fluidd:**
Add to start G-code:
```gcode
SET_PRINT_STATS_INFO TOTAL_LAYER=[total_layer_count]
```
Add to layer change G-code:
```gcode
SET_PRINT_STATS_INFO CURRENT_LAYER={layer_num + 1}
```

To speed up KAMP, [set the file header G-code in OrcaSlicer](/Setup/#orca-file-header-gcode).

[Bed leveling options](/FAQ/#what-options-are-available-for-bed-leveling)

---

#### Global flags (set via [`SAVE_ZMOD_DATA`](/Global/#print-startbed-mapping-parameters-start_print)):

- `PRECLEAR` — pre-nozzle cleaning in `CLEAR_NOZZLE`: `0` = disable, `1` = enable (default: `0`).
- `CLEAR` — nozzle cleaning method (`LINE_PURGE`).
- `PRINT_LEVELING` — enable bed leveling for every print: `0` = disable, `1` = enable (default: `0`).
- `USE_KAMP` — use adaptive bed mesh (KAMP) where possible: `0` = disable, `1` = enable (default: `0`).
- `DISABLE_PRIMING` — disable nozzle priming: `0` = enable, `1` = disable (default: `0`).
- `FORCE_MD5` — verify file MD5 hashes and delete the file on mismatch (default: `1`).
    > Note: Only applies when sending G-code. Not required for 3MF.

    1. Select and download the file for your architecture and operating system:

    - [zmod_preprocess-windows-amd64.exe](https://github.com/ghzserg/zmod_preprocess/releases/latest/download/zmod_preprocess-windows-amd64.exe) - Windows
    - [zmod_preprocess-linux-amd64](https://github.com/ghzserg/zmod_preprocess/releases/latest/download/zmod_preprocess-linux-amd64) - Linux. Don't forget to run ```chmod +x zmod_preprocess-linux-amd64```
    - [zmod_preprocess-darwin-arm64](https://github.com/ghzserg/zmod_preprocess/releases/latest/download/zmod_preprocess-darwin-arm64) - macOS Apple Silicon. Don't forget to run ```chmod +x zmod_preprocess-darwin-arm64```
    - [zmod_preprocess-darwin-amd64](https://github.com/ghzserg/zmod_preprocess/releases/latest/download/zmod_preprocess-darwin-amd64) - macOS Intel. Don't forget to run ```chmod +x zmod_preprocess-darwin-amd64```
    - [zmod-preprocess.py](https://github.com/ghzserg/zmod_preprocess/releases/latest/download/zmod-preprocess.py) - Universal Python. Don't forget to run ```chmod +x zmod-preprocess.py```
    - [zmod-preprocess.sh](https://github.com/ghzserg/zmod_preprocess/releases/latest/download/zmod-preprocess.sh) - Linux/MacOS Bash. Don't forget to run ```chmod +x zmod-preprocess.sh```
    
    2. In Orca, you need to specify: `Process Profile` -> `Other` -> `Post Processing Scripts`.
    
    Here are the options for adding:
    
    - ```"C:\path_to_file\zmod_preprocess-windows-amd64.exe";```
    - ```"C:\python_folder\python.exe" "C:\Scripts\zmod-preprocess.py";```
    - ```"/usr/bin/python3" "/home/user/zmod-preprocess.py";```
    - ```"/home/user/zmod-preprocess.py";```
    - ```"/home/user/zmod_preprocess-darwin-amd64";```
    - ```"/home/user/zmod_preprocess-darwin-arm64";```
    - ```"/home/user/zmod_preprocess-linux-amd64";```

- `DISABLE_SKEW` — disable skew correction: `1` = disable, `0` = load `skew_profile` (calls `SKEW_PROFILE LOAD=skew_profile`) (default: `1`).
- `AUTO_REBOOT` — auto-reboot after print: `0` = disable, `1` = enable, `2` = `FIRMWARE_RESTART` (screenless mode only; with the native screen — `REBOOT`) (default: `0`).
- `CLOSE_DIALOGS` — auto-close dialogs: `0` = disable, `1` = slow, `2` = fast (requires enabling "Local Network Only" on the printer screen: Settings → WiFi icon → Network Mode) (default: `0`).
- `STOP_MOTOR` — disable motors 25 seconds after print end/cancel: `0` = disable, `1` = enable (default: `1`).
- `MIDI_START` — MIDI file to play on print start (e.g., `"start.mid"`).
- `MIDI_END` — MIDI file to play on print end.

---

#### Bed leveling logic:

When `PRINT_LEVELING=0`:

1. Load mesh from `MESH` if specified.
2. Build KAMP mesh if `FORCE_KAMP = True`.
3. Otherwise, build a full mesh if no mesh is loaded (the native screen always loads `MESH_DATA`) or `FORCE_LEVELING = True`. The mesh itself is not saved.

---
### END_PRINT

Replaces the default end G-code.

#### Global flags (set via [`SAVE_ZMOD_DATA`](/Global/#print-endcancel-parameters-end_print)):

- `AUTO_REBOOT` — auto-reboot after print (same as above).
- `CLOSE_DIALOGS` — auto-close dialogs (same as above).
- `STOP_MOTOR` — disable motors after print (same as above).
- `MIDI_END` — MIDI file to play on print end.

---
### _USER_PREPARE_PRINT

Custom macro that is called before the file is sent to print.

Lets you insert your own macros and commands before the file starts printing, i.e. even before `START_PRINT` runs.

**Example override in `mod_data/user.cfg`:**
```gcode
[gcode_macro _USER_PREPARE_PRINT]
gcode:
    # Your macros and commands
    RESPOND MSG="Preparing to print"
```

**Note:** By default, this macro is empty and can be overridden by the user according to their needs.

---

### _USER_START_PRINT

Custom macro for user-defined actions at the start of printing.

This macro is automatically called at the end of the `START_PRINT` macro. Use it to extend the standard print initialization process with custom commands.

**Common use cases:**

- Add custom heating or calibration commands
- Perform additional setup before printing starts
- Enable/disable devices (fans, sensors, etc.)
- Add custom nozzle cleaning or other preparation

**Example override in `mod_data/user.cfg`:**
```gcode
[gcode_macro _USER_START_PRINT]
gcode:
    # Enable additional fan
    SET_PIN PIN=my_fan VALUE=1
    # Some custom command
    G4 P1000  ; pause for 1 second
    # Other custom actions
```

**Note:** By default, this macro is empty and can be overridden by the user according to their needs.

---
### _USER_END_PRINT

Custom macro for user-defined actions at the end of printing.

This macro is automatically called at the end of the `END_PRINT` macro. Use it to extend the standard print completion process with custom commands.

**Common use cases:**

- Perform additional actions after printing completes
- Disable additional devices
- Save statistics or logs
- Run custom cleaning or maintenance routines

**Example override in `mod_data/user.cfg`:**
```gcode
[gcode_macro _USER_END_PRINT]
gcode:
    # Disable additional fan
    SET_PIN PIN=my_fan VALUE=0
    # Send notification
    M118 Print completed!
    # Or other custom commands
```

**Note:** By default, this macro is empty and can be overridden by the user according to their needs.

---
### CANCEL

Cancel the current operation. Enter the command without parameters in the Fluidd or Mainsail console.

- Immediately turns off all heaters without waiting for the current command to finish.
- Interrupts temperature waits, print preparation and printing (including paused prints).
- Interrupts bed mesh calibration after the nozzle is safely lifted. An incomplete mesh is not saved.

Ordinary macros, PID calibration and input shaper calibration are not forcibly interrupted. CANCEL is not an emergency stop.

Supported with and without the native screen on the new Klipper. The print cancellation button in Fluidd, Mainsail and GuppyScreen also uses CANCEL on the new Klipper.

To use the command on printers running stock Klipper, switch to the new Klipper:

- AD5M / AD5M Pro / AD5X: `UPDATE_MCU FORCE=new`.
- C5 / C5 Pro: `SAVE_ZMOD_DATA KLIPPER_C5=1` and reboot the printer.

On stock Klipper, the command displays upgrade instructions. Cancellation during an IFS filament change on AD5X with the native screen has not been verified.

---
### CLEAR_NOZZLE

Nozzle cleaning (as in stock firmware).
Parameters:

- `EXTRUDER_TEMP` — extruder temperature (default: `230`)
- `BED_TEMP` — bed temperature (default: `80`)

*`PRECLEAR` is not a `CLEAR_NOZZLE` parameter but a global flag set via `SAVE_ZMOD_DATA PRECLEAR=1`; it enables pre-cleaning. [Learn more](/Global/#preclear).*

*Overriding the `CLEAR_NOZZLE` macro in `mod_data/user.cfg` does not change the native nozzle cleaning when it is started directly from the native screen: the native screen works without Z-Mod and therefore does not use Z-Mod macros.*

---
### LED_ON

Turn on LED lighting.

---
### LED_OFF

Turn off LED lighting.

---
### LED

Set LED brightness.

- `S` — brightness percentage (default: `50`).

---
### PAUSE

Pause the print.

---
### RESUME

Resume the print after pausing.

---
### PLAY_MIDI

Play a MIDI file.

- `FILE` — filename (default: `For_Elise.mid`). Files are stored in `mod_data/midi/`.

---
### REBOOT

Reboot the printer.

---
### CLOSE_DIALOGS

Close dialogs on the native screen (slow method). Used to close the window at the end of a print or when a print is cancelled.
*May cause printer freezes.*

Implementation: @darksimpson

Controlled by the [`CLOSE_DIALOGS`](/Global/#close_dialogs) global parameter.

---
### FAST_CLOSE_DIALOGS

Close dialogs quickly (recommended). Used to close the window at the end of a print or when a print is cancelled. Works faster and does not freeze the printer.

Implementation: @darksimpson

*Enable "Local Network Only" in printer settings: **Settings → WiFi icon → Network Mode → Toggle "Local Network Only"**.*
Controlled by the [`CLOSE_DIALOGS`](/Global/#close_dialogs) global parameter.

---
### NEW_SAVE_CONFIG

Trigger `SAVE_CONFIG` without freezing the native screen. Can be used to restart Klipper without freezing the native screen.

Implementation: @darksimpson

*May take ~1 minute and occasionally cause screen glitches.*

---
### SHUTDOWN

Power off the printer.
