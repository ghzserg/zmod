# Z-Mod Printer Agent für OrcaSlicer

[Z-Mod Printer Agent](https://github.com/ghzserg/zmod_orca) ist ein Plugin für den originalen OrcaSlicer ab 2.5.3 mit Python-Agenten-Unterstützung. Die Verbindung zu Z-Mod erfolgt über Moonraker im lokalen Netzwerk.

**Empfohlen wird OrcaSlicer 2.6.0 oder neuer (nach Veröffentlichung).** Verwenden Sie bis dahin einen aktuellen [Nightly-Build](https://github.com/OrcaSlicer/OrcaSlicer/releases/tag/nightly-builds). OrcaSlicer 2.5.3 wird mit Einschränkungen unterstützt.

- AD5M / AD5M Pro: Dateiübertragung, Kamera und Druckersteuerung.
- AD5X: zusätzlich Filamentzuordnung beim Senden eines Druckauftrags (IFS, einschließlich IFS Jacker mit bis zu 16 Slots).
- Creator 5 / Creator 5 Pro: Werkzeug- und Spulenauswahl, Auto PA.

!!! warning
    Das Plugin ist experimentell. Grundfunktionen wurden auf dem C5 Pro getestet; AD5M, AD5X und neue Funktionen müssen noch getestet werden. Nur in einem vertrauenswürdigen lokalen Netzwerk verwenden; Moonraker nicht im Internet freigeben.

## Installation

- **Orca Plugin Hub:** Z-Mod Printer Agent im Katalog abonnieren, in OrcaSlicer mit demselben Orca-Cloud-Konto anmelden und **Plugins → Refresh → Activate** wählen.
- **Manuell:** `zmod_orca_any.py` aus dem [aktuellen Release](https://github.com/ghzserg/zmod_orca/releases/latest) herunterladen, **Plugins → Install plugin** öffnen, Datei auswählen und Plugin aktivieren. OrcaSlicer bei Bedarf neu starten.

![Plugins](../images/orca-03_plugins_window.jpg)

## Verbindung einrichten

Das passende Druckerprofil wählen. Vor dem Aktivieren der Druckeragenten auf das WLAN-Symbol neben dem Drucker klicken und die Verbindung einrichten:

| Einstellung | Beispiel |
|---|---|
| Host Type | `Octo/Klipper` |
| Printer Agent | `Moonraker` |
| Hostname | `192.168.1.100:7125` |
| Device UI URL | `http://192.168.1.100` |

Das Benutzerprofil speichern. Falls die WLAN-Schaltfläche nicht verfügbar ist, die Druckeragenten vorübergehend deaktivieren (siehe unten). Für jeden Drucker die richtige IP-Adresse eintragen.

## Agent aktivieren

Im Hauptmenü **Preferences** öffnen.

![Preferences](../images/orca-01_preferences_menu.jpg)

Unter **Developer → Experimental Features** die Option **Use printer agents instead of print hosts** aktivieren.

![Experimental Features](../images/orca-02_enable_printer_agents.jpg)

In den Druckerprofileinstellungen (Expert mode) **Printer Agent → Z-Mod (Moonraker)** auswählen, falls der Agent nicht automatisch zugewiesen wurde. Profil speichern und die angeforderten Datei-, Hintergrundthread- und Netzwerkberechtigungen erteilen.

## Automatische G-Code-Konfiguration

1. Ein gespeichertes Benutzerprofil mit eingetragener IP-Adresse wählen. Der Drucker mit Z-Mod muss erreichbar sein.
2. **Plugins** öffnen und **Z-Mod Printer Agent** über das Dreieck links neben dem Namen aufklappen.
3. Rechts neben **Configure Z-Mod G-code** auf die grüne Schaltfläche ▶ klicken.

![Configure Z-Mod G-code](../images/orca-06_configure_gcode.jpg)

4. Die vorgeschlagenen Änderungen prüfen und bestätigen.
5. Das Druckerprofil speichern und das Modell erneut slicen.

Das Plugin konfiguriert den Start-G-Code mit temperaturabhängiger Auswahl des Bett-Meshs, den End-G-Code, den G-Code vor dem Schichtwechsel, den Dateikopf, den Zeitraffer und den 3MF-Upload. Geänderte Felder werden nach Bestätigung ersetzt. Für jedes verwendete Druckerprofil wiederholen.

## Drucken

Modell slicen und **Print plate** oder **Send to printer** wählen. IP-Adresse, Farben und Materialien prüfen. Bei AD5X und C5 / Pro die Filamentzuordnung prüfen. Mit [Spoolman](Spoolman.md) und AFC stammen die Spulendaten aus Z-Mod. Bettnivellierung ist verfügbar, bei C5 / Pro auch Auto PA.

![Print plate](../images/orca-04_send_print_job.jpg)

## Druckersteuerung

Im Tab **Device** stehen Kamera, Temperaturen, Druckfortschritt, Bewegung, Beleuchtung und unterstützte Filamentfunktionen zur Verfügung. Die Bedienelemente hängen vom Druckermodell und der OrcaSlicer-Version ab.

![Device — C5 Pro](../images/orca-05_device_tab.jpg)

Die Bilder zeigen eine frühere Plugin-Version und den C5 Pro; die Oberfläche kann abweichen.

## Zugehörige OrcaSlicer-Änderungen

Die folgenden Verbesserungen werden in OrcaSlicer 2.6.0 erwartet und sind in der stabilen Version 2.5.3 nicht enthalten. Ein Plugin-Update allein reicht nicht aus.

| PR | Funktion |
|---|---|
| [#18224](https://github.com/OrcaSlicer/OrcaSlicer/pull/18224) | Korrektur des Dialogs zur Filamentzuordnung für Agenten mit einem logischen Extruder |
| [#18225](https://github.com/OrcaSlicer/OrcaSlicer/pull/18225) | Dateien in Verzeichnisse hochladen, z. B. `Models/PETG/Cube` |
| [#18247](https://github.com/OrcaSlicer/OrcaSlicer/pull/18247) | Druckstart über die Moonraker-API statt `SDCARD_PRINT_FILE` im integrierten Moonraker-Agenten (für Z-Mod Printer Agent nicht erforderlich) |
| [#18248](https://github.com/OrcaSlicer/OrcaSlicer/pull/18248) | Aktuelle Bauraumtemperatur beim Creator 5 / Pro; Ext beim Creator 5 / Pro und AD5X mit IFS ausblenden |
| [#18259](https://github.com/OrcaSlicer/OrcaSlicer/pull/18259) | Korrektur der Materialauswahl für Spulen, auch bei 0,25-mm-Düsen |

## Grenzen der ersten Schicht in 3MF

OrcaSlicer 2.6.0 exportiert die vollständigen Grenzen der ersten Schicht einschließlich Stützen, Skirt, Brim und Reinigungsturm in die 3MF-Metadaten ([#17719](https://github.com/OrcaSlicer/OrcaSlicer/pull/17719)). Z-Mod nutzt sie für schnelles KAMP und die Düsenreinigung. Dafür sind weder Z-Mod Printer Agent noch Änderungen am G-Code-Header nötig; das Modell erneut slicen und die 3MF-Datei senden. Für normalen G-Code bleibt die [Header-Einstellung](Setup.md#orca-file-header-gcode) bestehen.

## Fehlerbehebung

- OrcaSlicer-Version, Plugin-Aktivierung, Agenten-Einstellung und Drucker-IP prüfen.
- Wenn der Agent nicht automatisch zugewiesen wird, das Profil bei erreichbarem Drucker erneut auswählen.
- Für den normalen Moonraker Print Host die experimentellen Druckeragenten deaktivieren.
- [Fehler melden](https://github.com/ghzserg/zmod_orca/issues): Druckermodell, Versionen von OrcaSlicer, Z-Mod und Plugin sowie relevante `[zmod]`-Logzeilen ohne Passwörter und Schlüssel angeben.
