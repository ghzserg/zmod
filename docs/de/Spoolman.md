# Spoolman

[Spoolman](https://github.com/Donkie/Spoolman) verwaltet Filamentrollen und deren Restmengen.

Beim AD5M / AD5M Pro und Creator 5 kann die aktive Rolle ausgewählt werden. Beim AD5X und Creator 5 Pro kann bei aktivem AFC-Panel jedem IFS-Slot bzw. Extruder eine eigene Rolle zugeordnet werden.

## Installation

Installieren Sie Spoolman auf einem PC, NAS oder Raspberry Pi, der für den Drucker im Netzwerk erreichbar ist. Mehrere Drucker können denselben Server verwenden.

Beispiel für eine Docker-Datei `compose.yml`:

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

Starten Sie den Dienst mit `docker compose up -d`. Öffnen Sie `http://SERVER_IP:7912` und legen Sie Hersteller, Filamente und Rollen an. Siehe [Spoolman-Installation](https://github.com/Donkie/Spoolman/wiki/Installation).

## Verbindung mit Z-Mod

Öffnen Sie in Fluidd/Mainsail die Datei `mod_data/user.moonraker.conf` und ergänzen Sie:

```ini
[spoolman]
server: http://192.168.1.100:7912
sync_rate: 5
```

Ersetzen Sie IP-Adresse und Port durch die Adresse Ihres Spoolman-Servers. `sync_rate` ist das Intervall für Verbrauchsmeldungen in Sekunden (Standard: 5). Speichern Sie die Datei und starten Sie Moonraker neu.

!!! warning
    Bearbeiten Sie nicht die Hauptdatei `moonraker.conf`, sondern ausschließlich `mod_data/user.moonraker.conf`.

## Rolle auswählen

Aktivieren Sie das Spoolman-Panel in den Dashboard-Einstellungen von Fluidd (Adjust dashboard layout).

Wählen Sie beim AD5M / AD5M Pro und Creator 5 vor dem Druck eine Rolle im Spoolman-Panel aus. Wählen Sie nach einem Filamentwechsel die neue Rolle aus.

## Spoolman und AFC

Nur AD5X und Creator 5 Pro. Erfordert Z-Mod 1.7.6 oder neuer. AFC funktioniert mit und ohne Originaldisplay.

1. Führen Sie in der Konsole `SAVE_ZMOD_DATA AFC=1` aus und starten Sie Klipper neu.
2. Aktivieren Sie Spoolman und AFC in den Dashboard-Einstellungen von Fluidd. Das Mmu-Panel wird für IFS nicht benötigt.
3. Falls die Panels nicht erscheinen, laden Sie die Seite mit Strg+F5 neu.

![Fluidd-Dashboard-Einstellungen](../images/spoolman-dashboard-en.svg)


1. Laden Sie Filament in den gewünschten Slot bzw. Extruder.
2. Klicken Sie im AFC-Panel auf das Rollenbild des entsprechenden Slots.
3. Wählen Sie die passende Rolle aus Spoolman und klicken Sie auf **Select**. Die Spalte **Lane Loaded** zeigt den Slot, dem eine Rolle bereits zugeordnet ist.

![Auswahl einer Spoolman-Rolle](../images/spoolman-selection-en.svg)


Farbe und Material werden automatisch aus Spoolman übernommen. Wiederholen Sie dies für die übrigen belegten Slots.

![Rollen im AFC-Panel](../images/spoolman-afc-en.svg)


Beim Werkzeugwechsel wechselt Z-Mod automatisch die aktive Rolle in Moonraker. Der Verbrauch wird für die aktive Rolle erfasst. Beim Entfernen des Filaments oder manuellen Ändern der Farbe bzw. des Materials kann die Zuordnung zurückgesetzt werden. Prüfen Sie sie nach einem Rollenwechsel.

Siehe auch: [AD5X](/de/AD5X/#afc-panel), [Creator 5 Pro](/de/C5PRO/#afc-panel).

## Fehlerbehebung

| Problem | Was prüfen? |
|---|---|
| Spoolman wird nicht angezeigt | Abschnitt `[spoolman]` in der Benutzerkonfiguration, Erreichbarkeit des Servers vom Drucker, Moonraker-Neustart und Dashboard-Einstellungen. |
| AFC fehlt | AFC aktivieren, Klipper neu starten, Dashboard-Einstellungen und Z-Mod-Version prüfen. |
| Verbrauch wird nicht erfasst | Prüfen, ob eine Rolle ausgewählt ist und sich die aktive Rolle im Spoolman-Panel beim Werkzeugwechsel ändert. Restmenge in Spoolman selbst prüfen. |
| Kein Dialog zur Slot-Auswahl vor dem Druck in Fluidd | Fluidd 1.37.3 oder neuer erforderlich. Komponenten einzeln mit Neustarts aktualisieren, nicht während eines Drucks. |
