# Z-Mod Printer Agent for OrcaSlicer

[Z-Mod Printer Agent](https://github.com/ghzserg/zmod_orca) is a plugin for original OrcaSlicer 2.5.3 and later with Python agent support. It connects to Z-Mod via Moonraker on the local network.

**OrcaSlicer 2.6.0 or later is recommended (once released).** Until then, use a current [nightly build](https://github.com/OrcaSlicer/OrcaSlicer/releases/tag/nightly-builds). OrcaSlicer 2.5.3 is supported with limitations.

- AD5M / AD5M Pro: file upload, camera and printer control.
- AD5X: also filament mapping when sending a print (IFS, including IFS Jacker with up to 16 slots).
- Creator 5 / Creator 5 Pro: tool and spool selection, Auto PA.

!!! warning
    The plugin is experimental. Basic features have been tested on C5 Pro; AD5M, AD5X and new features still require testing. Use only a trusted local network; do not expose Moonraker to the Internet.

## Installation

- **Orca Plugin Hub:** subscribe to Z-Mod Printer Agent in the catalog, sign in to OrcaSlicer with the same Orca Cloud account, open **Plugins → Refresh → Activate**.
- **Manual:** download `zmod_orca_any.py` from the [latest release](https://github.com/ghzserg/zmod_orca/releases/latest), open **Plugins → Install plugin**, select the file and activate it. Restart OrcaSlicer if needed.

![Plugins](../images/orca-03_plugins_window.jpg)

## Connection settings

Select your printer profile. Before enabling printer agents, click the Wi-Fi icon next to the printer and configure the connection:

| Setting | Example |
|---|---|
| Host Type | `Octo/Klipper` |
| Printer Agent | `Moonraker` |
| Hostname | `192.168.1.100:7125` |
| Device UI URL | `http://192.168.1.100` |

Save the user preset. If the Wi-Fi button is unavailable, temporarily disable printer agents (see below). Enter the correct IP for each printer.

## Enable the agent

Open **Preferences** from the main menu.

![Preferences](../images/orca-01_preferences_menu.jpg)

Under **Developer → Experimental Features**, enable **Use printer agents instead of print hosts**.

![Experimental Features](../images/orca-02_enable_printer_agents.jpg)

In the printer preset settings (Expert mode), select **Printer Agent → Z-Mod (Moonraker)** if not assigned automatically. Save the preset and allow the requested file, background thread and network permissions.

## Automatic G-code setup

1. Select a saved user printer preset with its IP configured. The printer running Z-Mod must be reachable.
2. Open **Plugins** and expand **Z-Mod Printer Agent** using the triangle to the left of its name.
3. Click the green ▶ button to the right of **Configure Z-Mod G-code**.

![Configure Z-Mod G-code](../images/orca-06_configure_gcode.jpg)

4. Review and confirm the proposed changes.
5. Save the printer preset and slice the model again.

The plugin configures start G-code with bed mesh selection by temperature, end G-code, before-layer-change G-code, the file header, timelapse and 3MF upload. Changed fields are replaced after confirmation. Repeat for each printer preset you use.

## Printing

Slice the model, click **Print plate** or **Send to printer**. Verify the selected printer IP, colors and materials. On AD5X and C5 / Pro, verify filament mapping. With [Spoolman](Spoolman.md) and AFC, spool data comes from Z-Mod. Bed leveling is available, as is Auto PA on C5 / Pro.

![Print plate](../images/orca-04_send_print_job.jpg)

## Printer control

The **Device** tab provides the camera, temperatures, print progress, movement, lighting and supported filament operations. Available controls depend on the printer model and OrcaSlicer build.

![Device — C5 Pro](../images/orca-05_device_tab.jpg)

Screenshots show an earlier plugin version and C5 Pro; the interface may differ.

## Related OrcaSlicer changes

The following improvements are expected in OrcaSlicer 2.6.0 and are not included in the stable 2.5.3 release. Updating the plugin alone is not sufficient.

| PR | Feature |
|---|---|
| [#18224](https://github.com/OrcaSlicer/OrcaSlicer/pull/18224) | Filament mapping popup fix for single-extruder agents |
| [#18225](https://github.com/OrcaSlicer/OrcaSlicer/pull/18225) | Upload files to directories, e.g. `Models/PETG/Cube` |
| [#18247](https://github.com/OrcaSlicer/OrcaSlicer/pull/18247) | Start prints via the Moonraker API instead of `SDCARD_PRINT_FILE` in the built-in Moonraker agent (not required by Z-Mod Printer Agent) |
| [#18248](https://github.com/OrcaSlicer/OrcaSlicer/pull/18248) | Current chamber temperature on Creator 5 / Pro; hide Ext on Creator 5 / Pro and AD5X with IFS |
| [#18259](https://github.com/OrcaSlicer/OrcaSlicer/pull/18259) | Fix spool material selection, including 0.25 mm nozzles |

## First-layer bounds in 3MF

OrcaSlicer 2.6.0 exports full first-layer bounds in 3MF metadata, including supports, skirt, brim and wipe tower ([#17719](https://github.com/OrcaSlicer/OrcaSlicer/pull/17719)). Z-Mod uses them for fast KAMP and nozzle cleaning. No Z-Mod Printer Agent or G-code header changes are required for this feature; reslice the model and send the 3MF. For plain G-code, keep the [file header setup](Setup.md#orca-file-header-gcode).

## Troubleshooting

- Check the OrcaSlicer version, plugin activation, printer agent setting and printer IP.
- If the agent is not assigned automatically, reselect the preset while the printer is reachable.
- To return to regular Moonraker Print Host, disable experimental printer agents.
- [Report an issue](https://github.com/ghzserg/zmod_orca/issues): include the printer model, OrcaSlicer, Z-Mod and plugin versions, and relevant `[zmod]` log lines without passwords or keys.
