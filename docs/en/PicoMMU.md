# PicoMMU — four-colour printing on AD5M

PicoMMU is an external filament feeding system from the [LH Stinger project](https://github.com/lhndo/LH-Stinger/wiki/Pico-MMU).

**Authors of the FlashForge Adventurer 5M adaptation and original guide (April 2025): Dmitry [@demosVLZ](https://t.me/demosVLZ) and Dmitry [@Sly_Lynxx](https://t.me/Sly_Lynxx).** Thanks to [@darksimpson](https://t.me/darksimpson) and [@Voron_Kor](https://t.me/Voron_Kor) for the RAM upgrade guide and to @zedserg for Z-Mod. The original BTT EBB42 configuration was provided by Nick1 and DasSammy; LH Stinger PicoMMU macros are licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).

!!! warning "Experimental modification"
    The authors built two AD5M units running Z-Mod, Klipper 0.11 and upgraded 256 MB RAM. Stock 128 MB RAM, AD5M Pro and current Klipper 14 have not been tested. This modification requires additional power and USB connections. Never work on live electrical connections. Incorrect wiring, firmware or settings can damage the printer. Do not use the old configurations without checking compatibility.

## Build variants

- @demosVLZ: side enclosure panels, top glass removed, desktop spool holders.
- @Sly_Lynxx: original open frame, spool holders attached to existing holes without drilling.

## Parts

| Part | Quantity |
| --- | --- |
| EMAX ES3004 servo | 1 |
| BIGTREETECH EBB42 CAN (configuration for V1.2) | 1 |
| NEMA 17 17HS4401, maximum length 40 mm | 1 |
| D shaft 5 × 90 mm | 2 |
| MR115 bearing | 4 |
| MR83 bearing | 4 |
| Hardened BMG gears with set screw | 4 sets |
| PTFE tube, 4 mm OD, 3 mm ID | 4 m |
| ECAS 4 collet | 8 + 4 for holders |
| Soft GT2 belt (trim width according to the project guide) | 25 cm |
| Kailh GM 4.0 Red Dot switch | 1 |
| Steel ball, 4 mm | 1 |
| M3 × D5 × L4 heat-set inserts | 1 pack |
| Two-core 24 V supply cable | 1.2 m |
| Two-core switch cable | 70 cm |
| USB Type-C cable, printer-side connector and ferrite filters | 1 set |
| M3 screws | as required |

The authors used PETG for most parts and recommended ABS for the hub. One build used printed PETG D shafts. Historical parts cost in February–March 2025: RUB 4,811 for @Sly_Lynxx and around RUB 3,000 more for @demosVLZ; not a current estimate.

## EBB42 firmware

The original archive contained `klipper_v0.11.0-312.bin` and STM32CubeProgrammer. For current Z-Mod, verify MCU compatibility with the Klipper version first; do not automatically install the old binary. Check the board revision and wiring: [BTT EBB](https://github.com/bigtreetech/EBB), [STM32CubeProgrammer](https://www.st.com/en/development-tools/stm32cubeprog.html).

## Printing, assembly and connection

Follow the [LH Stinger guide](https://github.com/lhndo/LH-Stinger/wiki/Pico-MMU) and use the 3D model to check the assembly. Print gear and PCB covers, the frame mount, hub and optional [ECAS desktop spool holders](https://github.com/lhndo/LH-Stinger/tree/main/User_Mods/MMU/Spool%20Holder%20-%20%40LH). The authors' archive includes specific AD5M hub, mount and cover models; these files are required to reproduce their builds exactly.

PicoMMU mounts at the upper right; the hub screws onto the Pro toolhead cover. A suitable printed cover is needed for the standard toolhead. The authors used 465 mm tubes (500 mm with the enclosure); calibrate the actual distance to the parking point separately. Check clearances to lighting and panels throughout the toolhead's travel and avoid collisions.

Connection is via 24 V power and USB. The original build required installing the missing USB connector on the mainboard and making a cable. Before applying power, check pinouts for the specific boards, polarity and absence of shorts.

## Z-Mod setup

The original guide predates [Z-Mod plugins](Plugin.md). Previously, users manually copied `sp_mmu.cfg`, `sp_mmu_code.cfg` and `user.cfg` into `mod_data`. **Do not replace an existing `user.cfg` wholesale.** A modern plugin must separate printer-specific settings from updateable code.

Before use, verify MCU connection (originally `/dev/ttyACM0`), motor current, servo angles, distances and tip forming; integration with the filament sensor and Z-Mod load/unload commands; `RESUME`, `PAUSE`, cancellation, thermal protections and state recovery (the old code overrides `RESUME`); persistence in the existing `mod_data/variables.cfg` without overwriting it; and compatibility with the screen and Klipper version.

The old guide suggested changing `position_endstop` and recalibrating the bed mesh when encountering `SP: WARNING - gcode vs toolhead Z saved position greater than the warning threshold!`. For current Z-Mod, **do not do this** without diagnosing coordinates, Z-offset and the bed mesh. Do not disable the check or change the endstop automatically.

Before unplugging USB, disable the PicoMMU configuration and stop the printer: Klipper cannot start if a configured MCU is missing.

## Calibration and slicer

Follow [Klipper and Slicer Setup](https://github.com/lhndo/LH-Stinger/wiki/Pico-MMU). First test the servo, sensor and each lane; then calibrate feed distances, loading, unloading and tip forming. Only then test colour changes and error recovery in a small supervised print.

## GuppyScreen, Fluidd and Mainsail

In the original `user.cfg`, `_GUPPY_MACRO` opens the load/change menu for lanes 0–3 and `_EXIT` closes it. [Authors' video](https://t.me/FF_5M_5M_Pro/1/665044?single). Forcing or resetting the loaded lane changes only stored state, not the physical filament. Do not use it when the physical state is unknown.

## Spoolman

[Spoolman](Spoolman.md) runs separately on an external device. The original config assigns a spool ID to each lane and switches the active spool at colour changes. For current configurations, use only the necessary `[spoolman]` section with your server address; do not copy authorization settings from the old archive. Switch spools only after successful filament changes.

Until adaptation and hardware testing are complete, this guide documents the original project; a production-ready plugin for current Z-Mod has not yet been published.
