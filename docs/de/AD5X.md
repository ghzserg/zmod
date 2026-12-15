### AD5X

1. [Wichtige Merkmale](#1-wichtige-merkmale-von-ad5x)
2. [Wie man eine Datei in Orca vorbereitet](#2-wie-wird-eine-datei-in-orca-ad5x-vorbereitet)
3. [Farbauswahlmenü (`COLOR`)](#3-verwendung-des-farbauswahlmenüs-makro-color-ad5x)
4. [Menü Drucken (`PRINT`)](#4-menü-drucken-makro-print-ad5x)
    - [Globale AD5X-Parameter](#globale-ad5x-parameter)
5. [Manuelle Angabe der Spule](#5-wie-man-dem-drucker-ad5x-manuell-mitteilt-welche-spule-eingelegt-ist)
6. [Einstellen der Abfallmenge beim Filamentwechsel](#6-so-konfigurieren-sie-den-abfall-beim-filamentwechsel)

    - 🔧 [Grundeinstellungen](#grundlegende-parameter-am-häufigsten-angepasst)
       - ⚙️ [Erweiterte Einstellungen](#erweiterte-parameter-nicht-ändern-wenn-sie-sich-über-das-ergebnis-nicht-sicher-sind)

7. [Filamenttypen hinzufügen oder entfernen](#7-filamenttypen-hinzufügen-oder-entfernen)
8. [Eigene Farben hinzufügen](#8-eigene-ad5x-farben-hinzufügen)
9. [Parken am Abfallbehälter und Schneiden des Filaments](#9-korrektur-der-arbeit-mit-abfallbehälter-und-filamentschneider-ad5x)

    - [Über das Engineering-Menü der nativen Firmware](#abfallbehälter-setup-auf-nativer-ad5x-firmware)
       - [Über einen USB-Stick auf nativer Firmware](/de/Setup/#achtung-ad5x)

10. [IFS-Befehle](#10-ifs-befehle)
11. [IFS-Firmware wiederherstellen](#11-ifs-firmware-wiederherstellen)

[Plugins](/de/Plugin/):

- [**bambufy**](https://github.com/function3d/bambufy) - kompatibel mit Bambu Studio, verbessert die Kontrolle des Reinigungsturms, bietet genaue Zeit- und Materialverbrauchsschätzungen, reduziert Abfall, unterstützt schnellen Farbwechsel und erweiterte Druckfunktionen.
- [**lessWaste**](https://github.com/Hrybmo/lessWaste/) - ein Fork von bambufy
- [**nopoop**](https://github.com/ghzserg/nopoop) - maximale Abfallreduzierung von ninjamida
- [**IFS Jacker**](https://github.com/ninjamida/ifs_jacker_plugin) — Plugin zur Unterstützung des [IFS Jacker Hardware-Mods](https://github.com/ninjamida/ifs_jacker)

---

## **1. Wichtige Merkmale von AD5X**

Unterschiede zum AD5M:

- Keine `Entware`.
- Anstelle des Makros `CLOSE_DIALOGS` (langsames Schließen) **immer** `FAST_CLOSE_DIALOGS` (schnelles Schließen) verwenden.
- Das Makro `NEW_SAVE_CONFIG` funktioniert **nicht**.
- Um die Kamera einzuschalten, müssen Sie ```CAMERA_ON VIDEO=video3``` oder ```CAMERA_ON VIDEO=video0``` oder ```CAMERA_ON VIDEO=video99``` verwenden.
- Klipper kann abstürzen. Lösung: `Prozessprofil` :arrow_right: `Sonstiges` :arrow_right: `G-Code-Ausgabe` :arrow_right: Häkchen bei `Objekte ausschließen` entfernen.

---

## **2. Wie wird eine Datei in Orca AD5X vorbereitet?**

[Dateien zum Drucken über "Octo/Klipper" senden](/de/Recommendations/#senden-sie-dateien-zum-drucken-über-octoklipper).

**Entfernen Sie die nicht benutzten Spulen aus der Liste in Orca.**

**Beispiel:**
Im Drucker befinden sich 4 Spulen (#1, #2, #3, #4). Zum Drucken werden nur die Farben der Spulen Nr. 1 und Nr. 3 benötigt.

* In der Datei werden sie als **T0** (erste Farbe) und **T1** (zweite Farbe) bezeichnet.
* Im Menü wählen Sie für **T0** -> Spule #1 und für **T1** -> Spule #3.

---

## **3. Verwendung des Farbauswahlmenüs (Makro "COLOR") AD5X**

<img width="874" height="286" alt="image" src="../../images/c0538a17-88a9-4aee-a65c-cff4cc1773d0.png" />

<img width="800" height="480" alt="image" src="../../images/b6eb3ddd-ad7d-4cc2-b1b5-9f1aef918b29.png" />

<img width="563" height="550" alt="image" src="../../images/cc0c951f-48c1-469d-8940-90832ad1d3f5.png" />

<img width="800" height="480" alt="Farbe" src="../../images/4145baef-a695-49e6-a914-c12dd3f6b8a4.png" />

* `Extruder: 1 (PETG/Orange)` - Der Drucker ist jetzt mit orangefarbenem PETG von Spule Nummer 1 geladen.
* `IFS: True` - Das automatische Filamentzufuhrsystem ist aktiv.

**Wählen Sie nun die Spule aus, mit der Sie arbeiten möchten (z. B. Spule 2).**

<img width="568" height="455" alt="image" src="../../images/f7ea3ed0-28a5-48d5-99db-eade0a199e99.png" />

<img width="800" height="480" alt="Bildschirmfoto" src="../../images/c42cbefa-a29c-4df0-a62a-d99842c13961.png" />

Sie können vier Aktionen ausführen:

1.  **Die Farbe** der Spule ändern.
2.  **Den Typ** des Kunststoffs ändern (z. B. von PLA zu PETG).
3.  Filament in den Drucker **laden**.
4.  Filament aus dem Drucker **entladen**.

**Wie man die Farbe ändert:**

1.  Drücken Sie **"Farbe ändern"**.
2.  **Wählen Sie eine Farbe aus der Liste aus.** So erkennen Drucker und Bildschirm Ihre Farbwahl am besten.

<img width="844" height="431" alt="{A27DB9D5-1C03-43D0-AF0D-5D2E16E6FFE4}" src="../../images/d9a0ab97-3f78-4b51-b1a4-c4c2c4dc2b68.png" />

<img width="800" height="480" alt="Bildschirmfoto" src="../../images/f51f91a2-4131-4ba3-a8a0-3b9519f61f6d.png" />

3.  Nach der Auswahl kehren Sie zurück, und die Farbe der Spule in der Liste **ändert sich**.
<img width="556" height="545" alt="bild" src="../../images/f32a9239-44c6-449d-bbf7-5f453f149ef7.png" />

<img width="800" height="480" alt="Bildschirmfoto" src="../../images/4fa7bb58-ee03-4613-ba06-a5af9b2ddfa6.png" />

**Wenn sich die Farbe nicht ändert:** Schließen Sie das Fenster mit der Schaltfläche „X“ und starten Sie das Makro `COLOR` erneut. Manchmal wird der Bildschirm nicht sofort aktualisiert.

**So ändern Sie den Typ:**

1.  Klicken Sie auf **"Typ ändern"**.
2.  **Wählen Sie einen Typ aus der Liste aus.**

<img width="848" height="511" alt="{95B6566B-4FC0-4811-BC6A-E65B79E3DED7}" src="../../images/f4359f48-c998-4e52-a119-e088b38f0a26.png" />

<img width="800" height="480" alt="Bildschirmfoto" src="../../images/2d7b4f12-a8f1-4c99-a555-7c422bd5ffe4.png" />

**Wenn sich der Typ nicht ändert:** Schließen Sie das Fenster mit der Schaltfläche „X“ und starten Sie das Makro `COLOR` erneut. Manchmal wird der Bildschirm nicht sofort aktualisiert.

!!! tip "**Tipp:**"
	Wenn Sie **die gleiche Farbe und den gleichen Typ** für mehrere Spulen angeben, wechselt der Drucker automatisch zur nächsten Spule, wenn die erste aufgebraucht ist. 
	Das nennt man **„Endlosspulenmodus“**.

---

## **4. Menü "Drucken" (Makro `PRINT`) AD5X**

Dieses Fenster öffnet sich **automatisch**, wenn Sie den Druck starten.

Alternative: Mit dem Parameter [ORCA_FF](/de/Global/#orca_ff) werden die Spulen für die Farben direkt in OrcaSlicer oder Flash Studio beim Senden zum Druck gewählt.

Für die Spulenauswahl im originalen OrcaSlicer können Sie auch den [Z-Mod Printer Agent](OrcaSlicer.md) verwenden.

<img width="845" height="1046" alt="image" src="../../images/541ca73c-2492-4f72-839e-30af8e2ffeb8.png" />

**Was hier angezeigt wird:**

- In der linken Spalte stehen Werkzeugnummern und Farben aus der Datei, die vom Slicer übergeben wurden.
- In der rechten Spalte stehen Spulennummern und Farben, die am Drucker geladen/verwendet werden.
- `Cube.gcode` – das ist der Name der Datei, die gedruckt wird.
- `1: PETG ->` – das ist die erste Farbe aus der Datei (oranges PETG). Sie wird mit Filament von Spule 3 gedruckt (oranges PETG).
- `2: PLA ->` – das ist die zweite Farbe (graues PLA). Sie wird mit Filament von Spule 4 gedruckt (blaues PLA), da sich keine anderen PLA-Kunststoffe im Drucker befinden.
- `3: PETG ->` – die dritte Farbe (schwarzes PETG), gedruckt von Spule 3 (oranges PETG), da sich keine anderen PETG-Kunststoffe im Drucker befinden.
- `4: PETG-CF ->` – die vierte Farbe (blaues PETG-CF), gedruckt von Spule 1 (schwarzes PETG-CF), da sich keine anderen PETG-CF-Kunststoffe im Drucker befinden.

Wenn das Bild so aussieht

<img width="846" height="564" alt="{D869D7CB-8387-48C0-A636-7FD30401E088}" src="../../images/15b072f2-a63d-4514-b2e3-fd9c426b9fdb.png" />

bedeutet das, dass Sie die Option zur automatischen Farbzuordnung und/oder das Scannen von Dateien deaktiviert haben. Sie können auf die Schaltfläche `AUTO_SELECT_COLORS` klicken oder sie in den globalen Parametern aktivieren:
```
SAVE_ZMOD_DATA SCAN_FILE_COLORS=1 AUTO_ASSIGN_COLORS=1
```

[Es wird dringend empfohlen, den Präprozessor zu aktivieren](/de/Global/#force_md5)

**So wechseln Sie die Spule für eine Farbe vor dem Druck:**

**Klicken Sie einfach auf das gewünschte T** (z. B. T1) und wählen Sie eine andere Spule aus der Liste aus.
<img width="553" height="550" alt="image" src="../../images/4d831fdb-6ff5-4a0d-ac9e-10154d1c7956.png" />

<img width="800" height="480" alt="Bildschirmfoto" src="../../images/a87d6115-87e4-4cb1-af3e-b194edefb42b.png" />

### Globale AD5X-Parameter

Verwenden Sie den globalen Parameter [SILENT](/de/Global/#silent), um zu verhindern, dass das Farbauswahlfenster beim Druckstart angezeigt wird.

- 0 - Fenster anzeigen (Standard)
- 1 - Fenster nicht anzeigen, vorher eingestellte Farben verwenden
- 2 - Fenster nicht anzeigen, keine IFS-Farben verwenden

```gcode
SAVE_ZMOD_DATA SILENT=1
```

Um die automatische Filamentzufuhr in den Extruder zu deaktivieren, verwenden Sie den globalen Parameter [AUTOINSERT](/de/Global/#autoinsert)

```gcode
SAVE_ZMOD_DATA AUTOINSERT=0
```

Um zu verhindern, dass Filament während des Druckvorgangs in den Abfall entsorgt wird, verwenden Sie den Parameter [USE_TRASH_ON_PRINT](/de/Global/#use_trash_on_print).

- 0 – Es wird nicht in den Abfallbehälter gespült. Bei Farbwechseln in der ersten Schicht fährt der Druckkopf dennoch zum Abfallbehälter, um Klumpen zu vermeiden. Passiert das bei jeder Schicht, prüfen Sie Ihren Start- und Schichtwechsel-G-Code!
- 1 – Bei Farbwechseln wird in den Abfallbehälter gespült. Bei jedem Farbwechsel erfolgen zwei Spülungen mit einer Länge entsprechend der in filament.json festgelegten `filament_drop_length` (plus `filament_drop_length_add` bei unterschiedlichen Materialien) durchgeführt.
- 2 – Nach dem Laden der neuen Farbe fährt der Druckkopf zum Abfallbehälter und übergibt die Steuerung anschließend wieder an den Slicer. Dieser Modus sollte nur mit einem für diesen Modus vorgesehenen Slicer-Profil verwendet werden.

```gcode
SAVE_ZMOD_DATA USE_TRASH_ON_PRINT=0
```

Um das Filament nach Abschluss des Druckvorgangs zu entfernen, verwenden Sie den Parameter [REMOVE_FILAMENT](/de/Global/#remove_filament).

```gcode
SAVE_ZMOD_DATA REMOVE_FILAMENT=1
```

Um festzulegen, wie viele Werkzeuge im Farbauswahlfenster angezeigt werden (falls diese Information nicht aus der Datei gelesen werden kann), verwenden Sie den Parameter [ALLOWED_TOOL_COUNT](/de/Global/#allowed_tool_count).

[Siehe Einrichtung der Vorverarbeitung](/de/Recommendations/#aktivieren-sie-die-md5-kontrolle)

```gcode
SAVE_ZMOD_DATA ALLOWED_TOOL_COUNT=16
```

Mit dem Parameter [SCAN_FILE_COLORS](/de/Global/#scan_file_colors) können Sie G-Code-Dateien nach Werkzeug-, Farb- und Materialinformationen durchsuchen. Mit dem Wert 2 werden nur die vom Slicer-Skript vorbereiteten Daten gelesen, ohne die ganze Datei zu scannen.

[Siehe Einrichtung der Vorverarbeitung](/de/Recommendations/#aktivieren-sie-die-md5-kontrolle)

```gcode
SAVE_ZMOD_DATA SCAN_FILE_COLORS=1
```

Mit dem Parameter [AUTO_ASSIGN_COLORS](/de/Global/#auto_assign_colors) können Sie die automatische Zuordnung von Farben aus der G-Code-Datei zu physischen Spulen aktivieren. Das Scannen von Dateien muss aktiviert sein, damit diese Funktion funktioniert. Bei einem Wert von 30 wird der Druck im leisen Modus abgebrochen, wenn es Probleme mit der automatischen Zuordnung gibt.

Sie können eigene Werte für den Druckabbruch im leisen Modus konfigurieren, indem Sie die folgenden Zahlen addieren:

* 2 (Mindestens ein Material stimmt nicht überein, z. B. wenn in der G-Code-Datei ABS angegeben ist, Sie aber nur PLA geladen haben, oder die Materialdaten nicht geladen werden konnten)
* 4 (Mindestens eine Farbe stimmt überhaupt nicht überein, in der Regel weil das Scannen von Dateien deaktiviert oder fehlgeschlagen ist)
* 8 (Mindestens eine Farbe stimmt schlecht überein)
* 16 (Mindestens eine physische Spule wurde in der Datei mehr als einem Werkzeugindex zugeordnet.)

[Siehe Einrichtung der Vorverarbeitung](/de/Recommendations/#aktivieren-sie-die-md5-kontrolle)

```gcode
SAVE_ZMOD_DATA AUTO_ASSIGN_COLORS=30
```

Wird ein Farbwechsel auf die bereits geladene Farbe aufgerufen, wird er normalerweise übersprungen, da er sinnlos ist. Falls Sie trotzdem den vollständigen Farbwechsel ausführen möchten, verwenden Sie den Parameter [ALWAYS_FULL_COLOR_CHANGE](/de/Global/#always_full_color_change).

```gcode
SAVE_ZMOD_DATA ALWAYS_FULL_COLOR_CHANGE=0
```

## **5. Wie man dem Drucker (AD5X) manuell mitteilt, welche Spule eingelegt ist**

Manchmal wechselt man die Spule manuell, aber der Drucker erkennt sie nicht und zeigt veraltete Informationen an.

Es gibt einen speziellen Befehl, um dies zu beheben.

**Geben Sie einfach diesen Befehl in die Konsole ein:**

```
SET_EXTRUDER_SLOT SLOT=1
```

**Was das bedeutet:**

* `SET_EXTRUDER_SLOT` ist ein Befehl, der sagt: „Drucker, merke dir die Spule!“
* `SLOT=1` ist die Nummer der Spule, die Sie gerade eingelegt haben. **Die Nummer kann geändert werden!**

**Beispiele:**

* Wenn Sie Filament von Spule Nummer 3 eingelegt haben, geben Sie ein: `SET_EXTRUDER_SLOT SLOT=3`.
* Wenn von der Spule Nummer 2, geben Sie ein: `SET_EXTRUDER_SLOT SLOT=2`.

Nach diesem Befehl weiß der Drucker, welche Spule aktiv ist, und verwechselt keine Farben mehr.

## **6. So konfigurieren Sie den Abfall beim Filamentwechsel**

Diese Einstellungen werden benötigt, um beim Wechseln der Spulen weniger Filament zu verschwenden. Um sie zu ändern, müssen Sie zunächst **den nativen Bildschirm des Druckers** mit dem Makro `DISPLAY_OFF` deaktivieren.

Im Modus ohne nativen Bildschirm sind folgende Sensoren verfügbar und aktiv:

- `Head Switch Sensor` - Vorhandensein von Filament im Extruder
- `IFS-Bewegungssensor` - Filamentbewegung im IFS

**Wie Sie diese Einstellungen finden:**

1.  Klicken Sie auf die Registerkarte **"Konfiguration"**.
2.  Suchen Sie den Ordner **`mod_data`** und öffnen Sie ihn.
3.  Suchen und öffnen Sie in diesem Ordner die Datei **`filament.json`**.

![Wo finde ich die Datei](../../images/109b0f0a-c87d-4f5c-9333-ebfbb8065b87.png)

In dieser Datei gibt es für jeden Kunststofftyp (PLA, ABS, PETG usw.) eine Liste von Werten. Ihre Bedeutung:

---

#### **Grundlegende Parameter (am häufigsten angepasst):**

Damit diese Einstellungen funktionieren, müssen Sie **den nativen Bildschirm des Druckers deaktivieren**. Verwenden Sie dazu das Makro `DISPLAY_OFF`.

1. **`temp`** – Düsentemperatur beim Filamentwechsel. **Der Standardwert ist materialabhängig.**

2. **`filament_drop_length` (Spüllänge)**

* **Einfach erklärt:** Wie viele Millimeter Filament der Drucker in den Abfallbehälter extrudiert, um die Düse von der vorherigen Farbe zu reinigen. Dies gilt beim Laden von Farben außerhalb des Druckvorgangs oder vor dem Druck sowie beim Farbwechsel, wenn USE_TRASH_ON_PRINT auf 1 gesetzt ist.

!!! tip "**Tipp:**"
	Erhöhen Sie diesen Wert, wenn sich die Farben beim Spulenwechsel vermischen. Verringern Sie ihn, um Abfall zu reduzieren.

3. **`filament_drop_length_add` (Zusätzliche Spülung)**

* **Einfach erklärt:** Zusätzliche Spüllänge beim Wechsel des Materialtyps (z. B. von PLA zu PETG), nicht nur der Farbe. Dies gilt beim Laden von Farben außerhalb des Druckvorgangs oder vor dem Druckvorgang sowie beim Farbwechsel, wenn USE_TRASH_ON_PRINT auf 1 gesetzt ist.

!!! info "**Warum dies erforderlich ist:**"
	Unterschiedliche Materialien mischen sich nicht gut, daher ist eine gründlichere Düsenreinigung notwendig.

4. **`nozzle_cleaning_length`** – Die Länge (in mm) des Filaments, das beim Reinigen der Düse aus dem Extruder gezogen wird, wenn die Spule nicht mehr verwendet wird. **Standard: 60 mm.**

5. **`filament_unload_into_tube`** – Die Länge des Filaments, die ins 4-in-1-Modul zurückgezogen wird, wenn der Extruder nicht mehr verwendet wird. **Standardwert: 70 mm.**

* Wenn Sie ein neueres 4-in-1-Modul verwenden, erhöhen Sie `filament_unload_into_tube` oder, als letzte Möglichkeit, `nozzle_cleaning_length`.

---

##### **Erweiterte Parameter (nicht ändern, wenn Sie sich über das Ergebnis nicht sicher sind):**

Damit diese Einstellungen funktionieren, müssen Sie **den nativen Bildschirm des Druckers** mithilfe des Makros `DISPLAY_OFF` deaktivieren.

* **`filament_tube_length`** – Gesamtlänge des PTFE-Schlauchs vom IFS-Modul zum Extruder. Nützlich für nicht standardmäßige Schläuche. **Standardwert: 1000 mm.**
* **`filament_unload_before_cutting`** – Rückzug des Filaments **vor** dem Schneiden. **Standardwert: 0 mm.**
* **`filament_unload_after_cutting`** – Rückzug des Filaments **nach** dem Schneiden, bevor das Filament in den Abfallbehälter befördert wird. **Standardwert: 5 mm.**
* **`filament_unload_after_drop`** – Rückzugsdistanz nach dem Spülen, um Nachlaufen zu verhindern. **Standardwert: 3 mm.**
* **`filament_extruder_speed`** – Geschwindigkeit (in mm/min), mit der Filament in den Extruder geladen wird. **Standardwert: 300 mm/min (5 mm/s).**
* **`filament_ifs_speed`** – Geschwindigkeit (in mm/min), mit der das IFS-Modul arbeitet. **Standardwert: 1200 mm/min (20 mm/s).**
* **`filament_fan_speed`** – Lüfterdrehzahl (0–255) während des Spülens zum Abkühlen des ausgetretenen Kunststoffs. **Standardwert: 102.**
* **`filament_autoinsert_empty_length`** – Filamentlänge, die beim automatischen Laden in einen leeren Extruder eingezogen wird. **Standardwert: 600 mm.**

* **`filament_autoinsert_full_length`** – Filamentlänge, die beim Filamentwechsel eingezogen wird. **Standardwert: 550 mm.**

* **`filament_autoinsert_ret_length`** – Rückzugsdistanz nach Auslösung des Extrudersensors (nur bei leerem Extruder). **Standardwert: 90 mm.**

* **`filament_autoinsert_speed`** – Automatische Einzugsgeschwindigkeit (mm/min). **Standardwert: 1200 mm/min (20 mm/s).**

!!! warning "**Warnung!**"
	Die Änderung erweiterter Parameter kann zu Fehlfunktionen des Druckers, Filamentstaus oder Hardwareschäden führen. Nehmen Sie Änderungen nur vor, wenn Sie die Funktion und die potenziellen Folgen jedes Parameters vollständig verstehen.

!!! info "**Wichtig:**"
	Um Abfall zu reduzieren, verringern Sie zunächst die Werte für **`filament_drop_length`** und **`filament_drop_length_add`** für Ihr Material. Vergessen Sie nicht, die Datei nach den Änderungen zu speichern!

## **Slicer-gesteuerte Reinigung (Purge)**

Die Reinigung kann stattdessen vom Slicer gesteuert werden, indem man für `USE_TRASH_ON_PRINT` einen anderen Wert als den Standardwert `1` verwendet.

##### Nopoop-Modus (`SAVE_ZMOD_DATA USE_TRASH_ON_PRINT=0`)

In diesem Modus wird vom Drucker während des Farbwechsels keine Reinigung durchgeführt. Der Drucker schneidet das Filament ab, kehrt zum Reinigungsturm (Prime Tower) zurück, um das Filament zu ent- und zu laden, und setzt den Druck dann sofort von dort aus fort.

In der ersten Schicht fährt der Drucker während des Filamentwechsels stattdessen zum Abwurfschacht, kehrt aber danach zum Reinigungsturm zurück, ohne "Poop" (Abfall) zu produzieren.

Um das alte Filament in diesem Modus ordnungsgemäß zu reinigen, wird empfohlen, die Option **"Reinigung im Reinigungsturm" (Purge into prime tower)** in den Einstellungen von OrcaSlicer zu aktivieren. Sie finden sie in den Druckereinstellungen auf der Registerkarte **"Multimaterial"**. Sie können dann die Einstellung **"Flush Volumes"** verwenden, um die Reinigungsmengen anzupassen. Wenn Sie den automatisch berechneten Spülmengen einen festen Betrag hinzufügen möchten, können Sie dies tun, indem Sie das **"Düsenvolumen" (Nozzle Volume)** unter dem Reiter **"Allgemein"** der Druckereinstellungen festlegen.

Es ist normal, dass Ihr Reinigungsturm bei Verwendung dieser Option erheblich größer als gewöhnlich ist, insbesondere bei geringen Schichthöhen.

Zusätzlich können Sie in diesem Modus Optionen wie **"Düse in der Stützstruktur des Objekts reinigen" (Purge to this object)**, **"Düse in der Füllung des Objekts reinigen" (Purge to infill)** usw. verwenden, um die Menge des in den Reinigungsturm gespülten Abfalls zu reduzieren.

Diese Option wird nur in ***OrcaSlicer*** unterstützt; sie kann in ***Bambu Studio*** aufgrund des Fehlens von **"Reinigung im Reinigungsturm"** nicht verwendet werden.

##### Slicer-gesteuerter Poop-Modus (`SAVE_ZMOD_DATA USE_TRASH_ON_PRINT=2`)

In diesem Modus führt der Drucker während des Farbwechsels keine eigene Reinigung durch. Der Drucker schneidet das Filament ab, fährt zum Abwurfschacht und übergibt die Steuerung wieder an den Slicer.

Dieser Modus erfordert eine entsprechende Unterstützung durch das Druckerprofil im Slicer; insbesondere ist ein Filamentwechsel-G-Code erforderlich, der den Abwurf (Pooping) und die anschließende Rückkehr zum Reinigungsturm verwaltet. Verwenden Sie diesen Modus NICHT mit G-Code, der nicht speziell dafür gesliced wurde.

Bei der Verwendung von OrcaSlicer können Optionen wie **"In Infill reinigen"** in diesem Modus nicht verwendet werden. Dies ist ein Fehler in OrcaSlicer und kann nicht durch Z-Mod behoben werden. In Bambu Studio funktionieren sie korrekt.

##### Druckerprofile

Druckerprofile, die für die Slicer-gesteuerte Reinigung eingerichtet sind, stehen zur Verfügung.

- [OrcaSlicer](https://github.com/ghzserg/zmod_preprocess/tree/main/profiles/AD5X/Slicerpoop/orcaslicer)
- [Bambu Studio](https://github.com/ghzserg/zmod_preprocess/tree/main/profiles/AD5X/Slicerpoop/bambustudio)

Für den normalen Druck ist die [automatische G-Code-Konfiguration im Z-Mod Printer Agent](OrcaSlicer.md#automatische-g-code-konfiguration) verfügbar. Für die vom Slicer gesteuerte Reinigung verwenden Sie die speziellen Profile oben.

Diese Profile entsprechen weitgehend den Standard-AD5X-Profilen, mit folgenden Ausnahmen:

- Alle benutzerdefinierten Z-Mod-G-Codes hinzugefügt, einschließlich des entsprechenden Filamentwechsel-G-Codes für ```USE_TRASH_ON_PRINT=2```
- **"Reinigung im Reinigungsturm"** aktiviert (nur OrcaSlicer)
- Automatisches Setzen des korrekten ```USE_TRASH_ON_PRINT```-Werts zu Beginn des Drucks
- Z-Hop-Typ auf Normal eingestellt
- Düsenvolumen auf 144 eingestellt
- Filament-Entladezeit auf 66 s eingestellt für genauere Schätzungen (basierend auf den Standardwerten in filament.json)
- Lüfter-Anlaufzeit auf 1,5 s und Kickstart auf 0,5 s eingestellt (nur OrcaSlicer)

In OrcaSlicer können Sie zwischen den beiden Modi wechseln, indem Sie die Einstellung "Reinigung im Reinigungsturm" ändern. Wenn diese aktiviert ist, wird der Nopoop-Modus verwendet. Wenn sie deaktiviert ist, wird der Poop-Modus verwendet. Das Profil stellt den korrekten USE_TRASH_ON_PRINT-Wert zu Beginn eines Drucks automatisch für Sie ein.

Bei der Verwendung von Bambu Studio wird nur der Poop-Modus unterstützt.

**Wenn Sie einen Druck mit diesen Profilen im Slicer-gesteuerten Poop-Modus durchführen, stellen Sie sicher, dass Sie Ihre USE_TRASH_ON_PRINT-Einstellung wieder auf 0 oder 1 zurücksetzen, bevor Sie mehrfarbigen G-Code drucken, der nicht mit diesen Profilen gesliced wurde.**

### Spülvolumen beim Farbwechsel kalibrieren { #ifs_purge_test }

Mit dem Makro `IFS_PURGE_TEST` lässt sich das Spülvolumen für einen einzelnen Farbwechsel bestimmen. Es wechselt das Filament und extrudiert eine Reihe von Punkten mit gleichem Volumen. Starten Sie den Test direkt in der Konsole ohne geslicte Datei.

Deaktivieren Sie beim AD5X das Originaldisplay (`DISPLAY_OFF`). Starten Sie den Test nur, wenn kein Druck läuft oder pausiert ist. Er funktioniert bei allen Werten von `USE_TRASH_ON_PRINT` (0, 1 oder 2) und behält die Einstellung bei. Räumen Sie das Druckbett frei, heizen Sie es auf die für das Material passende Temperatur, referenzieren Sie alle Achsen und laden Sie ein Bettnetz für den gesamten Druckbereich. Der X- und Y-Versatz muss jeweils null sein.

```gcode
IFS_PURGE_TEST FROM=1 TO=2 STEP=10 COUNT=12
```

- `FROM` und `TO` sind zwei unterschiedliche physische IFS-Steckplätze. Das Beispiel prüft den Wechsel von Steckplatz 1 zu Steckplatz 2.
- `STEP` ist das Filamentvolumen pro Punkt und liegt zwischen 1 und 30 mm³. Der Standardwert beträgt 10 mm³.
- `COUNT` ist die Anzahl der Punkte und liegt zwischen 1 und 12. Der Standardwert beträgt 12.

Zählen Sie die Punkte von links nach rechts ab 1. Multiplizieren Sie die Nummer des ersten Punkts ohne Reste der alten Farbe mit `STEP`. Punkt 6 ergibt bei `STEP=10` beispielsweise 60 mm³. Sind an allen Punkten noch Reste der alten Farbe sichtbar, wiederholen Sie den Test mit einem größeren `STEP`.

Tragen Sie das Ergebnis in OrcaSlicer in die passende Zelle der Matrix **Flush Volumes** ein und slicen Sie das Modell erneut. Messen Sie den Farbwechsel in Gegenrichtung separat. Die Matrix gilt, wenn der Slicer das Spülvolumen vorgibt. Bei `USE_TRASH_ON_PRINT=1` verwendet Z-Mod die Filamenteinstellungen aus `filament.json`.

## **7. Filamenttypen hinzufügen oder entfernen**

Damit diese Einstellungen funktionieren, müssen Sie **den nativen Bildschirm des Druckers** mit dem Makro `DISPLAY_OFF` deaktivieren.

Um einen neuen Filamenttyp hinzuzufügen, fügen Sie Folgendes in `mod_data/user.cfg` hinzu:
```
[zmod_ifs]
filament_NEWTYPE: 300
```
Dabei wird `NEWTYPE` durch den gewünschten Filamenttyp (z. B. HIPS) ersetzt, und die Zahl ist die Extrudertemperatur zum Laden, Entladen und Spülen dieses Filaments.

Um einen Filamenttyp auszublenden, fügen Sie Folgendes in `mod_data/user.cfg` hinzu:
```
[zmod_color]
hide_filament_types: XXX,YYY,ZZZ
```
Dabei werden `XXX`, `YYY`, `ZZZ` durch die gewünschten Filamenttypen ersetzt (z. B. `PLA-CF,PETG-CF,SILK`). Sie können dies verwenden, um die Standardtypen auszublenden oder um Typen auszublenden, die Sie manuell über die oben genannte Einstellung hinzugefügt haben. Dadurch wird der Filamenttyp nicht deaktiviert; er wird lediglich im Typauswahlmenü ausgeblendet.

```IFS_PRINT_DEFAULTS``` - gibt die verfügbaren Filamenttypen und deren Schmelztemperaturen aus

---

## **8. Eigene AD5X-Farben hinzufügen**

Damit diese Einstellungen funktionieren, müssen Sie **den nativen Bildschirm** mit dem Makro `DISPLAY_OFF` deaktivieren.

Um eine Farbe hinzuzufügen oder umzubenennen, öffnen Sie `mod_data/color/de.json` (verwenden Sie Ihre Sprache anstelle von `de`) und fügen Sie eine neue Farbe hinzu oder benennen Sie eine bestehende um.

Damit der Farbname auf den Schaltflächen angezeigt wird, muss er mit einem Unterstrich `_` beginnen.

Beispiel:
```
{
  "ffffff": "weiß",
  "fffff1": "_transparent",
  "fef043": "hellgelb",
  "dcf478": "hellgrün",
  "0acc38": "green",
  "067749": "dunkelgrün",
  "0c6283": "blau-grün",
  "0de2a0": "türkis",
  "75d9f3": "blau",
  "45a8f9": "blau",
  "2750e0": "dunkelblau",
  "46328e": "lila",
  "a03cf7": "helles Lila",
  "f330f9": "magenta",
  "d4b0dc": "flieder",
  "f95d73": "rosa",
  "f72224": "rot",
  "7c4b00": "braun",
  "f98d33": "orange",
  "fdebd5": "beige",
  "d3c4a3": "hellbraun",
  "af7836": "terracotta",
  "898989": "grau",
  "bcbcbc": "hellgrau",
  "161616": "schwarz"
}
```

Die Beschriftung `_transparent` wird auf den Schaltflächen angezeigt.

---

## Filament-Synchronisierung mit OrcaSlicer AD5X

Damit diese Einstellungen funktionieren, müssen Sie **den nativen Bildschirm des Druckers** mit dem Makro `DISPLAY_OFF` deaktivieren.

Der Parameter `orca_lanes` veröffentlicht die IFS-Slots in der Moonraker-Datenbank. OrcaSlicer liest von dort Farbe und Typ des Filaments für die Schaltfläche „Filament synchronisieren“, wenn der Drucker über [Octo/Klipper](/de/Recommendations/#senden-sie-dateien-zum-drucken-über-octoklipper) mit dem Printer Agent `Moonraker` hinzugefügt wurde.

- `True` - Slots veröffentlichen (Standard)
- `False` - nicht veröffentlichen

Wenn die Farben von HelixScreen verwaltet werden (`helix = 1`), wird die Veröffentlichung unabhängig von `orca_lanes` übersprungen, damit dessen Daten nicht überschrieben werden.

Zum Deaktivieren in `mod_data/user.cfg` hinzufügen:

```
[zmod_color]
orca_lanes: False
```

??? info "Details"
    Die Slots werden im Namespace `lane_data` im selben Format wie bei AFC und Happy Hare geschrieben: Slot 1 → `lane0`, …, Slot 4 → `lane3`, z. B. `"lane0": {"lane": "0", "material": "PETG", "color": "#161616", "name": "PETG"}`. Beim Start von Klipper werden alle Slots veröffentlicht, danach bei jeder Farb- oder Typänderung nur der geänderte Slot. Ein Slot mit Typ `?` wird entfernt, das Vorhandensein von Filament laut Sensoren wird nicht berücksichtigt. Die externe Spule wird nicht veröffentlicht.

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
- Das AFC-Fenster hat den Schalter „Bed mesh“. Er ändert die globale Einstellung sofort, noch vor dem Klick auf „Drucken“.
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

## 9. Korrektur der Arbeit mit Abfallbehälter und Filamentschneider AD5X

[Alternative Anweisungen](/de/Setup/#achtung-ad5x)

Die Koordinaten von Abfallbehälter und Messer können bei verschiedenen AD5X-Druckern unterschiedlich sein. Manchmal kann der Unterschied bis zu 4 mm betragen.

Das führt dazu, dass:

- das Filament nicht in den Abfallbehälter gelangt;
- das Messer das Filament nicht schneidet;
- der Druckkopf gegen die Wand stoßen kann.

So beheben Sie das:

1. Aktualisieren Sie Z-Mod.
2. Öffnen Sie die Datei `/rw/Adventurer5M.json`.
3. Suchen Sie Zeilen wie:
```json
{
	"CutXOffset" : 0.5,
	"CutYOffset" : -0.20000001788139343,
	"xOffset" : 0.0,
	"yOffset" : -0.20000001788139343,
	"zOffset" : 0.0,
	"zProbeOffset" : 0.004999995231628418
},
```
<img width="504" height="241" alt="image" src="../../images/8647b1fe-594c-4bb3-91ee-560cfe4a58fd.png" />

Ersetzen Sie **nur** diese Werte:
```json
"CutXOffset": 0.0,
"CutYOffset": 0.0,
"xOffset": 0.0,
"yOffset": 0.0,
```

4. Geben Sie den Befehl `UPDATE_FF_OFFSET` ein (damit werden die Einstellungen aktualisiert).
5. Geben Sie dann ein: `_GOTO_TRASH` (der Drucker fährt zum Abfallbehälter).

---

### Einstellung des AD5X-Abfallbehälters

[Alternative Anweisungen](/de/Setup/#achtung-ad5x)

1. Geben Sie den Befehl `_GOTO_TRASH` ein – der Druckkopf fährt zum Abfallbehälter.
2. Wenn sich der Abfallbehälter nicht schließt, bewegen Sie den Druckkopf vorsichtig, bis sich der Abfallbehälter schließt. Verwenden Sie GCODE: ```G1 Y230.2```
3. Prüfen Sie, welche **Y**-Koordinate Sie jetzt haben.
4. Ziehen Sie 229 von dieser Zahl ab. Das Ergebnis ist Ihr `yOffset`.
5. Prüfen Sie, welche **X**-Koordinate Sie jetzt haben.
6. Ziehen Sie 52.5 von dieser Zahl ab. Das Ergebnis ist Ihr `xOffset`.

Beispiele:

- Wenn Y = 230.2, dann ist `yOffset = 230.2 - 229 = 1.2`
- Wenn Y = 228.4, dann ist `yOffset = 228.4 - 229 = -0.6`
- Formel: `yOffset = Y - 229`

Schreiben Sie diese Zahl in die Datei `/rw/Adventurer5M.json`. Der Abfallbehälter ist eingerichtet.

7. Geben Sie den Befehl ein: `UPDATE_FF_OFFSET` (damit werden die Einstellungen aktualisiert).
8. Geben Sie anschließend `_GOTO_TRASH` ein (der Drucker fährt erneut zum Abfallbehälter).

---

### Einrichten des AD5X-Messers

[Alternative Anweisungen](/de/Setup/#achtung-ad5x)

1. Geben Sie den Befehl `_CUT_PRUTOK` ein – der Druckkopf fährt zum Messer.
2. Benutzen Sie den Bildschirm, um den Kopf zu bewegen, bis das Messer aktiviert wird. Verwenden Sie GCODE: ```G1 Y-7.7``` ```G1 X-1.7```
3. Überprüfen Sie Ihre X- und Y-Koordinaten.
4. Für **Y**:

    - Ziehen Sie den Betrag Ihrer Y-Koordinate von **7.5** ab.
        - Beispiel: Wenn Y = -7.7, dann ist `CutYOffset = 7.5 - 7.7 = -0.2`
        - Beispiel: Wenn Y = -5.9, dann ist `CutYOffset = 7.5 - 5.9 = 1.6`
        - Formel: `CutYOffset = 7.5 + Y`

5. Für **X**:

    - Ziehen Sie den Betrag Ihrer X-Koordinate von **2.5** ab.
        - Beispiel: Wenn X = -1.7, dann ist `CutXOffset = 2.5 - 1.7 = 0.8`
        - Beispiel: Wenn X = -2.8, dann ist `CutXOffset = 2.5 - 2.8 = -0.3`
        - Formel: `CutXOffset = 2.5 + X`

Schreiben Sie diese Werte in die Datei `/rw/Adventurer5M.json`. Das Messer ist kalibriert.

6. Geben Sie den Befehl `UPDATE_FF_OFFSET` ein (damit werden die Einstellungen aktualisiert).
7. Geben Sie anschließend `_GOTO_TRASH` ein (der Drucker fährt zum Abfallbehälter).

Starten Sie den Drucker neu – fertig.

---

## Abfallbehälter-Setup auf nativer AD5X-Firmware

1. Gehen Sie auf die Registerkarte "i" und drücken Sie die Schaltfläche "Status".
   
   <img width="800" height="480" alt="image" src="../../images/08a99d33-c970-4e86-933d-0064b447f5b7.png" />

2. Wechseln Sie zur Registerkarte 6
   
   <img width="800" height="480" alt="image" src="../../images/a0eb4b8f-552b-4e58-86d7-2b47b8b0035c.png" />

3. Drücken Sie die Taste `Extruder in Abfallbehälterposition bringen` und halten Sie sie 20 Sekunden lang gedrückt.

	<img width="800" height="480" alt="image" src="../../images/81213d65-bf06-4d33-8e4a-eb3aae2782d7.png" />

4. Positionieren Sie den Druckkopf im Abfallbehälter so, dass dieser sich schließt. Parken Sie den Druckkopf mithilfe der Steuerungspfeile so am Gehäuse, dass er den Verschlusshebel ausreichend betätigt, die Düse sich hinter dem beweglichen Verschluss befindet und der Verschluss bündig mit der Vorderseite des Gehäuses abschließt.
   
   <img width="800" height="480" alt="image" src="../../images/7b506200-0d61-4b88-aaf8-40475e3ad463.png" />
   
   Drücken Sie die Taste „Set“.

5. Drücken Sie `Move the extruder to cutter striker position` und halten Sie die Taste für 20 Sekunden gedrückt.

	<img width="800" height="480" alt="image" src="../../images/e61c61c0-f1a1-4535-b9ef-37baa4ab1d8c.png" />

6. Stellen Sie das Messer ein. Drücken Sie `CutX` – das Messer sollte das Filament ohne Durchrutschen oder Anschlagen durchtrennen.
   
   <img width="800" height="480" alt="image" src="../../images/a0c1939e-dada-48cb-8789-df43999bf99b.png" />
   
   Drücken Sie die Taste `Set`.

---

## **10. IFS-Befehle**

Damit diese Einstellungen funktionieren, müssen Sie **den nativen Bildschirm** mit dem Makro `DISPLAY_OFF` deaktivieren.

- `IFS_F10` - Filament einlegen
- `IFS_F11` - Filament entfernen
- `IFS_F13` - IFS-Status
- `IFS_F15` - Treiber zurücksetzen
- `IFS_F18` - Filament in allen Kanälen freigeben
- `IFS_F23` - Filament als eingelegt markieren
- `IFS_F24` - Filament andrücken
- `IFS_F39` - Filament freigeben
- `IFS_F112` - Filamentzufuhr stoppen
- `PURGE_PRUTOK_IFS` - Filament vom IFS zum Extruder spülen
- `REMOVE_PRUTOK_IFS` - Filament anhand der Filamentnummer entfernen
- `INSERT_PRUTOK_IFS` - Filament anhand der Filamentnummer in das IFS einlegen
- `SET_CURRENT_PRUTOK` - Klipper mitteilen, welches Filament aktuell aktiv ist
- `ANALOG_PRUTOK` - Gleichwertiges Filament laden
- `IFS_MOTION` - Prüfen, ob das Filament gestoppt hat oder ausgegangen ist

Parameter des IFS-Moduls:

- debug - Fehlersuche (True, *False*)
- silk_count - ab welchem Versuch das Filament als im IFS vorhanden gilt (*1*)
- stall_count - ab welchem Versuch das Filament als angehalten gilt (*1*)
- retry_count - Anzahl der Wiederholungen des Befehls bei einem Fehler (*3*)
- next_cmd_delay - Wartezeit zwischen der Verarbeitung der IFS-Antwort und dem Senden des nächsten Befehls (*0.2*)
- send_ff_terminator - aktiviert oder deaktiviert eine Verzögerung von 0,2 s + das Senden von 0xFF nach einem IFS-Befehl; kann von sehr alter IFS-Firmware benötigt werden (True, *False*)
- filament_NEWFILAMENT - neuen Filamenttyp hinzufügen; Parameter – Lade- und Entladetemperatur für dieses Material.

Eingestellt über `mod_data/user.cfg`:
```
[zmod_ifs].
debug: True
silk_count: 1
stall_count: 1
filament_NEWTYPE: 300
```

## **11. IFS-Firmware wiederherstellen**

Um die IFS-Firmware wiederherzustellen, benötigen Sie ein **ARM J-LINK V9** Programmiergerät.

<img width="800" height="800" alt="image" src="../../images/ae91768b-00d8-4e36-a62d-3056a7e117bf.png" />

<img width="960" height="479" alt="image" src="../../images/f623fa41-4bc3-40a4-a434-5d8ad717792b.png" />

Löten Sie Drähte an die IFS-Platine.

<img width="579" height="774" alt="image" src="../../images/cb2b2f72-9eba-4831-8cea-072813b6e0e3.png" />

Anschließen:

- CLK an SWCK
- DIO an SWIO
- VCC an 3,3
- GND an GND

<img width="346" height="390" src="../../images/19438d58-9879-48e5-8acc-bfb21ce4549c.png" />

- Zielgerät - `Nations N32G455RE`.
- Zielschnittstelle: `SWD`
- Geschwindigkeit: `4000`
- Erstes Kästchen ankreuzen
- Zweites Kästchen deaktivieren

1. Verbinden
2. Wählen Sie die [Firmware-Datei](/de/Native_FW/#5x-ifs). **Vergessen Sie nicht, sie zu entpacken**.
3. Drücken Sie **F7** und warten Sie, bis das Flashen abgeschlossen ist.

## IFS: sensor error: Serial communication error: read failed: device reports readiness to read but returned no data (device disconnected or multiple access on port?)

Dieser Fehler tritt auf, wenn der native Bildschirm und der Mod gleichzeitig auf den IFS zugreifen.

Es empfiehlt sich, die Ausschaltzeit des nativen Bildschirms auf 10 Sekunden zu verringern: ```SAVE_ZMOD_DATA DISPLAY_OFF_TIMEOUT=10```
