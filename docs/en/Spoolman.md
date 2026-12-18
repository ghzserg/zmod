# Spoolman

[Spoolman](https://github.com/Donkie/Spoolman) tracks filament spools and remaining filament.

On AD5M / AD5M Pro and Creator 5, you can select the active spool. On AD5X and Creator 5 Pro, with the AFC panel enabled, you can assign a separate spool to each IFS slot or extruder.

## Installation

Install Spoolman on a PC, NAS or Raspberry Pi reachable from the printer. Multiple printers can use one server.

Example Docker `compose.yml`:

```yaml
services:
  spoolman:
    image: ghcr.io/donkie/spoolman:latest
    restart: unless-stopped
    ports:
      - "7912:8000"
    volumes:
      - ./data:/home/app/.local/share/spoolman
```

Run `docker compose up -d`. Open `http://SERVER_IP:7912` and add vendors, filaments and spools. See [Spoolman installation](https://github.com/Donkie/Spoolman/wiki/Installation).

## Connecting to Z-Mod

In Fluidd/Mainsail, open `mod_data/user.moonraker.conf` and add:

```ini
[spoolman]
server: http://192.168.1.100:7912
sync_rate: 5
```

Replace the IP address and port with those of your Spoolman server. `sync_rate` is the usage reporting interval in seconds (default: 5). Save the file and restart Moonraker.

!!! warning
    Do not edit the main `moonraker.conf`: use only `mod_data/user.moonraker.conf`.

## Selecting a spool

Enable the Spoolman card in Fluidd's dashboard settings (Adjust dashboard layout).

On AD5M / AD5M Pro and Creator 5, select a spool in the Spoolman card before printing. Select the new spool when changing filament.

## Spoolman and AFC

AD5X and Creator 5 Pro only. Requires Z-Mod 1.7.6 or later. AFC works with and without the stock screen.

1. Run `SAVE_ZMOD_DATA AFC=1` in the console and restart Klipper.
2. Enable Spoolman and AFC in Fluidd's dashboard settings. The Mmu card is not required for IFS.
3. If the cards do not appear, refresh the page with Ctrl+F5.

![Fluidd dashboard settings](../images/spoolman-dashboard-en.svg)


1. Click the spool image for the desired slot in the AFC card. Starting with Fluidd 1.38.1, a spool can also be assigned to an empty slot before inserting filament.
2. Select the corresponding spool from Spoolman and click **Select**. The **Lane Loaded** column shows the slot to which a spool is already assigned.
3. If necessary, load filament after selecting the spool.

![Selecting a Spoolman spool](../images/spoolman-selection-en.svg)


Filament color and material are taken automatically from Spoolman. Repeat for the other slots. Check that the assignment is retained after loading filament.

![Spools in the AFC card](../images/spoolman-afc-en.svg)


On a tool change, Z-Mod automatically switches the active spool in Moonraker. Usage is tracked for the active spool. Removing filament or manually changing its color/material can clear the assignment; check it after replacing a spool.

See also: [AD5X](/AD5X/#afc-panel), [Creator 5 Pro](/C5PRO/#afc-panel).

## Spoolman in GuppyScreen

Open **Extrude → Spoolman** on the printer screen. The table shows the ID, name, material, color and remaining filament in grams and meters.

On AD5M / AD5M Pro and Creator 5, tap ▶ next to the desired spool to select it as the active spool.

![Selecting the active spool in GuppyScreen](../images/spoolman-ad5m-en.png)

On AD5X and Creator 5 Pro with AFC enabled:

1. Select the slot (S1, S2, etc.) in the list at the top. Filament does not need to be inserted first.
2. Tap ▶ next to the desired spool or tap **ID** and enter its spool number.
3. Confirm the assignment. A check mark identifies the spool for the selected slot; the rightmost column shows the slot to which a spool is assigned.
4. Check the assignment after inserting filament.

![Assigning a spool to an AFC slot in GuppyScreen](../images/spoolman-ad5x-en.png)

The × button clears the selected slot's assignment. **Archived** shows archived spools, and the circular arrow button refreshes the list. Archived spools and spools assigned to another slot cannot be assigned.

Assignments can be changed while idle or paused, but not during active printing.

GuppyScreen screenshots were captured on the test bench with sample spools.

## Troubleshooting

| Problem | What to check |
|---|---|
| Spoolman is not displayed | The `[spoolman]` section in the user config, server reachability from the printer, Moonraker restart and dashboard settings. |
| AFC is missing | Enable AFC, restart Klipper, check the dashboard settings and Z-Mod version. |
| Filament usage is not recorded | Check that a spool is selected and that the active spool in the Spoolman card changes when switching tools. Check the remaining amount in Spoolman itself. |
| No lane selection dialog before printing in Fluidd | Fluidd 1.37.3 or later is required. Update components individually with reboots, not during printing. |
