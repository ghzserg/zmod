<h1 align="center">Kalibrierungen</h1>

Ein Makro ist ein kleines Programm in der Klipper/Gcode-Sprache.

Es kann aufgerufen werden:

- aus der G-Code-Datei
- über die Fluidd/Mainsail-Konsole (drücken Sie in Fluidd die lateinische Taste „C“)

!!! info "Hinweis"
    *Der Wert in Klammern ist der Standardwert.*

---

!!! tip "Tipp"
    [Druckerkalibrierung für Anfänger](/de/SetupCalibrations/#drucker-kalibrierung-für-einsteiger)

---

### BED_LEVEL_SCREWS_TUNE

Ausrichtung des Bettes mit den Schrauben ([Anleitung](https://www.klipper3d.org/Manual_Level.html#adjusting-bed-leveling-screws-using-the-bed-probe))

- `EXTRUDER_TEMP` - Extrudertemperatur `(Standard: 240)`
- `BED_TEMP` - Betttemperatur `(Standard: 80)`

Der Drucker misst den Abstand zwischen Düse und Bettschrauben, gibt Einstellhinweise, speichert die Temperaturen, um ein erneutes Aufheizen zu vermeiden, und wartet auf die Bestätigung des Benutzers. Nach Abschluss des Vorgangs müssen die Temperaturen manuell zurückgesetzt werden.

---

### CALIBRATE_DOCK

Kalibrierung der Extruder-Parkpositionen für Creator 5 / Creator 5 Pro (ohne nativen Bildschirm). [CALIBRATE_DOCK](C5PRO.md#kalibrierung-der-extruder-parkpositionen).

---

### LOAD_CELL_TARE

Gewicht der Wägezellen zurücksetzen. Wird während der Bettkalibrierung aufgerufen.

---

### PID_TUNE_BED

Kalibrierung des Bett-PID

- `TEMPERATURE` — Betttemperatur (Standard: `80`)

Nach der Kalibrierung wird `SAVE_CONFIG` aufgerufen, siehe auch [NEW_SAVE_CONFIG](/de/Main/#new_save_config)

Wenn Sie das automatische Speichern nicht nutzen wollen, verwenden Sie:
```
PID_CALIBRATE HEATER=heater_bed TARGET={Temperatur}
```

---

### PID_TUNE_EXTRUDER

Kalibrierung des Extruder-PID

- `TEMPERATURE` – Extrudertemperatur (Standard: `245`)
- `COOLER` – Lüfterdrehzahl (0–100, Standard: `100`)

Kalibrieren Sie den PID auf die Temperatur, bei der Sie drucken, und mit der Lüfterdrehzahl, die Sie verwenden.

Nach der Kalibrierung `SAVE_CONFIG` aufrufen, siehe auch [NEW_SAVE_CONFIG](/de/Main/#new_save_config)

Wenn Sie das automatische Speichern nicht nutzen wollen, verwenden Sie:
```
PID_CALIBRATE HEATER=extruder TARGET={Temperatur}
```

---

### ZSHAPER

Kalibrierung des Input Shapers (Resonanzmessung).

Die Ergebnisse werden auf der Registerkarte `Konfiguration` -> `mod_data` gespeichert:

- `calibration_data_x.png`
- `calibration_data_y.png`
- CSV-Dateien

Lesen Sie mehr über [FIX_SCV](/de/Global/#fix_scv)

[Programm zur Auswertung der Grafiken](https://github.com/theycallmek/Klipper-Input-Shaping-Assistant/releases)

---

### BELT_WARMUP

Bewegt den Schlitten nach dem Spannen der Riemen, damit sich diese vor der erneuten Messung setzen. Der Schlitten fährt entlang X, Y und der Diagonalen und hält anschließend am linken Rand auf halber Y-Höhe.

- `LOOPS` — Anzahl der Zyklen (1–10, Standard: 3).

Unterstützt AD5M, AD5M Pro, AD5X, C5 und C5 Pro mit originalem oder Z-Mod Klipper. Bei C5/C5 Pro wird das Werkzeug zuerst geparkt. Vor dem Start das Druckbett freiräumen. Während des Drucks oder einer Pause ist der Start gesperrt.

Beispiel: `BELT_WARMUP LOOPS=3`.

Ursprüngliche Implementierung von [@DimaM32 (Telegram)](https://t.me/DimaM32).

---

### BELTS_SHAPER_CALIBRATION

Führt einen speziellen Test entlang der Diagonalen durch, um die Frequenzprofile der einzelnen Riemen bei CoreXY-Druckern zu analysieren und zu vergleichen.

- `SPECTROGRAM` — `0` = Spektrogramm deaktivieren, `1` = aktivieren (Standard: `1`)

**Anforderungen:**

- 256 MB RAM
- Swap aktiviert

---

### KAMP

!!! note "Schnelles KAMP"
    KAMP wird automatisch aktiviert und funktioniert ohne den langsamen Objektausschluss. Bei 3MF stehen die KAMP-Daten sofort zur Verfügung, bei G-Code nach dem Scannen der Datei.

Adaptive Bettnetzkalibrierung mit Düsenreinigung.
Parameter:

- `EXTRUDER_TEMP` – Extrudertemperatur (Standard: `240`)
- `BED_TEMP` – Betttemperatur (Standard: `80`)

Fügen Sie in Orca als erste Zeile hinzu:
```
KAMP EXTRUDER_TEMP=[nozzle_temperature_initial_layer] BED_TEMP=[bed_temperature_initial_layer_single]
```

**Empfohlen:** Verwenden Sie [START_PRINT](/de/Main/#start_print) mit `SAVE_ZMOD_DATA PRINT_LEVELING=1 USE_KAMP=1` und `SAVE_ZMOD_DATA CLEAR=LINE_PURGE`, damit die Reinigung im gemessenen Bereich erfolgt.

[Optionen zur Bettnivellierung](/de/FAQ/#welche-optionen-stehen-für-die-bettnivellierung-zur-verfügung)

---

### AUTO_FULL_BED_LEVEL

Vollständige Bettnivellierung mit Düsenreinigung.
Parameter:

- `EXTRUDER_TEMP` – Extrudertemperatur (Standard: `230`)
- `BED_TEMP` – Betttemperatur (Standard: `80`)
- `PROFILE` – Name des Netzprofils (Standard: `auto`)
- `SAVE` – Bettnetz automatisch speichern (Standard: `1`)

Fügen Sie in Orca als erste Zeile ein:
```
AUTO_FULL_BED_LEVEL EXTRUDER_TEMP=[nozzle_temperature_initial_layer] BED_TEMP=[bed_temperature_initial_layer_single]
M190 S[bed_temperature_initial_layer_single]
M104 S[nozzle_temperature_initial_layer] T{single_extruder_multi_material ? 0 : initial_extruder}
```

**Empfohlen:** Verwenden Sie [START_PRINT](/de/Main/#start_print) mit `SAVE_ZMOD_DATA PRINT_LEVELING=1`.

Bei der Bettnetzkalibrierung wird auch der Nullpunkt kalibriert.

[Optionen zur Bettnivellierung](/de/FAQ/#welche-optionen-stehen-für-die-bettnivellierung-zur-verfügung)

---

### LOAD_ZOFFSET_NATIVE

Übertragen der Z-Offset-Einstellungen vom nativen Bildschirm in den Modus ohne nativen Bildschirm. _Für Creator 5 / Creator 5 Pro nicht erforderlich._

[Wie funktioniert Z-Offset auf Ihrem Drucker](/de/SetupCalibrations/#wie-funktioniert-z-offset-auf-ihrem-drucker)
