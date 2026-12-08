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


1. Load filament into the desired slot or extruder.
2. Click the spool image for that slot in the AFC card.
3. Select the corresponding spool from Spoolman and click **Select**. The **Lane Loaded** column shows the slot to which a spool is already assigned.

![Selecting a Spoolman spool](../images/spoolman-selection-en.svg)


Filament color and material are taken automatically from Spoolman. Repeat for the other loaded slots.

![Spools in the AFC card](../images/spoolman-afc-en.svg)


On a tool change, Z-Mod automatically switches the active spool in Moonraker. Usage is tracked for the active spool. Removing filament or manually changing its color/material can clear the assignment; check it after replacing a spool.

See also: [AD5X](/AD5X/#afc-panel), [Creator 5 Pro](/C5PRO/#afc-panel).

## Troubleshooting

| Problem | What to check |
|---|---|
| Spoolman is not displayed | The `[spoolman]` section in the user config, server reachability from the printer, Moonraker restart and dashboard settings. |
| AFC is missing | Enable AFC, restart Klipper, check the dashboard settings and Z-Mod version. |
| Filament usage is not recorded | Check that a spool is selected and that the active spool in the Spoolman card changes when switching tools. Check the remaining amount in Spoolman itself. |
| No lane selection dialog before printing in Fluidd | Fluidd 1.37.3 or later is required. Update components individually with reboots, not during printing. |
