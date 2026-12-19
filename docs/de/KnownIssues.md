# Bekannte Fehler im originalen Klipper

Für einen stabilen Betrieb wird Z-Mod Klipper empfohlen. Das originale Klipper 11/12 bleibt aus Kompatibilitätsgründen verfügbar, einzelne Korrekturen interner Fehler werden jedoch möglicherweise nicht zurückportiert. Hier sind bekannte, im originalen Klipper noch nicht behobene Fehler aufgeführt.

## Rückstau von Lüfterbefehlen beim Ausschließen von Objekten { #stock-fan-pwm }

**Modelle:** AD5M / AD5M Pro, AD5X, Creator 5 / Creator 5 Pro mit originalem Klipper. Unabhängig vom Bildschirmmodus.

Enthält ein ausgeschlossenes Objekt viele Änderungen der Lüftergeschwindigkeit, können ältere Klipper-Versionen zahlreiche PWM-Aktualisierungen einplanen und dadurch Geschwindigkeitsänderungen oder das Abschalten des Lüfters erheblich verzögern. Der Rückstau wurde durch [Regressionstests](https://github.com/ghzserg/base/actions/runs/49581616584) in einem Planungsmodell bestätigt. Die tatsächliche Verzögerung am Drucker und das Auftreten von E0011 in diesem Szenario wurden nicht überprüft.

**Lösung:**

- AD5M / AD5M Pro / AD5X — [Klipper 14 aktivieren](System.md#update_mcu): `UPDATE_MCU FORCE=new`. Vor dem Wechsel die vollständige Anleitung einschließlich der Wiederherstellung des originalen Klippers lesen. Klipper 14 besteht diesen Test.
- Creator 5 / Creator 5 Pro — [Z-Mod Klipper C5 aktivieren](Global.md#klipper_c5): `SAVE_ZMOD_DATA KLIPPER_C5=1`, anschließend den Drucker neu starten. Eine aktuelle Klipper-C5-Version mit der [Korrektur](https://github.com/ghzserg/zmod_klipper_c5/pull/31) verwenden. Die MCU-Firmware muss nicht geändert werden.

Andere Ursachen von [E0011](Global.md#fix_e0011) und [E0017](Global.md#fix_e0017) werden separat beschrieben.

## CANCEL-Befehl wird nicht unterstützt { #stock-cancel }

**Modelle:** AD5M / AD5M Pro, AD5X, Creator 5 / Creator 5 Pro mit originalem Klipper. Unabhängig vom Bildschirmmodus.

Der Befehl [CANCEL](Main.md#cancel) wird vom originalen Klipper nicht unterstützt. Dafür muss Z-Mod Klipper aktiviert werden: [Klipper 14 für AD5M / AD5M Pro / AD5X](System.md#update_mcu) oder [Z-Mod Klipper C5 für Creator 5 / Creator 5 Pro](Global.md#klipper_c5).
