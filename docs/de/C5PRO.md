# Creator 5 / Creator 5 Pro { #creator5 }

<a id="creator5-pro"></a>

!!! note
    Dieses Dokument ist für Creator 5 und Creator 5 Pro relevant

## Wichtige Besonderheiten

- Der Drucker arbeitet immer mit **4 Farben** (T0, T1, T2, T3). Alle vier Slots sind im Auswahlmenü verfügbar.
- Um die Kamera einzuschalten, muss `CAMERA_ON VIDEO=video67` verwendet werden.
- Klipper kann abstürzen. Lösung: `Prozessprofil` -> `Sonstiges` -> `G-Code-Ausgabe` -> Häkchen bei `Objekte ausschließen` entfernen.
- Statt des Makros `CLOSE_DIALOGS` (langsames Schließen) immer `FAST_CLOSE_DIALOGS` (schnelles Schließen) verwenden.
- Das Makro `NEW_SAVE_CONFIG` funktioniert nicht.
- Keine Unterstützung für Klipper 14; Mitarbeit ist willkommen.
- Beim Creator 5 / Creator 5 Pro ist der Z-Offset mit nativem Bildschirm und im Modus ohne nativen Bildschirm identisch – beide sind vollständig synchronisiert. Ist der native Bildschirm deaktiviert, können Sie den Z-Offset während des Drucks über GuppyScreen, HelixScreen, Fluidd oder Mainsail ändern – er wird gespeichert.
- Bei einer eMMC-Kapazität von mindestens 10 GB lässt sich die [Partition userdata erweitern](System.md#expand_emmc) (`EXPAND_EMMC`).

---

## Wie man eine Datei in Orca vorbereitet

- [Dateien über Octo/Klipper zum Drucken senden.](/de/Recommendations/#senden-sie-dateien-zum-drucken-über-octoklipper)
- [Profile für Orca Slicer](https://github.com/ghzserg/zmod_preprocess/tree/main/profiles/)
- [Z-Mod Printer Agent — automatische G-Code-Konfiguration](OrcaSlicer.md#automatische-g-code-konfiguration)
- [Es wird dringend empfohlen, den Präprozessor zu aktivieren](/de/Global/#force_md5)

### Bauraum vorheizen (M191) { #chamber_preheat }

Bei deaktiviertem nativem Bildschirm heizt `M191 S60 R40` den Bauraum auf 60 °C, setzt die G-Code-Ausführung aber bereits bei 40 °C fort.

`S` ist die Zieltemperatur, `R` die Mindesttemperatur für das Warten (0 bis S). Ohne `R` wird bis S−3 °C (mindestens 0) gewartet. `R0` deaktiviert das Warten.

In OrcaSlicer vor `START_PRINT` einfügen:

```gcode
M191 S{chamber_temperature[initial_extruder]} R{chamber_minimal_temperature[initial_extruder]}
```

---
## COLOR
## Wie man das Menü zur Auswahl von Farbe und Filamenttyp verwendet

<img width="794" height="900" alt="image" src="../../images/e5a72e1c-5274-449d-8a47-1d3f5b649550.png" />

<img width="554" height="502" alt="{7A4A77A2-1F88-4110-9502-24FA941B9A67}" src="../../images/fd77a89c-08d6-4da5-8eac-3017ca563657.png" />

Wählen Sie die Spule aus, mit der Sie arbeiten möchten (zum Beispiel Spule 2):

<img width="559" height="466" alt="{355F6AEF-00B2-4EFE-841E-23516CAC64FA}" src="../../images/81084141-88b8-4d65-b583-495796f0d4fa.png" />

Sie können fünf Aktionen ausführen:

- Farbe der Spule ändern.
- Kunststofftyp ändern (PLA, PETG, ABS, ...).
- Diesen Extruder auf den Schlitten aufnehmen.
- Neues Filament in den Extruder laden.
- Diesen Extruder vom Schlitten abnehmen.

**Wie man die Farbe ändert:**

Klicken Sie auf „Farbe ändern“. Wählen Sie eine Farbe aus der Liste. So erkennen der Drucker und der native Bildschirm die Farbe am besten.

<img width="844" height="431" alt="{A27DB9D5-1C03-43D0-AF0D-5D2E16E6FFE4}" src="../../images/d9a0ab97-3f78-4b51-b1a4-c4c2c4dc2b68.png" />

Nach der Auswahl kehren Sie zurück, und die Farbe der Spule in der Liste ändert sich.

Wenn sich die Farbe nicht geändert hat: Schließen Sie das Fenster mit dem X und starten Sie das Makro `COLOR` erneut. Manchmal schafft es der Bildschirm nicht, sich zu aktualisieren.

**Wie man den Typ ändert:**
Klicken Sie auf „Typ ändern“. Wählen Sie einen Typ aus der Liste. Die Typen können für den Modus ohne nativen Bildschirm angepasst werden.

<img width="848" height="511" alt="{95B6566B-4FC0-4811-BC6A-E65B79E3DED7}" src="../../images/f4359f48-c998-4e52-a119-e088b38f0a26.png" />

Wenn sich der Typ nicht geändert hat: Schließen Sie das Fenster mit dem X und starten Sie das Makro `COLOR` erneut. Manchmal schafft es der Bildschirm nicht, sich zu aktualisieren.

**Tipp:** Wenn für mehrere Spulen dieselbe Farbe und derselbe Typ angegeben sind, wechselt der Drucker automatisch zur nächsten Spule, wenn die erste leer ist. Das nennt man „Endlosspulenmodus“.

---

## PRINT
## Druckmenü

Dieses Fenster öffnet sich automatisch, wenn Sie mit dem Drucken beginnen, sofern der Parameter `SAVE_ZMOD_DATA SILENT=0` (Standard) gesetzt ist.

Alternative: Mit dem Parameter [ORCA_FF](/de/Global/#orca_ff) werden die Spulen für die Farben direkt in OrcaSlicer oder Flash Studio beim Senden zum Druck gewählt.

Für die Spulenauswahl im originalen OrcaSlicer können Sie auch den [Z-Mod Printer Agent](OrcaSlicer.md) verwenden.

<img width="851" height="582" alt="{8C3C174F-A553-405C-8228-7BC8EB293094}" src="../../images/d8089f7d-fcf5-4a47-b664-a27db8b7e9d8.png" />

**Was hier angezeigt wird:**

- In der linken Spalte stehen Werkzeugnummern und Farben aus der Datei, die vom Slicer übergeben wurden.
- In der rechten Spalte stehen Spulennummern und Farben, die am Drucker geladen/verwendet werden.
- `Cube.gcode` – das ist der Name der Datei, die gedruckt wird.
- `1: PETG ->` – das ist die erste Farbe aus der Datei (oranges PETG). Sie wird mit Filament von Spule 3 gedruckt (oranges PETG).
- `2: PLA ->` – das ist die zweite Farbe (graues PLA). Sie wird mit Filament von Spule 4 gedruckt (blaues PLA), da sich keine anderen PLA-Kunststoffe im Drucker befinden.
- `3: PETG ->` – die dritte Farbe (schwarzes PETG), gedruckt von Spule 3 (oranges PETG), da sich keine anderen PETG-Kunststoffe im Drucker befinden.
- `4: PETG-CF ->` – die vierte Farbe (blaues PETG-CF), gedruckt von Spule 1 (schwarzes PETG-CF), da sich keine anderen PETG-CF-Kunststoffe im Drucker befinden.

Wenn das Bild so aussieht:

<img width="837" height="571" alt="{013853B5-7E63-4AA0-9C1E-2243920F9FAD}" src="../../images/a1bdc9e5-314d-4e69-9a73-5010faf4b233.png" />

bedeutet das, dass Sie die Option zur automatischen Farbzuordnung und/oder das Scannen von Dateien deaktiviert haben. Sie können auf die Schaltfläche `AUTO_SELECT_COLORS` klicken oder sie in den globalen Parametern aktivieren:
```
SAVE_ZMOD_DATA SCAN_FILE_COLORS=1 AUTO_ASSIGN_COLORS=1
```

[Es wird dringend empfohlen, den Präprozessor zu aktivieren](/de/Global/#force_md5)

---

### Erstellung des Bettnetzes und AUTO PA

Im Druckmenü gibt es zwei wichtige Schaltflächen:

**Leveling (Bettnetz):**

- `Bettnetz messen` — vor dem Drucken wird automatisch ein Bettnetz erstellt.
- `Bettnetz nicht messen` — das zuvor gespeicherte Netz wird verwendet.

**Auto PA (automatische Ermittlung von Pressure Advance):**

- Wenn die Schaltfläche `Auto PA` aktiv (grün) ist, ermittelt der Drucker **vor Druckbeginn** automatisch den optimalen Pressure-Advance-Wert für jeden verwendeten Extruder.
- Der Prozess dauert einige Minuten, verbessert aber die Qualität von Ecken und dünnen Elementen deutlich.
- **Standardmäßig ist der ermittelte PA-Wert auf 0.04 begrenzt. Daher empfiehlt sich Auto PA nur für PLA. Für andere Materialien sollte Auto PA deaktiviert werden, damit die PA-Werte aus dem Slicer verwendet werden.**
- Wenn `Auto PA` ausgeschaltet ist, werden die PA-Werte aus dem Slicer verwendet.

Die Optionen für Auto PA stehen in den [`zmod_color`-Einstellungen](#zmod_color).

**Alle Extruder ohne Auto PA spülen.** Standardmäßig wird beim Druckstart nur der erste Extruder gespült. Damit alle verwendeten Extruder gespült werden, aktivieren Sie den globalen Parameter [PURGE_ALL_EXTRUDERS](/de/Global/#purge_all_extruders): `SAVE_ZMOD_DATA PURGE_ALL_EXTRUDERS=1`

---

## Feineinstellung

Funktioniert nicht mit dem Werksbildschirm, daher müssen Sie zuerst [den nativen Druckerbildschirm ausschalten](/de/System/#display_off) – mit dem Makro `DISPLAY_OFF`.

**Wie man diese Einstellungen findet:**

1. Klicken Sie auf die Registerkarte „Konfiguration“.
2. Suchen und öffnen Sie den Ordner `mod_data`.
3. Suchen und öffnen Sie in diesem Ordner die Datei `filament.json`.

<img width="480" height="826" alt="{F5EAE8D4-1A9F-4E6C-99A1-B609A331E82D}" src="../../images/4b7b5f91-b3ff-4c75-824d-4ec06e2ac6de.png" />

In dieser Datei gibt es für jeden Kunststofftyp (PLA, ABS, PETG usw.) eine Liste von Zahlen. Hier ist, was sie bedeuten:

| Parameter | Standard | Beschreibung |
|---|---|---|
| `temp` | 220 | Temperatur, auf die die Düse zum Filamentwechsel erhitzt wird. Der Wert hängt vom Materialtyp ab. |
| `temp_manual` | 250 | Spültemperatur im manuellen Modus (beim Laden über das Menü). |
| `temp_wait` | 120 | Leerlauftemperatur — auf diese kühlt die Düse nach dem Spülen ab. |
| `filament_drop_length` | 50 | **Abfalllänge.** Wie viele Millimeter Kunststoff der Drucker vor Druckbeginn in den Abfallbehälter extrudiert; `0` deaktiviert die Fahrt zum Abfallbehälter. |
| `filament_full_length` | 600 | **Schlauchlänge.** Maximale Filamentlänge, die nach Auslösen des Filament-Endsensors verbraucht wird. |
| `filament_tube_length` | 295 | Ladelänge des Filaments beim Einsetzen einer neuen Spule. |

Im Modus ohne nativen Bildschirm versucht der Drucker beim automatischen Filamentwechsel, den Wechsel innerhalb der letzten 50 mm dieser Länge bei lockerer Füllung zu beginnen. Bei 600 mm ist dies ab 550 mm möglich. Gibt es keine geeignete Füllung oder ist der Druckbereichstyp unbekannt, wird die volle eingestellte Länge verwendet. Der manuelle Modus (`Manual`) bleibt unverändert.

**Standardtemperaturen für verschiedene Materialien:**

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

### Erweiterte Parameter

| Parameter | Standard | Beschreibung |
|---|---|---|
| `trash_x` | 275.0 | X-Koordinate des Abfallbehälters. |
| `trash_y` | 254.0 | Y-Koordinate des Abfallbehälters. |
| `trash_z` | 10.0 | Z-Koordinate des Abfallbehälters. |
| `wiper_x` | 266.50 | X-Koordinate der Düsenreinigung (Gummiwischer). |
| `wiper_y` | 13.80 | Y-Koordinate der Düsenreinigung. |
| `wiper_z` | 1.0 | Z-Koordinate der Düsenreinigung. |
| `fan_speed` | 255.0 | Lüftergeschwindigkeit (von 0 bis 255) beim Abkühlen der Düse nach dem Spülen. |

> **Achtung!** Das Ändern von Parametern im erweiterten Bereich kann zu fehlerhaftem Druckerbetrieb, Filamentstaus oder Schäden führen. Ändern Sie sie nur, wenn Sie vollständig verstehen, wofür jeder Parameter verantwortlich ist und welche Folgen möglich sind.

---

## Globale Parameter

Ob das Fenster zur Farbauswahl beim Druckstart angezeigt wird, legt der globale Parameter fest:
**SILENT**:
- `0` — Fenster anzeigen (Standard)
- `1` — Fenster nicht anzeigen, zuvor festgelegte Farben verwenden
- `2` — Fenster nicht anzeigen, bei fehlgeschlagener automatischer Zuordnung das Auswahlmenü anzeigen
```
SAVE_ZMOD_DATA SILENT=1
```

---

Um das Scannen von G-Code-Dateien auf Informationen über Werkzeuge, Farben und Materialien zu aktivieren, verwenden Sie den Parameter
**SCAN_FILE_COLORS**.
```
SAVE_ZMOD_DATA SCAN_FILE_COLORS=1
```
Mögliche Werte:
- `0` — Parameter deaktivieren
- `1` — vollständiges Scannen der G-Code-Datei
- `2` — nur die vom Slicer-Skript vorbereiteten Daten prüfen, ohne die gesamte Datei zu scannen
**!Wenn das Scannen von Dateien deaktiviert ist**, weiß der Drucker nicht, wie viele Extruder verwendet werden, und deshalb wird **Auto PA für alle Spulen ausgeführt**

!!! note
    Für 3MF-Dateien werden die automatische Zuordnung und das Scannen automatisch aktiviert

---

Um die **automatische Farbzuordnung** aus der G-Code-Datei zu physischen Spulen zu aktivieren, verwenden Sie den Parameter
**AUTO_ASSIGN_COLORS**. Damit diese Funktion funktioniert, muss das Scannen von Dateien aktiviert sein.
```
SAVE_ZMOD_DATA AUTO_ASSIGN_COLORS=30
```
Sie können eigene Werte für den Druckabbruch im leisen Modus konfigurieren, indem Sie die folgenden Zahlen addieren:
- `1` — der Druck wird fortgesetzt, auch wenn die automatische Farbzuordnung fehlgeschlagen ist
- `2` — Mindestens ein Material stimmt nicht überein (zum Beispiel ist im G-Code ABS angegeben, aber Sie haben nur PLA geladen)
- `4` — Mindestens eine Farbe stimmt überhaupt nicht überein (normalerweise weil das Scannen von Dateien deaktiviert ist)
- `8` — Mindestens eine Farbe stimmt schlecht überein
- `16` — Dieselbe physische Spule wurde mehr als einem Werkzeugindex in der Datei zugewiesen
Zum Beispiel führt die Verwendung des Werts `30` zum Abbruch des Drucks im leisen Modus, wenn Probleme mit der automatischen Zuordnung auftreten, und `AUTO_ASSIGN_COLORS=6` (2+4) bricht den Druck ab, wenn mindestens ein Material nicht übereinstimmt + mindestens eine Farbe überhaupt nicht übereinstimmt.

!!! note
    Für 3MF-Dateien werden die automatische Zuordnung und das Scannen automatisch aktiviert

---

Um die Heizung ungenutzter Hotends beim Mehrfarbdruck automatisch auszuschalten, verwenden Sie den Parameter **unused_extruders_off_time**. Er legt die Wartezeit (in Minuten) fest, nach der die Heizung eines ungenutzten Hotends ausgeschaltet wird, um eine Zersetzung des Filaments und unnötigen Energieverbrauch zu vermeiden.

```
SAVE_ZMOD_DATA unused_extruders_off_time=5
```

Mehr dazu: [UNUSED_EXTRUDERS_OFF_TIME](/de/Global/#unused_extruders_off_time).

Sie können die folgenden Werte festlegen (in Minuten):
* `0` — Funktion deaktiviert (die Hotend-Heizungen werden im Leerlauf nicht ausgeschaltet)
* `5`, `10`, `20`, `40`, `60` — Zeit, nach der die Heizung des ungenutzten Hotends ausgeschaltet wird

**Wichtig:** Damit diese Option korrekt funktioniert, muss im Slicer die Funktion **Ooze prevention** (Verhinderung des Auslaufens von Kunststoff) aktiviert sein (`Druckeinstellungen` > `Multimaterial` > `Ooze prevention`). Ohne sie kann der Drucker die Temperaturen der ungenutzten Hotends während des Filamentwechsels nicht korrekt verarbeiten.

<img width="375" height="143" alt="{2CA02C09-7658-478E-A2A3-F7A9E9A077F2}" src="../../images/6340a479-62a8-4476-93f1-c4054a279618.png" />

Bei deaktiviertem Originalbildschirm legt [`RESTORE_T_ACCEL`](Global.md#restore_t_accel) fest, ob nach einem Filamentwechsel Beschleunigung und SCV wiederhergestellt werden.

---

### Z-Mod Klipper C5

Mit [KLIPPER_C5](Global.md#klipper_c5) wird die Klipper-Version auf dem Host gewechselt. `1` wählt Z-Mod Klipper C5 (Standard), `0` das originale Klipper. Die MCU-Firmware muss nicht geändert werden.

```gcode
SAVE_ZMOD_DATA KLIPPER_C5=1
```

Den Drucker neu starten.

---

## `zmod_color`-Einstellungen: Werkzeugwechsel, Auto PA und Filamenttypen { #zmod_color }

Diese Einstellungen gelten nur bei **deaktiviertem Originalbildschirm** (`DISPLAY_OFF`).

Öffnen Sie in Fluidd die Datei `mod_data/user.cfg` und tragen Sie die gewünschten Optionen in einen gemeinsamen Abschnitt `[zmod_color]` ein. Starten Sie Klipper neu. Die Datei bleibt bei Z-Mod-Updates erhalten.

| Parameter | Standard | Funktion |
| --- | --- | --- |
| `pa_min` | `0.010` | Untere Grenze für Auto PA, mindestens 0.01. |
| `pa_max` | `0.040` | Obere Grenze für Auto PA, 0.02–0.100 und mindestens `pa_min`. |
| `pa_count` | `3` | Anzahl der Auto-PA-Durchgänge, 1 bis 10. |
| `orca_lanes` | `True` | Filamentfarbe und -typ für OrcaSlicer in Moonraker veröffentlichen. Erfordert einen deaktivierten Originalbildschirm. Verwaltet HelixScreen die Farben, entfällt die Veröffentlichung. Die Synchronisierung erfordert den Printer Agent `Moonraker`. |
| `filament_TYPE` | je nach Typ | Spültemperatur für den Typ `TYPE` in °C. Beim Laden wird der Wert um 30 °C erhöht, im Standby um 100 °C gesenkt. |
| `hide_filament_types` | leer | Durch Kommas getrennte Filamenttypen, die im Auswahlmenü ausgeblendet werden. |
| `retry` | `5` | Anzahl der Versuche, einen Extruder aufzunehmen oder in seiner Parkstation (Dock) abzulegen. |
| `t_accel` | `8000` | Beschleunigung des Schlittens beim Aufnehmen und Andocken des Extruders, mm/s². |
| `t_end_accel` | `20000` | Beschleunigung des Schlittens nach dem Aufnehmen oder Andocken des Extruders, mm/s². |
| `t_travel_speed` | `500` | Geschwindigkeit des Schlittens bei schneller Anfahrt des Docks, mm/s. |
| `t_dock_speed` | `90` | Geschwindigkeit des Schlittens beim Einfahren in das Dock, mm/s. |
| `t_undock_speed` | `80` | Geschwindigkeit des Schlittens beim Ausfahren aus dem Dock, mm/s. |
| `t_grab_exit_speed` | `25` | Langsames Ausfahren nach `MOTOR_GRAB2`, mm/s. |
| `t_return_speed` | `500` | XY-Rückfahrt nach dem Werkzeugwechsel bei deaktiviertem Originalbildschirm, mm/s. |
| `plate_z` | `0.061` | Z-Korrektur für die Plattenstärke, mm. |

In OrcaSlicer ist „Filament synchronisieren“ bei einer Verbindung über [Octo/Klipper](/de/Recommendations/#senden-sie-dateien-zum-drucken-über-octoklipper) mit dem Printer Agent `Moonraker` verfügbar.

Die Schrittweite für Auto PA beträgt 0.005. Zum Hinzufügen oder Ausblenden von Filamenttypen muss der Originalbildschirm deaktiviert sein. Das Beispiel fügt den Typ `NEWTYPE` hinzu.

```ini
[zmod_color]
filament_NEWTYPE: 300
hide_filament_types: PLA-CF,PETG-CF,SILK
```

---

## AFC-Panel

Die IFS-Slots (AD5X) und die Werkzeugköpfe (Creator 5 Pro) werden in Fluidd und Mainsail als Standard-AFC-Panel angezeigt. Funktioniert mit und ohne nativen Bildschirm.

<img width="875" height="327" alt="AFC" src="../../images/fd2e6473-9a05-4f93-b47b-211243470e4a.png" />

### Aktivieren

`SAVE_ZMOD_DATA AFC=1`, danach Klipper neu starten. Deaktivieren: `SAVE_ZMOD_DATA AFC=0`.

### Funktionen

- Farbe, Typ und Vorhandensein des Filaments in jedem Slot.
- Farbe und Typ ändern, Laden und Entladen direkt aus dem Panel.
- Lane-Auswahlfenster vor dem Druck in Fluidd (1.37.3+) und Mainsail: die Zuordnung der Werkzeuge der Datei zu den Slots wird zusammen mit dem Druckbefehl übergeben, das Farbauswahlfenster erscheint danach nicht. Die Zuordnung kann auch während des Drucks geändert werden.
- Standardmäßig bleiben die Zuordnungen zwischen Drucken erhalten. Zum Zurücksetzen nach Druckende oder Abbruch `SAVE_ZMOD_DATA AFC_RESET=1` setzen. Bei Druckfehlern und einem Neustart von Klipper bleiben die Zuordnungen immer erhalten. Siehe [AFC_RESET](/de/Global/#afc_reset).
- Das AFC-Fenster hat die Schalter „Bed mesh“ und „Auto PA“ (nur Creator 5 Pro). Sie ändern die globalen Einstellungen sofort, noch vor dem Klick auf „Drucken“.
- Drucken über das FlashForge-Protokoll (OrcaSlicer, Flash Studio) verwendet die Zuordnung aus dem Slicer und startet sofort, mit der üblichen Vorbereitung (KAMP, MD5-Prüfung).
- Drucken ohne Zuordnung (OrcaSlicer über Moonraker, GuppyScreen, KlipperScreen, Makros) zeigt das Farbauswahlfenster oder führt die automatische Zuordnung aus, je nach Einstellungen, wie ohne AFC.
- Die Schaltfläche für die Endlosspule meldet, dass der Ersatz nach Filamenttyp und -farbe gewählt wird.

Rollenzuordnung und Verbrauchserfassung: [Spoolman](/de/Spoolman/#spoolman-und-afc).

### Plugin zmod_afclite

Das Plugin zmod_afclite wurde entfernt und durch die integrierte AFC-Unterstützung ersetzt. Beim Update:

- war das Plugin aktiviert, wird es deaktiviert und AFC automatisch aktiviert;
- das Plugin wird aus den Moonraker-Konfigurationen entfernt und sein Verzeichnis gelöscht.

### Danksagung

Danke an [DIEHARDave](https://github.com/DIEHARDave) für das Plugin [zmod_afclite](https://github.com/DIEHARDave/zmod_afclite), das den Weg und die Lösung gezeigt hat.

---

## VDS-Trockner (Plugin vds_sync) { #vds }

Das externe Plugin [vds_sync](https://github.com/EdenNelson/vds-sync/blob/main/Readme.md) verbindet den FlashForge-VDS-Trockner mit Klipper. Es setzt das Material jeder Trocknerkammer am Originaldisplay nach dem Filament in den Druckköpfen, die aus dieser Kammer versorgt werden, und das Display bietet die dafür empfohlene Trocknungstemperatur und -zeit an. Das Trocknen wird wie gewohnt am Display oder mit `VDS_START` gestartet; das Setzen des Materials startet es nie.

### Aktivieren

1. `PLUGINS` ausführen und `vds_sync` aktivieren.
2. `VDS_MAP` ausführen und für jeden Druckkopf die Kammer wählen, in der seine Spule steht (A, B oder keine). Höchstens 2 Spulen pro Kammer.
3. Einmal ein Material am Trocknerdisplay wählen (dabei entsteht `device_config.conf`).

### Befehle

- `VDS_SYNC` — das Material der Kammern jetzt setzen.
- `VDS_AUTO_SYNC ENABLE=1` — das Material nach dem Laden oder Entladen von Filament und nach einem Materialwechsel selbst setzen (auch eine Schaltfläche im Fenster `VDS_MAP`).
- `VDS_STATUS`, `VDS_START`, `VDS_STOP`, `VDS_DEHUMIDIFY` — Status und Steuerung des Trockners aus Fluidd und Mainsail. Status für Home Assistant: `printer.vds_sync`.

### Funktionen

- Funktioniert mit und ohne Originaldisplay. Mit Originaldisplay wird der Trocknerport geteilt: Für jeden Austausch wird das Programm des Originaldisplays angehalten, meist für unter 1 s (höchstens etwa 1,5 s). Während des Drucks und 60 s nach einer Belegung des Druckers greift das Plugin nicht auf den Port zu.
- Liegen in einer Kammer verschiedene Filamente, wird das Material mit der niedrigsten Trocknungstemperatur gewählt. Temperatur und Zeit stammen aus der Tabelle des Originaldisplays.
- Ohne Originaldisplay wird nur `device_config.conf` geschrieben; das Display liest sie beim nächsten Start.
- Getestet auf dem Creator 5 Pro mit Firmware 2.0.2. Creator 5 und die Firmware 1.9.9 und 2.0.0 sollten funktionieren, sind aber nicht getestet.

Mehr: [Plugin-Beschreibung](https://github.com/EdenNelson/vds-sync/blob/main/Readme.md).

---

## Eigene Farben hinzufügen

Damit diese Einstellungen funktionieren, müssen Sie den nativen Druckerbildschirm mit dem Makro `DISPLAY_OFF` ausschalten.

Um eine Farbe hinzuzufügen oder umzubenennen, öffnen Sie `mod_data/color/de.json` (verwenden Sie Ihre Sprache anstelle von `de`) und fügen Sie eine neue Farbe hinzu oder benennen Sie eine vorhandene um.

Damit der Farbname auf den Schaltflächen angezeigt wird, muss er mit einem Unterstrich `_` beginnen.

**Wichtig:** Die ersten 24 Farben (Indizes 0–23) müssen ihre ursprünglichen HEX-Codes und ihre Reihenfolge wie im folgenden Beispiel behalten. Die Namen dürfen geändert werden, neue Farben dürfen jedoch nur am Ende der Liste hinzugefügt werden. Beim C5/C5 Pro wird die Filamentfarbe anhand ihres Palettenindex gespeichert. Falls Sie die Farbreihenfolge bereits geändert haben, stellen Sie sie wieder her und wählen Sie die Filamentfarben aller Extruder erneut aus.

Die Original-Firmware unterstützt nur die ersten 24 Farben. Beim Start mit aktiviertem nativen Bildschirm werden zugewiesene zusätzliche Farben durch das Standardschwarz (`161616`, Index 23) ersetzt.

**Beispiel:**
```json
{
   "ffffff": "weiß",
   "fef043": "hellgelb",
   "dcf478": "hellgrün",
   "0acc38": "grün",
   "067749": "dunkelgrün",
   "0c6283": "blaugrün",
   "0de2a0": "türkis",
   "75d9f3": "hellblau",
   "45a8f9": "blau",
   "2750e0": "dunkelblau",
   "46328e": "violett",
   "a03cf7": "hellviolett",
   "f330f9": "magenta",
   "d4b0dc": "flieder",
   "f95d73": "rosa",
   "f72224": "rot",
   "7c4b00": "braun",
   "f98d33": "orange",
   "fdebd5": "beige",
   "d3c4a3": "hellbraun",
   "af7836": "terrakotta",
   "898989": "grau",
   "bcbcbc": "hellgrau",
   "161616": "schwarz",
   "fffff1": "_transparent"
}
```

Die Beschriftung `_transparent` wird auf den Schaltflächen angezeigt.

---

## Kalibrierung der Extruder-Parkpositionen

> Funktioniert nur **ohne nativen Bildschirm** (Modus `display_off`) im Leerlauf.

`CALIBRATE_DOCK` ermittelt die X- und Y-Koordinaten der Halterung des gewählten Extruders. Verwenden Sie das Makro, wenn ein Extruder nur schwer aufgenommen oder geparkt werden kann, etwa nach einer Reparatur des Werkzeugwechselmechanismus. Es handelt sich nicht um die Kalibrierung der Düsenversätze (`CALIBRATE_EXTRUDERS`).

**So starten Sie:**

1. Senken Sie das Druckbett ab, räumen Sie den Bewegungsbereich des Schlittens frei, schalten Sie alle Düsenheizungen aus und lassen Sie die Düsen auf unter 50 °C abkühlen. Der Schlitten muss leer sein, alle vier Extruder müssen geparkt sein.
2. Starten Sie `CALIBRATE_DOCK` aus dem Kalibrierungsmenü oder der Fluidd/Mainsail-Konsole. Wählen Sie T0, T1, T2 oder T3.
3. Sobald die Motoren deaktiviert sind, schieben Sie den Schlitten von Hand bis zum Anschlag auf den gewählten Extruder, ohne übermäßige Kraft anzuwenden.
4. Nehmen Sie die Hände aus dem Drucker und klicken Sie auf Start. Berühren Sie den Schlitten während der automatischen Messung nicht.
5. Der Drucker nimmt den Extruder auf, misst seine X- und Y-Position, setzt ihn wieder in seine Halterung und speichert die Koordinaten automatisch. Der Ergebnisdialog zeigt die alten und neuen Werte sowie die Differenz in Millimetern an.
6. Klicken Sie auf Close (Schließen) oder Next (Weiter), um einen weiteren Extruder auszuwählen.

Vor Beginn der automatischen Messung können Sie den Vorgang mit Cancel (Abbrechen) abbrechen. Falls der Schlitten an einer Halterung verbleibt, starten Sie keinen Druck, bevor Sie sichergestellt haben, dass alle Werkzeuge geparkt sind und der Schlitten leer ist.

Mit dem Parameter `T` (0–3) können Sie einen Extruder direkt auswählen; manuelles Positionieren und Bestätigen bleiben erforderlich:

```
CALIBRATE_DOCK T=0
```

Der automatische Teil dauert etwa 30 Sekunden pro Extruder. Es müssen nicht alle vier nacheinander kalibriert werden.

---

## Extruderkalibrierung

> Funktioniert nur **ohne nativen Bildschirm** (Modus `display_off`).

Durch die Extruderkalibrierung kennt der Drucker die genaue Position der vier Düsen zueinander. Dies ist für hochwertigen Mehrfarbdruck erforderlich.

**Wann kalibrieren:**
- Nach dem Austausch oder der Reparatur eines Extruders.
- Wenn Sie bemerken, dass die Farben am Modell nicht übereinstimmen (Versatz in X, Y oder Z).

**So starten Sie:**

1. **Nehmen Sie die Druckplatte** vom Bett!
2. Starten Sie das Makro `CALIBRATE_EXTRUDERS` aus dem Menü oder geben Sie in der Konsole ein:
   ```
   CALIBRATE_EXTRUDERS
   ```
3. Ein Bestätigungsfenster erscheint. Klicken Sie auf `OK`.

**Was passiert:**

- Der Drucker führt eine Referenzfahrt (G28) aus.
- Heizt das Bett auf 65 °C.
- Nimmt nacheinander die ausgewählten Extruder auf (standardmäßig alle vier).
- Für jeden Extruder: heizt die Düse, spült, reinigt sie am Gummiwischer und bestimmt dann mit Sensoren die genauen X-, Y- und Z-Koordinaten.
- Die Ergebnisse werden automatisch in die Datei `rw/extruder.json` geschrieben.
- Am Ende gibt der Drucker die gefundenen Offsets für jeden Extruder in der Konsole aus.

**Selektive Kalibrierung:**

Mit `T0`, `T1`, `T2`, `T3` lassen sich Extruder auswählen: `1` — kalibrieren (Standard), `0` — überspringen. Die TS-Messstation wird immer kalibriert. Wenn `extruder.json` erfolgreich gelesen wird, bleiben die bisherigen Offsets der übersprungenen Extruder erhalten.

Nur T2:

```
CALIBRATE_EXTRUDERS T0=0 T1=0 T3=0
```

Nur T0 und T3:

```
CALIBRATE_EXTRUDERS T1=0 T2=0
```

**Zusätzliche Parameter** (für Fortgeschrittene):

| Parameter | Standard | Beschreibung |
|---|---|---|
| `BED_TEMP` | 65.0 | Betttemperatur während der Kalibrierung |
| `SEARCH` | 14.0 | Suchradius des Sensors (mm) |
| `HOVER` | 0.6 | Höhe über dem Messpunkt |
| `SAFE_Z` | 10.0 | Sichere Z-Höhe |

**Beispiel mit Parametern:**

```
CALIBRATE_EXTRUDERS BED_TEMP=70 SEARCH=12
```

> **Achtung!** Unterbrechen Sie die Kalibrierung nicht. Der Prozess dauert einige Minuten.

---

## VFA-Kalibrierung

> Funktioniert nur **ohne nativen Bildschirm** (Modus `display_off`).

Die VFA-Kalibrierung (Vertical Fine Artifacts) ermöglicht es, vertikale Artefakte auf der Druckoberfläche zu reduzieren, die durch Resonanzen der Schrittmotoren verursacht werden.

**So starten Sie:**

Geben Sie in der Konsole ein:
```
CALIBRATE_VFA T=0
```

Wobei `T=0` die Extrudernummer (0–3) ist, die während der Kalibrierung verwendet wird.

Mit einer aktuellen Z-Mod-Version, die die alternative Kalibrierung unterstützt, kann der Algorithmus ausdrücklich gewählt werden:

- `CALIBRATE_VFA T=0 ALTERNATIVE=0` — Standardalgorithmus (empfohlen).
- `CALIBRATE_VFA T=0 ALTERNATIVE=1` — Algorithmus aus OpenCreator.

Beide Varianten speichern die Ergebnisse nach erfolgreicher Kalibrierung und Diagrammerstellung automatisch mit `SAVE_CONFIG`. Manuelles Speichern ist nicht erforderlich. Ohne `ALTERNATIVE` gilt die Einstellung der Konfiguration (standardmäßig der Standardalgorithmus).

**Was passiert:**

- Der Drucker nimmt den angegebenen Extruder auf.
- Setzt alle G-Code-Offsets zurück.
- Bewegt den Kopf in die Bettmitte (X130 Y130).
- Startet den ausgewählten VFA-Algorithmus (bei nativem Klipper ohne Z-Mod-Unterstützung die Werkskalibrierung).
- Legt den Extruder wieder ab.
- Erstellt bei Verwendung von Z-Mod Klipper die Diagramme, speichert die Konfiguration (`SAVE_CONFIG`) und startet Klipper neu.

> **Tipp:** Es wird empfohlen, die VFA-Kalibrierung durchzuführen, wenn sichtbare vertikale Streifen auf der Druckoberfläche auftreten.

[VFA-Untersuchung: Standardalgorithmus im Vergleich zum Algorithmus aus OpenCreator, Ergebnisse und Empfehlungen](vfa.md).

### VFA-Kompensation vorübergehend deaktivieren { #vfa_settings }

`DISABLE_VFA_SETTINGS` — VFA-Kompensation deaktivieren.

`ENABLE_VFA_SETTINGS` — vorherige Koeffizienten wiederherstellen.

Die Befehle sind in Z-Mod Klipper außerhalb eines Drucks oder einer Pause verfügbar. Konfiguration und Input Shaper bleiben unverändert. Nach einem Klipper-Neustart ist die Kompensation wieder aktiv. Vor der VFA-Kalibrierung muss sie aktiviert werden; `VFA_GRAPH` funktioniert auch bei deaktivierter Kompensation.

### VFA-Diagnose (`VFA_GRAPH`) { #vfa_graph }

Der Befehl `VFA_GRAPH` prüft die Wirksamkeit der VFA-Kalibrierung, indem er Schwingungen mit und ohne Kompensation misst. Die Kalibrierungseinstellungen bleiben unverändert.

Erfordert eine Z-Mod-Klipper-Version mit Unterstützung für `VFA_GRAPH`. Räumen Sie vor dem Start das Druckbett frei. Während des Drucks oder einer Pause ist der Test nicht verfügbar.

Klicken Sie in Fluidd im Kalibrierungsbereich auf **VFA_GRAPH** oder geben Sie in der Konsole ein:

```gcode
VFA_GRAPH
```

Standardmäßig verwendet der Test Werkzeug T0, beide Motoren X und Y, beide Richtungen sowie Geschwindigkeiten von 20 bis 320 mm/s in Schritten von 10 mm/s.

Optionale Parameter:

- `T=0` — Werkzeugnummer (0–3).
- `AXIS=XY` — beide Motoren; `X` oder `Y` — ein Motor.
- `MIN_SPEED=20`, `MAX_SPEED=320`, `STEP=10` — Geschwindigkeitsbereich und Schrittweite. Maximal sind 400 mm/s zulässig, jedoch nicht mehr als das aktuelle Druckerlimit.
- `REPEAT=1` — Anzahl der Wiederholungen (1–10). Für einen zuverlässigeren Vergleich verwenden Sie `REPEAT=3`.
- `ADAPTIVE=1` — adaptive Weglänge; `ADAPTIVE=0` — vollständige Diagonale.

Beispiel für einen erweiterten Test:

```gcode
VFA_GRAPH MAX_SPEED=400
```

Die Ergebnisse finden Sie unter **Konfiguration → mod_data/vfa/JJJJMMTT_HHMM**. Für jeden Motor werden Beschleunigungsdiagramme, Diagramme der geschätzten Sensorauslenkung und CSV-Messdateien gespeichert, zusammen mit der Übersicht `summary.json`.

Rote Kurven zeigen Schwingungen ohne Kompensation, grüne mit Kompensation. Kleinere Amplituden sind besser. Längsschwingungen verlaufen entlang der Werkzeugkopfbewegung, Querschwingungen senkrecht dazu. Die Gesamtbewertung basiert auf dem Median der Querauslenkungsamplituden bis 400 Hz.

Orange markiert Frequenzen über 400 Hz, bei denen der Sensor Amplituden unterschätzen kann. Die Messgrenze beträgt 720 Hz, jedoch höchstens 45 % der tatsächlichen Abtastrate. Konsole und Diagramme zeigen Geschwindigkeiten mit deutlicher Zunahme der Querschwingungen (mindestens 20 % und 0,05 µm, bis 400 Hz). Kreuze markieren diese Punkte in den Auslenkungsdiagrammen. Diese Schwellenwerte dienen zur Auswahl auffälliger Punkte und geben nicht die Sensorgenauigkeit an.

[Ausführliche Dokumentation zur VFA-Diagnose](https://github.com/ghzserg/zmod_klipper_c5/blob/main/docs/VFA_GRAPH.md)

---

## Makro `T_INFO`

Das Makro `T_INFO` zeigt den aktuellen Zustand aller Extruder und Druckersensoren an.

**So starten Sie:**
```
T_INFO
```

**Was in der Konsole ausgegeben wird:**

```
// T0: home
// T1: HEAD
// T2: home
// T3: home
// Door: Close
// Top: Close
// Offset: X=0.000 Y=0.000 Z=0.061 (0.000)
```

**Wie man es liest:**

- `home` — der Extruder ist an seinem Platz (in der Parkstation, auch Dock genannt).
- `HEAD` — der Extruder ist am Druckkopf installiert.
- `?` — unbestimmter Zustand (Sensoren haben nicht ausgelöst).
- `ERROR (both)` — Fehler: Der Extruder wird gleichzeitig als geparkt und am Kopf erkannt (Sensoren nicht synchron).
- `Door` — Zustand der vorderen Tür (`Close` / `Open`).
- `Top` — Zustand der oberen Abdeckung (`Close` / `Open`).
- `Offset` — aktuelle G-Code-Offsets entlang der X-, Y-, Z-Achsen.

---

## Ventilationsmodi

Der Creator 5 Pro ist mit einem Kammer-Ventilationssystem mit mehreren Lüftern ausgestattet. Die richtige Steuerung der Ventilation ist entscheidend für die Druckqualität verschiedener Materialien.

**Externe Belüftung (PLA, TPU):**

Das Makro `AIR_CIRCULATION_EXTERNAL` schaltet die Kammerabsaugung und die Frischluftzufuhr ein. Es wird für PLA und TPU benötigt, damit der Kunststoff schnell abkühlt und durch die Kammerwärme nicht weich wird.
```
AIR_CIRCULATION_EXTERNAL
```
| Lüfter | Geschwindigkeit |
|---|---|
| `chamber_fan` (Absaugung) | 0.5 |
| `chamber_cool_fan` (Kühlung) | 0.7 |
| `chamber_heat_fan` (Heizung) | 0.0 |
| `chamber_loop_fan` (Zirkulation) | 0.0 |

**Interne Umwälzung (ABS, ASA):**

Das Makro `AIR_CIRCULATION_INTERNAL` schaltet die interne Umwälzung und die Kammerheizung ein. Es wird für ABS und ASA benötigt, um Schichtablösung und Verzug durch Temperaturschwankungen zu vermeiden.
```
AIR_CIRCULATION_INTERNAL
```
| Lüfter | Geschwindigkeit |
|---|---|
| `chamber_fan` (Absaugung) | 0.0 |
| `chamber_cool_fan` (Kühlung) | 0.0 |
| `chamber_heat_fan` (Heizung) | 0.9 |
| `chamber_loop_fan` (Zirkulation) | 0.3 |

**Ventilation stoppen:**
Das Makro `AIR_CIRCULATION_STOP` schaltet alle Kammerlüfter vollständig aus.
```
AIR_CIRCULATION_STOP
```

### Wo Ventilationsmakros hinzugefügt werden

> **Empfehlung:** Am besten fügen Sie die Aufrufe der Ventilationsmakros in den **Filamentcode** im Slicer ein. So wird der Modus beim Materialwechsel automatisch umgeschaltet.

**In OrcaSlicer:**

1. Öffnen Sie die Filament-Einstellungen.
2. Gehen Sie zur Registerkarte „Filament-Einstellungen“.
3. Fügen Sie im Feld **Start-G-Code des Filaments** das benötigte Makro hinzu:
   - Für PLA: `AIR_CIRCULATION_EXTERNAL`
   - Für ABS: `AIR_CIRCULATION_INTERNAL`
   - Für TPU: `AIR_CIRCULATION_EXTERNAL`

**Beispiel für PLA:**
```
; Filament start gcode
AIR_CIRCULATION_EXTERNAL
```

**Beispiel für ABS:**
```
; Filament start gcode
AIR_CIRCULATION_INTERNAL
```

So wird beim Mehrfarbdruck mit unterschiedlichen Materialien die Ventilation für jeden Extruder automatisch in den passenden Modus geschaltet.

---

## Druckbeschleunigung

Um die Verlangsamung der Firmware bei kurzen Perimetern zu deaktivieren, öffnen Sie die Fluidd-Weboberfläche -> linke Spalte -> Registerkarte `Konfiguration` -> `mod_data`/`user.cfg` und fügen Sie drei Zeilen hinzu:

```
[printer]
short_move_limit: False
short_extrude_move_limit: False
```

Ab der Werksfirmware 1.9.9 beschleunigt diese Einstellung den Druck erheblich, kann aber beim Drucken mit Fuzzy Skin zu Abstürzen des Druckers führen.

---

## virtual_sdcard-Einstellungen

Optionen für C5/C5 Pro mit und ohne nativen Bildschirm.

| Parameter | Z-Mod-Standard | `False` | `True` |
| --- | --- | --- | --- |
| `enable_speed_return` | `False` | Der Kopf kehrt nach der Hotend-Aufnahme mit der im Slicer festgelegten Geschwindigkeit und Bahn zum Modell zurück. | Rückkehr mit 600 mm/s auf einer von der Firmware gewählten Bahn. Kollisionen mit den Kanten des Prime Towers sind möglich. |
| `enable_preheat` | `False` | Deaktiviert das vorausschauende Scannen des G-Codes und entlastet CPU und Datenträger. OrcaSlicer berechnet das Vorheizen genauer. | Aktiviert das integrierte vorausschauende Vorheizen, wenn mehr als zwei Düsen in kurzer Zeit verwendet werden. Der Drucker kann nicht mehr als zwei Düsen gleichzeitig heizen. |
| `ignore_fan_when_chamberHeat` | `True` | Befehle zur Steuerung des Abluftlüfters aus der Druckdatei werden wie gewohnt ausgeführt. | Bei `M141` oder `M191` mit einer Temperatur über null aus der Druckdatei wird der Abluftlüfter ausgeschaltet. Nachfolgende `M106 P3`-Befehle aus der Datei werden bis zu `M141 S0` oder `M191 S0` ignoriert. |

Die Sperre des Abluftlüfters bleibt während einer Pause erhalten und wird beim Laden einer neuen Datei zurückgesetzt. Die manuelle Steuerung des Abluftlüfters und die Steuerung anderer Lüfter werden nicht gesperrt.

Um die Einstellungen zu ändern, fügen Sie die benötigten Zeilen in `mod_data/user.cfg` hinzu. Beispiel zum Deaktivieren aller drei Funktionen:

```
[virtual_sdcard]
enable_speed_return: False
enable_preheat: False
ignore_fan_when_chamberHeat: False
```

Falls der Abschnitt `[virtual_sdcard]` in dieser Datei bereits vorhanden ist, fügen Sie die Parameter im vorhandenen Abschnitt hinzu. Speichern Sie die Datei und starten Sie Klipper nach Abschluss des Drucks neu.

---

## Benachrichtigung über eine geöffnete Tür deaktivieren

Um Benachrichtigungen über eine geöffnete Abdeckung oder Tür im Modus ohne nativen Bildschirm zu entfernen:

Fügen Sie in `mod_data/user.cfg` hinzu:

```
[gcode_button topDoor]
press_gcode:
release_gcode:

[gcode_button frontDoor]
press_gcode:
release_gcode:
```

---

## Farbauswahlfenster beim Einlegen von Filament deaktivieren

Damit das Fenster zur Auswahl von Farbe und Typ beim Einlegen von Filament im Modus ohne nativen Bildschirm nicht erscheint:

Fügen Sie in `mod_data/user.cfg` hinzu:

```
[gcode_macro _SENSOR_INSERT_HANDLER]
gcode:
```
