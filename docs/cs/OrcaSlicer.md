# Z-Mod Printer Agent pro OrcaSlicer

[Z-Mod Printer Agent](https://github.com/ghzserg/zmod_orca) je plugin pro původní OrcaSlicer 2.5.3 a novější s podporou Python agentů. Připojuje se k Z-Modu přes Moonraker v místní síti.

**Doporučuje se OrcaSlicer 2.6.0 nebo novější (po vydání).** Do té doby používejte aktuální [Nightly sestavení](https://github.com/OrcaSlicer/OrcaSlicer/releases/tag/nightly-builds). OrcaSlicer 2.5.3 je podporován s omezeními.

- AD5M / AD5M Pro: odesílání souborů, kamera a ovládání tiskárny.
- AD5X: navíc přiřazení filamentů při odesílání tisku (IFS, včetně IFS Jacker až se 16 sloty).
- Creator 5 / Creator 5 Pro: výběr nástrojů a cívek, Auto PA.

!!! warning
    Plugin je experimentální. Základní funkce byly testovány na C5 Pro; AD5M, AD5X a nové funkce ještě vyžadují testování. Používejte pouze důvěryhodnou místní síť; nezpřístupňujte Moonraker z internetu.

## Instalace

- **Orca Plugin Hub:** přihlaste se k odběru Z-Mod Printer Agent v katalogu, přihlaste se v OrcaSliceru stejným účtem Orca Cloud a zvolte **Plugins → Refresh → Activate**.
- **Ručně:** stáhněte `zmod_orca_any.py` z [nejnovějšího vydání](https://github.com/ghzserg/zmod_orca/releases/latest), otevřete **Plugins → Install plugin**, vyberte soubor a aktivujte plugin. Podle potřeby restartujte OrcaSlicer.

![Plugins](../images/orca-03_plugins_window.jpg)

## Nastavení připojení

Vyberte profil své tiskárny. Před zapnutím agentů klikněte na ikonu Wi-Fi vedle tiskárny a nastavte připojení:

| Parametr | Příklad |
|---|---|
| Host Type | `Octo/Klipper` |
| Printer Agent | `Moonraker` |
| Hostname | `192.168.1.100:7125` |
| Device UI URL | `http://192.168.1.100` |

Uložte uživatelský profil. Pokud tlačítko Wi-Fi není dostupné, dočasně vypněte agenty (viz níže). Pro každou tiskárnu zadejte její vlastní IP adresu.

## Zapnutí agenta

V hlavní nabídce otevřete **Preferences**.

![Preferences](../images/orca-01_preferences_menu.jpg)

V části **Developer → Experimental Features** zapněte **Use printer agents instead of print hosts**.

![Experimental Features](../images/orca-02_enable_printer_agents.jpg)

V nastavení profilu (Expert mode) vyberte **Printer Agent → Z-Mod (Moonraker)**, pokud nebyl přiřazen automaticky. Uložte profil a povolte požadovaný přístup k souborům, vláknům na pozadí a síti.

## Automatické nastavení G-code

1. Vyberte uložený uživatelský profil s nastavenou IP adresou. Tiskárna se Z-Modem musí být dostupná.
2. Otevřete **Plugins** a rozbalte **Z-Mod Printer Agent** pomocí trojúhelníku vlevo od názvu.
3. Klikněte na zelené tlačítko ▶ vpravo od **Configure Z-Mod G-code**.

![Configure Z-Mod G-code](../images/orca-06_configure_gcode.jpg)

4. Zkontrolujte navržené změny a potvrďte je.
5. Uložte profil tiskárny a znovu naslicujte model.

Plugin nastaví startovací G-code s výběrem mapy podložky podle teploty, koncový G-code, G-code před změnou vrstvy, hlavičku souboru, časosběr a odesílání 3MF. Změněná pole se po potvrzení nahradí. Postup opakujte pro každý používaný profil tiskárny.

## Tisk

Naslicujte model, klikněte na **Print plate** nebo **Send to printer**. Zkontrolujte IP adresu vybrané tiskárny, barvy a materiály. U AD5X a C5 / Pro zkontrolujte přiřazení filamentů. Při použití [Spoolmanu](Spoolman.md) a AFC pocházejí údaje o cívkách ze Z-Modu. Lze zvolit měření podložky, u C5 / Pro také Auto PA.

![Print plate](../images/orca-04_send_print_job.jpg)

## Ovládání tiskárny

Na kartě **Device** je dostupná kamera, teploty, průběh tisku, pohyb, osvětlení a podporované operace s filamentem. Ovládací prvky závisí na modelu tiskárny a sestavení OrcaSliceru.

![Device — C5 Pro](../images/orca-05_device_tab.jpg)

Snímky zobrazují starší verzi pluginu a C5 Pro; rozhraní se může lišit.

## Související změny OrcaSliceru

Následující vylepšení se očekávají v OrcaSliceru 2.6.0 a stabilní verze 2.5.3 je neobsahuje. Samotná aktualizace pluginu nestačí.

| PR | Funkce |
|---|---|
| [#18224](https://github.com/OrcaSlicer/OrcaSlicer/pull/18224) | Oprava dialogu přiřazení filamentů pro agenty s jedním logickým extruderem |
| [#18225](https://github.com/OrcaSlicer/OrcaSlicer/pull/18225) | Odesílání souborů do adresářů, např. `Models/PETG/Cube` |
| [#18247](https://github.com/OrcaSlicer/OrcaSlicer/pull/18247) | Spuštění tisku přes API Moonrakeru místo `SDCARD_PRINT_FILE` ve vestavěném agentu Moonraker (pro Z-Mod Printer Agent není potřeba) |
| [#18248](https://github.com/OrcaSlicer/OrcaSlicer/pull/18248) | Aktuální teplota komory u Creator 5 / Pro; skrytí Ext u Creator 5 / Pro a AD5X s IFS |
| [#18259](https://github.com/OrcaSlicer/OrcaSlicer/pull/18259) | Oprava výběru materiálu cívek, včetně trysek 0,25 mm |

## Hranice první vrstvy v 3MF

OrcaSlicer 2.6.0 exportuje úplné hranice první vrstvy včetně podpor, skirtu, brimu a čisticí věže do metadat 3MF ([#17719](https://github.com/OrcaSlicer/OrcaSlicer/pull/17719)). Z-Mod je využívá pro rychlý KAMP a čištění trysky. Tato funkce nevyžaduje Z-Mod Printer Agent ani úpravu hlavičky G-code; model stačí znovu naslicovat a odeslat 3MF. Pro běžný G-code zůstává [nastavení hlavičky](Setup.md#orca-file-header-gcode).

## Řešení problémů

- Zkontrolujte verzi OrcaSliceru, aktivaci pluginu, nastavení agentů a IP tiskárny.
- Pokud se agent nepřiřadí automaticky, znovu vyberte profil při dostupné tiskárně.
- Pro návrat k běžnému Moonraker Print Host vypněte experimentální agenty.
- [Nahlásit chybu](https://github.com/ghzserg/zmod_orca/issues): uveďte model tiskárny, verze OrcaSliceru, Z-Modu a pluginu a příslušné řádky logu `[zmod]` bez hesel a klíčů.
