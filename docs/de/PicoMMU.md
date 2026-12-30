# PicoMMU — Vierfarbdruck auf dem AD5M

PicoMMU ist ein externes Filamentzuführsystem des Projekts [LH Stinger](https://github.com/lhndo/LH-Stinger/wiki/Pico-MMU).

**Autoren der Anpassung und ursprünglichen Anleitung für FlashForge Adventurer 5M (April 2025): Dmitry [@demosVLZ](https://t.me/demosVLZ) und Dmitry [@Sly_Lynxx](https://t.me/Sly_Lynxx).** Dank an [@darksimpson](https://t.me/darksimpson) und [@Voron_Kor](https://t.me/Voron_Kor) für die RAM-Aufrüstanleitung sowie @zedserg für Z-Mod. Die ursprüngliche EBB42-Konfiguration stammt von Nick1 und DasSammy; die Makros stehen unter [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).

!!! warning "Experimenteller Umbau"
    Die Autoren bauten zwei AD5M mit Z-Mod, Klipper 0.11 und 256 MB aufgerüstetem RAM. 128 MB Serien-RAM, AD5M Pro und aktuelles Klipper 14 wurden nicht getestet. Der Umbau erfordert zusätzliche Strom- und USB-Anschlüsse. Niemals unter Spannung arbeiten. Falsche Verdrahtung, Firmware oder Einstellungen können den Drucker beschädigen. Alte Konfigurationen nicht ungeprüft verwenden.

## Varianten

- @demosVLZ: seitliche Gehäuseverkleidung, obere Glasscheibe entfernt, Tisch-Spulenhalter.
- @Sly_Lynxx: offener Serienrahmen, Spulenhalter in vorhandenen Bohrungen.

## Teile

| Teil | Menge |
| --- | --- |
| Servo EMAX ES3004 | 1 |
| BIGTREETECH EBB42 CAN (Konfiguration V1.2) | 1 |
| NEMA 17 17HS4401, max. 40 mm Länge | 1 |
| D-Welle 5 × 90 mm | 2 |
| Lager MR115 | 4 |
| Lager MR83 | 4 |
| Gehärtete BMG-Zahnräder mit Madenschraube | 4 Sätze |
| PTFE-Schlauch, außen 4 mm, innen 3 mm | 4 m |
| ECAS 4 Spannhülsen | 8 + 4 für Halter |
| Weicher GT2-Riemen (Breite nach Projektanleitung zuschneiden) | 25 cm |
| Kailh GM 4.0 Red Dot Schalter | 1 |
| Stahlkugel 4 mm | 1 |
| M3 × D5 × L4 Gewindeeinsätze | 1 Packung |
| Zweipolige 24-V-Stromleitung | 1,2 m |
| Zweipolige Schalterleitung | 70 cm |
| USB-Type-C-Kabel, druckerseitiger Stecker und Ferritfilter | 1 Satz |
| M3-Schrauben | nach Bedarf |

PETG wurde für die meisten Teile verwendet, ABS für den Hub empfohlen. In einem Aufbau wurden D-Wellen aus PETG gedruckt. Historische Kosten Februar–März 2025: 4811 RUB bei @Sly_Lynxx, etwa 3000 RUB mehr bei @demosVLZ; keine aktuelle Schätzung.

## EBB42-Firmware

Das ursprüngliche Archiv enthielt `klipper_v0.11.0-312.bin` und STM32CubeProgrammer. Für aktuelles Z-Mod zuerst die MCU-Kompatibilität mit der Klipper-Version prüfen; die alte Binärdatei nicht automatisch installieren. Platinenrevision und Verdrahtung prüfen: [BTT EBB](https://github.com/bigtreetech/EBB), [STM32CubeProgrammer](https://www.st.com/en/development-tools/stm32cubeprog.html).

## Drucken, Montage und Anschluss

Der [LH-Stinger-Anleitung](https://github.com/lhndo/LH-Stinger/wiki/Pico-MMU) folgen und das 3D-Modell zur Montagekontrolle nutzen. Zahnrad- und Platinenabdeckungen, Rahmenhalter, Hub und optional [ECAS-Tisch-Spulenhalter](https://github.com/lhndo/LH-Stinger/tree/main/User_Mods/MMU/Spool%20Holder%20-%20%40LH) drucken. Das Autorenarchiv enthält spezielle AD5M-Modelle für Hub, Halter und Abdeckungen; für einen exakten Nachbau sind diese Dateien erforderlich.

PicoMMU rechts oben montieren; Hub an die Pro-Druckkopfabdeckung schrauben. Für den normalen Druckkopf wird eine geeignete gedruckte Abdeckung benötigt. Die Autoren nutzten 465 mm lange Schläuche (500 mm mit Gehäuse); Abstand zum Parkpunkt separat kalibrieren. Freiraum zu Beleuchtung und Verkleidung im gesamten Verfahrbereich prüfen und Kollisionen vermeiden.

Anschluss über 24 V und USB. Im ursprünglichen Aufbau musste der fehlende USB-Stecker auf dem Mainboard nachgerüstet und ein Kabel gefertigt werden. Vor dem Einschalten Pinbelegung der konkreten Platinen, Polarität und Kurzschlussfreiheit prüfen.

## Z-Mod-Konfiguration

Die ursprüngliche Anleitung entstand vor den [Z-Mod-Plugins](Plugin.md). Früher wurden `sp_mmu.cfg`, `sp_mmu_code.cfg` und `user.cfg` manuell nach `mod_data` kopiert. **Eine vorhandene `user.cfg` nicht komplett ersetzen.** Ein modernes Plugin muss druckerspezifische Einstellungen vom aktualisierbaren Code trennen.

Vor Einsatz MCU-Verbindung (ursprünglich `/dev/ttyACM0`), Motorstrom, Servowinkel, Abstände und Spitzenformung prüfen; ebenso Filamentsensor und Lade-/Entladebefehle, `RESUME`, `PAUSE`, Abbruch, Temperaturschutz und Zustandswiederherstellung (der alte Code überschreibt `RESUME`), Speicherung in der bestehenden `mod_data/variables.cfg` ohne Überschreiben sowie Display- und Klipper-Kompatibilität.

Bei `SP: WARNING - gcode vs toolhead Z saved position greater than the warning threshold!` empfahl die alte Anleitung eine Änderung von `position_endstop` und eine neue Bettvermessung. Für aktuelles Z-Mod **nicht ohne Diagnose** von Koordinaten, Z-Offset und Bett-Mesh durchführen. Prüfung nicht deaktivieren und Endstop nicht automatisch ändern.

Vor dem Abziehen von USB die PicoMMU-Konfiguration deaktivieren und den Drucker stoppen: Klipper startet nicht ohne die konfigurierte MCU.

## Kalibrierung und Slicer

[Klipper und Slicer Setup](https://github.com/lhndo/LH-Stinger/wiki/Pico-MMU) befolgen. Zuerst Servo, Sensor und jeden Kanal prüfen, dann Zuführwege, Laden, Entladen und Spitzenformung kalibrieren. Erst danach Farbwechsel und Fehlerbehebung bei einem kleinen beaufsichtigten Druck testen.

## GuppyScreen, Fluidd und Mainsail

In der ursprünglichen `user.cfg` öffnet `_GUPPY_MACRO` das Menü für Laden/Wechsel der Kanäle 0–3, `_EXIT` schließt es. [Video der Autoren](https://t.me/FF_5M_5M_Pro/1/665044?single). Erzwingen oder Zurücksetzen des geladenen Kanals ändert nur den gespeicherten Zustand, nicht das physische Filament. Nicht verwenden, wenn der tatsächliche Zustand unbekannt ist.

## Spoolman

[Spoolman](Spoolman.md) läuft separat auf einem externen Gerät. Die ursprüngliche Konfiguration ordnet jedem Kanal eine Spulen-ID zu und wechselt die aktive Spule beim Farbwechsel. Nur den benötigten Abschnitt `[spoolman]` mit der eigenen Serveradresse übernehmen, nicht die alten Autorisierungseinstellungen. Spule erst nach erfolgreichem Filamentwechsel umschalten.

Bis Anpassung und Hardwaretests abgeschlossen sind, dokumentiert diese Anleitung das ursprüngliche Projekt; ein einsatzbereites Plugin für aktuelles Z-Mod ist noch nicht veröffentlicht.
