# Creator 5 / Creator 5 Pro { #creator5 }

<a id="creator5-pro"></a>

!!! note
    Tento dokument je relevantní pro Creator 5 a Creator 5 Pro

## Důležité zvláštnosti

- Tiskárna vždy pracuje se **4 barvami** (T0, T1, T2, T3). Všechny čtyři sloty jsou dostupné v menu výběru.
- Pro zapnutí kamery použijte `CAMERA_ON VIDEO=video67`.
- Možný pád Klipperu. Řešení: `Profil procesu` -> `Ostatní` -> `Výstup G-code` -> zrušte zaškrtnutí `Vyloučení objektů`.
- Místo makra `CLOSE_DIALOGS` (pomalé zavírání) vždy používejte `FAST_CLOSE_DIALOGS` (rychlé zavírání).
- Makro `NEW_SAVE_CONFIG` nefunguje.
- Klipper 14 není podporován; pomoc s vývojem je vítána.
- U Creator 5 / Creator 5 Pro je Z-offset s nativní obrazovkou i v režimu bez nativní obrazovky stejný – oba jsou plně synchronizované. Pokud je nativní obrazovka vypnutá, můžete Z-offset měnit během tisku přes GuppyScreen, HelixScreen, Fluidd nebo Mainsail – uloží se.
- Při kapacitě eMMC nejméně 10 GB lze [rozšířit oddíl userdata](System.md#expand_emmc) pomocí `EXPAND_EMMC`.

---

## Jak připravit soubor v Orca

- [Odesílejte soubory k tisku přes Octo/Klipper.](/cs/Recommendations/#odeslání-souborů-k-tisku-prostřednictvím-octoklipper)
- [Profily pro Orca Slicer](https://github.com/ghzserg/zmod_preprocess/tree/main/profiles/)
- [Z-Mod Printer Agent — automatické nastavení G-code](OrcaSlicer.md#automatické-nastavení-g-code)
- [Důrazně doporučujeme zapnout preprocesor](/cs/Global/#force_md5)

### Předehřev komory (M191) { #chamber_preheat }

Při vypnuté nativní obrazovce příkaz `M191 S60 R40` ohřívá komoru na 60 °C, ale pokračuje ve vykonávání G-code již při 40 °C.

`S` je cílová teplota, `R` minimální teplota pro čekání (0 až S). Bez `R` se čeká do S−3 °C (nejméně 0). `R0` vypne čekání.

V OrcaSliceru vložte před `START_PRINT`:

```gcode
M191 S{chamber_temperature[initial_extruder]} R{chamber_minimal_temperature[initial_extruder]}
```

---
## COLOR
## Jak používat menu pro výběr barvy a typu filamentu

<img width="794" height="900" alt="image" src="../../images/e5a72e1c-5274-449d-8a47-1d3f5b649550.png" />

<img width="554" height="502" alt="{7A4A77A2-1F88-4110-9502-24FA941B9A67}" src="../../images/fd77a89c-08d6-4da5-8eac-3017ca563657.png" />

Vyberte cívku, se kterou chcete pracovat (například cívka 2):

<img width="559" height="466" alt="{355F6AEF-00B2-4EFE-841E-23516CAC64FA}" src="../../images/81084141-88b8-4d65-b583-495796f0d4fa.png" />

Můžete provést pět akcí:

- Změnit barvu cívky.
- Změnit typ plastu (PLA, PETG, ABS, ...).
- Nasadit tento extruder na vozík.
- Načíst nový filament do extruderu.
- Sundat tento extruder z vozíku.

**Jak změnit barvu:**

Klikněte na „Změnit barvu“. Vyberte barvu ze seznamu. Tak barvu nejlépe rozpozná tiskárna i nativní obrazovka.

<img width="844" height="431" alt="{A27DB9D5-1C03-43D0-AF0D-5D2E16E6FFE4}" src="../../images/d9a0ab97-3f78-4b51-b1a4-c4c2c4dc2b68.png" />

Po výběru se vrátíte zpět a barva cívky v seznamu se změní.

Pokud se barva nezměnila: zavřete okno křížkem a spusťte makro `COLOR` znovu. Někdy se obrazovka nestihne aktualizovat.

**Jak změnit typ:**
Klikněte na „Změnit typ“. Vyberte typ ze seznamu. Typy lze upravit pro režim bez nativní obrazovky.

<img width="848" height="511" alt="{95B6566B-4FC0-4811-BC6A-E65B79E3DED7}" src="../../images/f4359f48-c998-4e52-a119-e088b38f0a26.png" />

Pokud se typ nezměnil: zavřete okno křížkem a spusťte makro `COLOR` znovu. Někdy se obrazovka nestihne aktualizovat.

**Tip:** Pokud pro několik cívek zadáte stejnou barvu a typ, tiskárna automaticky přepne na další cívku, když první dojde. Tomu se říká „režim nekonečné cívky“.

---

## PRINT
## Menu tisku

Toto okno se otevře samo, když začnete tisknout, pokud je nastaven parametr `SAVE_ZMOD_DATA SILENT=0` (výchozí).

Alternativa: s parametrem [ORCA_FF](/cs/Global/#orca_ff) se cívky pro barvy vybírají přímo v OrcaSliceru nebo Flash Studiu při odeslání k tisku.

Pro výběr cívek v původním OrcaSliceru lze také použít [Z-Mod Printer Agent](OrcaSlicer.md).

<img width="851" height="582" alt="{8C3C174F-A553-405C-8228-7BC8EB293094}" src="../../images/d8089f7d-fcf5-4a47-b664-a27db8b7e9d8.png" />

**Co se zde zobrazuje:**

- V levém sloupci jsou čísla nástrojů a barvy ze souboru předané ze sliceru.
- V pravém sloupci jsou čísla cívek a barvy načtené/použité na tiskárně.
- `Cube.gcode` – to je název souboru, který se tiskne.
- `1: PETG ->` – to je první barva ze souboru (oranžový PETG). Tiskne se filamentem z cívky 3 (oranžový PETG).
- `2: PLA ->` – to je druhá barva (šedý PLA). Tiskne se filamentem z cívky 4 (modrý PLA), protože v tiskárně není žádný jiný PLA.
- `3: PETG ->` – třetí barva (černý PETG), tiskne se z cívky 3 (oranžový PETG), protože v tiskárně není žádný jiný PETG.
- `4: PETG-CF ->` – čtvrtá barva (modrý PETG-CF), tiskne se z cívky 1 (černý PETG-CF), protože v tiskárně není žádný jiný PETG-CF.

Pokud obrázek vypadá takto:

<img width="837" height="571" alt="{013853B5-7E63-4AA0-9C1E-2243920F9FAD}" src="../../images/a1bdc9e5-314d-4e69-9a73-5010faf4b233.png" />

znamená to, že máte vypnutou volbu automatického přiřazení barev a/nebo skenování souborů. Můžete kliknout na tlačítko `AUTO_SELECT_COLORS` nebo ji zapnout v globálních parametrech:
```
SAVE_ZMOD_DATA SCAN_FILE_COLORS=1 AUTO_ASSIGN_COLORS=1
```

[Důrazně doporučujeme zapnout preprocesor](/cs/Global/#force_md5)

---

### Vytvoření sítě podložky a AUTO PA

V menu tisku jsou dvě důležitá tlačítka:

**Leveling (síť podložky):**

- `Snímat síť podložky` — před tiskem se automaticky změří síť podložky.
- `Nesnímat síť podložky` — použije se dříve uložená síť.

**Auto PA (automatické určení Pressure Advance):**

- Pokud je tlačítko `Auto PA` aktivní (zelené), tiskárna **před začátkem tisku** automaticky určí optimální hodnotu Pressure Advance pro každý použitý extruder.
- Proces trvá několik minut, ale výrazně zlepšuje kvalitu rohů a tenkých prvků.
- **Ve výchozím nastavení je naměřená hodnota PA omezena na 0.04, proto má smysl používat Auto PA pouze pro PLA. Pro ostatní materiály doporučujeme Auto PA vypnout a použít hodnoty PA ze sliceru.**
- Pokud je `Auto PA` vypnuté, použijí se hodnoty PA ze sliceru.

Volby Auto PA najdete v [nastavení `zmod_color`](#zmod_color).

**Profouknutí všech extruderů bez Auto PA.** Ve výchozím stavu se při startu tisku profoukne pouze první extruder. Aby se profoukly všechny použité extrudery, zapněte globální parametr [PURGE_ALL_EXTRUDERS](/cs/Global/#purge_all_extruders): `SAVE_ZMOD_DATA PURGE_ALL_EXTRUDERS=1`

---

## Jemné ladění

Nefunguje s tovární obrazovkou, proto je nejprve třeba [vypnout nativní obrazovku tiskárny](/cs/System/#display_off) pomocí makra `DISPLAY_OFF`.

**Jak najít tato nastavení:**

1. Klikněte na kartu „Konfigurace“.
2. Najděte a otevřete složku `mod_data`.
3. V této složce najděte a otevřete soubor `filament.json`.

<img width="480" height="826" alt="{F5EAE8D4-1A9F-4E6C-99A1-B609A331E82D}" src="../../images/4b7b5f91-b3ff-4c75-824d-4ec06e2ac6de.png" />

V tomto souboru je pro každý typ plastu (PLA, ABS, PETG atd.) seznam čísel. Zde je jejich význam:

| Parametr | Výchozí | Popis |
|---|---|---|
| `temp` | 220 | Teplota, na kterou se tryska zahřeje pro výměnu filamentu. Hodnota závisí na typu materiálu. |
| `temp_manual` | 250 | Teplota proplachu v ručním režimu (při načítání přes menu). |
| `temp_wait` | 120 | Teplota nečinnosti — na tuto teplotu tryska vychladne po proplachu. |
| `filament_drop_length` | 50 | **Délka odpadu.** Kolik milimetrů plastu tiskárna vytlačí do odpadního koše před začátkem tisku; `0` vypne přejezd k odpadnímu koši. |
| `filament_full_length` | 600 | **Délka trubice.** Maximální délka filamentu spotřebovaná po sepnutí senzoru konce filamentu. |
| `filament_tube_length` | 295 | Délka načtení filamentu při vložení nové cívky. |

V režimu bez nativní obrazovky se tiskárna při automatické výměně filamentu snaží zahájit výměnu během posledních 50 mm této délky při tisku řídké výplně. Při 600 mm je to možné od 550 mm. Pokud vhodná výplň chybí nebo je její typ neznámý, použije se celá nastavená délka. Ruční režim (`Manual`) se nemění.

**Výchozí teploty pro různé materiály:**

| Materiál | `temp` | `temp_manual` | `temp_wait` |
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

### Rozšířené parametry

| Parametr | Výchozí | Popis |
|---|---|---|
| `trash_x` | 275.0 | Souřadnice X odpadního koše. |
| `trash_y` | 254.0 | Souřadnice Y odpadního koše. |
| `trash_z` | 10.0 | Souřadnice Z odpadního koše. |
| `wiper_x` | 266.50 | Souřadnice X místa pro čištění trysky (gumová stěrka). |
| `wiper_y` | 13.80 | Souřadnice Y místa pro čištění trysky. |
| `wiper_z` | 1.0 | Souřadnice Z místa pro čištění trysky. |
| `fan_speed` | 255.0 | Rychlost ventilátoru (od 0 do 255) při chlazení trysky po proplachu. |

> **Pozor!** Změna parametrů v rozšířené sekci může vést k nesprávnému fungování tiskárny, ucpání filamentu nebo poškození. Měňte je pouze tehdy, pokud plně rozumíte tomu, za co každý parametr odpovídá a jaké mohou být následky.

---

## Globální parametry

Zda se při začátku tisku zobrazí okno výběru barvy, určuje globální parametr
**SILENT**:
- `0` — zobrazit okno (výchozí)
- `1` — nezobrazovat okno, použít dříve nastavené barvy
- `2` — nezobrazovat okno, při selhání automatického přiřazení zobrazit menu výběru
```
SAVE_ZMOD_DATA SILENT=1
```

---

Chcete-li zapnout skenování G-code souborů na přítomnost informací o nástrojích, barvách a materiálech, použijte parametr
**SCAN_FILE_COLORS**.
```
SAVE_ZMOD_DATA SCAN_FILE_COLORS=1
```
Možné hodnoty:
- `0` — parametr vypnout
- `1` — plné skenování G-code souboru
- `2` — kontrolovat pouze data připravená skriptem sliceru, bez skenování celého souboru
**!Pokud je skenování souborů vypnuté**, tiskárna neví, kolik extruderů se používá, a proto **bude Auto PA spuštěno pro všechny cívky**

!!! note
    U souborů 3MF se automatické přiřazení a skenování zapínají automaticky

---

Chcete-li zapnout **automatické přiřazení barev** z G-code souboru k fyzickým cívkám, použijte parametr
**AUTO_ASSIGN_COLORS**. Aby tato funkce fungovala, musí být zapnuto skenování souborů.
```
SAVE_ZMOD_DATA AUTO_ASSIGN_COLORS=30
```
Můžete nastavit vlastní hodnoty pro přerušení tisku v tichém režimu sečtením následujících čísel:
- `1` — tisk pokračuje, i když automatické přiřazení barev selhalo
- `2` — alespoň jeden materiál neodpovídá (například v G-code je uveden ABS, ale máte načtený pouze PLA)
- `4` — alespoň jedna barva vůbec neodpovídá (obvykle proto, že je vypnuté skenování souborů)
- `8` — alespoň jedna barva odpovídá špatně
- `16` — stejná fyzická cívka byla přiřazena více než jednomu indexu nástroje v souboru
Například použití hodnoty `30` povede ke zrušení tisku v tichém režimu, pokud nastanou jakékoli problémy s automatickým přiřazením, a `AUTO_ASSIGN_COLORS=6` (2+4) zruší tisk, pokud alespoň jeden materiál neodpovídá + alespoň jedna barva neodpovídá vůbec.

!!! note
    U souborů 3MF se automatické přiřazení a skenování zapínají automaticky

---

Chcete-li automaticky vypnout ohřev nepoužívaných hotendů při vícebarevném tisku, použijte parametr **unused_extruders_off_time**. Nastavuje dobu čekání (v minutách), po které bude ohřev nečinného hotendu vypnut, aby se zabránilo degradaci filamentu a zbytečné spotřebě energie.

```
SAVE_ZMOD_DATA unused_extruders_off_time=5
```

Podrobnosti: [UNUSED_EXTRUDERS_OFF_TIME](/cs/Global/#unused_extruders_off_time).

Můžete nastavit následující hodnoty (v minutách):
* `0` — funkce vypnuta (ohřev hotendů se během nečinnosti nevypíná)
* `5`, `10`, `20`, `40`, `60` — doba, po které bude vypnut ohřev nepoužívaného hotendu

**Důležité:** Pro správnou funkci této volby musí být ve sliceru zapnuta funkce **Ooze prevention** (Prevence vytékání plastu) (`Nastavení tisku` > `Multimateriál` > `Ooze prevention`). Bez ní tiskárna nedokáže správně zpracovat teplotní režimy nečinných hotendů během výměny filamentu.

<img width="375" height="143" alt="{2CA02C09-7658-478E-A2A3-F7A9E9A077F2}" src="../../images/6340a479-62a8-4476-93f1-c4054a279618.png" />

Při vypnuté originální obrazovce určuje [`RESTORE_T_ACCEL`](Global.md#restore_t_accel), zda se po výměně filamentu obnoví zrychlení a SCV.

---

### Z-Mod Klipper C5

Verzi Klipperu na hostiteli přepnete pomocí [KLIPPER_C5](Global.md#klipper_c5). Hodnota `1` vybere Z-Mod Klipper C5 (výchozí), hodnota `0` původní Klipper. Firmware MCU není nutné měnit.

```gcode
SAVE_ZMOD_DATA KLIPPER_C5=1
```

Restartujte tiskárnu.

---

## Nastavení `zmod_color`: výměna extruderů, Auto PA a typy filamentu { #zmod_color }

Tato nastavení platí pouze při **vypnuté originální obrazovce** (`DISPLAY_OFF`).

Ve Fluidd otevřete `mod_data/user.cfg` a přidejte požadované volby do jedné sekce `[zmod_color]`. Restartujte Klipper. Soubor se při aktualizaci Z-Mod zachová.

| Parametr | Výchozí hodnota | Účel |
| --- | --- | --- |
| `pa_min` | `0.010` | Dolní mez Auto PA, nejméně 0.01. |
| `pa_max` | `0.040` | Horní mez Auto PA, 0.02–0.100 a nejméně `pa_min`. |
| `pa_count` | `3` | Počet průchodů Auto PA, od 1 do 10. |
| `orca_lanes` | `True` | Zveřejnit barvu a typ filamentu v Moonrakeru pro OrcaSlicer. Vyžaduje vypnutou originální obrazovku. Pokud barvy spravuje HelixScreen, zveřejnění se přeskočí. Synchronizace vyžaduje agenta `Moonraker`. |
| `filament_TYPE` | podle typu | Teplota proplachu pro typ `TYPE` ve °C. Při zavádění je o 30 °C vyšší, v pohotovostním režimu o 100 °C nižší. |
| `hide_filament_types` | prázdné | Čárkami oddělené typy filamentu skryté v nabídce výběru. |
| `retry` | `5` | Počet pokusů o uchopení extruderu nebo jeho zaparkování do doku (parkovací pozice). |
| `t_accel` | `8000` | Zrychlení vozíku při uchopení a parkování extruderu, mm/s². |
| `t_end_accel` | `20000` | Zrychlení vozíku po uchopení nebo zaparkování extruderu, mm/s². |
| `t_travel_speed` | `500` | Rychlost rychlého příjezdu vozíku k doku, mm/s. |
| `t_dock_speed` | `90` | Rychlost zasunutí vozíku do doku, mm/s. |
| `t_undock_speed` | `80` | Rychlost výjezdu vozíku z doku, mm/s. |
| `t_grab_exit_speed` | `25` | Pomalý výjezd po `MOTOR_GRAB2`, mm/s. |
| `t_return_speed` | `500` | Návrat po XY po výměně nástroje s vypnutou originální obrazovkou, mm/s. |
| `plate_z` | `0.061` | Korekce Z pro tloušťku desky, mm. |

V OrcaSliceru je tlačítko „Synchronizovat filament“ dostupné při připojení přes [Octo/Klipper](/cs/Recommendations/#odeslání-souborů-k-tisku-prostřednictvím-octoklipper) s agentem `Moonraker`.

Krok Auto PA je 0.005. Pro přidání nebo skrytí typů filamentu vypněte originální obrazovku. Ukázka přidává typ `NEWTYPE`.

```ini
[zmod_color]
filament_NEWTYPE: 300
hide_filament_types: PLA-CF,PETG-CF,SILK
```

---

## Panel AFC

Sloty IFS (AD5X) a tiskové hlavy (Creator 5 Pro) se ve Fluidd a Mainsail zobrazují jako standardní panel AFC. Funguje s nativní obrazovkou i bez ní.

<img width="875" height="327" alt="AFC" src="../../images/fd2e6473-9a05-4f93-b47b-211243470e4a.png" />

### Zapnutí

`SAVE_ZMOD_DATA AFC=1`, poté restartujte Klipper. Vypnutí: `SAVE_ZMOD_DATA AFC=0`.

### Možnosti

- Barva, typ a přítomnost filamentu v každém slotu.
- Změna barvy a typu, zavádění a vysouvání přímo z panelu.
- Okno výběru lane před tiskem ve Fluidd (1.37.3+) a Mainsail: přiřazení nástrojů souboru ke slotům se předává spolu s příkazem k tisku, okno výběru barvy se potom nezobrazí. Mapu lze měnit i během tisku.
- Ve výchozím nastavení se přiřazení zachovává mezi tisky. Pro resetování po dokončení nebo zrušení tisku nastavte `SAVE_ZMOD_DATA AFC_RESET=1`. Při chybě tisku a restartu Klipperu se přiřazení vždy zachová. Viz [AFC_RESET](/cs/Global/#afc_reset).
- Okno AFC má přepínače „Bed mesh“ a „Auto PA“ (pouze Creator 5 Pro). Mění globální nastavení okamžitě, ještě před stisknutím „Tisk“.
- Tisk přes protokol FlashForge (OrcaSlicer, Flash Studio) používá přiřazení ze sliceru a startuje hned, s obvyklou přípravou (KAMP, kontrola MD5).
- Tisk bez přiřazení (OrcaSlicer přes Moonraker, GuppyScreen, KlipperScreen, makra) zobrazí okno výběru barvy nebo provede automatické přiřazení, podle nastavení, stejně jako bez AFC.
- Tlačítko nekonečné cívky hlásí, že náhrada se vybírá podle typu a barvy filamentu.

Přiřazení cívek a evidence spotřeby: [Spoolman](/cs/Spoolman/#spoolman-a-afc).

### Plugin zmod_afclite

Plugin zmod_afclite byl odstraněn a nahrazen vestavěnou podporou AFC. Při aktualizaci:

- pokud byl plugin zapnutý, vypne se a AFC se zapne automaticky;
- plugin se odstraní z konfigurací Moonrakeru a jeho adresář se smaže.

### Poděkování

Děkujeme [DIEHARDave](https://github.com/DIEHARDave) za plugin [zmod_afclite](https://github.com/DIEHARDave/zmod_afclite), který ukázal cestu a řešení.

---

## Sušička VDS (plugin vds_sync) { #vds }

Externí plugin [vds_sync](https://github.com/EdenNelson/vds-sync/blob/main/Readme.md) připojuje sušičku FlashForge VDS ke Klipperu. Nastaví materiál každé komory sušičky na původním displeji podle filamentu v hlavách, které jsou z této komory napájeny, a displej nabídne doporučenou teplotu a čas sušení. Sušení se spouští na displeji jako obvykle nebo příkazem `VDS_START`; nastavení materiálu ho nikdy nespustí.

### Zapnutí

1. Spusťte `PLUGINS` a zapněte `vds_sync`.
2. Spusťte `VDS_MAP` a u každé hlavy vyberte komoru, ve které je její cívka (A, B nebo žádná). V komoře mohou být nejvýše 2 cívky.
3. Jednou vyberte materiál na displeji sušičky (tím vznikne `device_config.conf`).

### Příkazy

- `VDS_SYNC` — nastavit materiál komor hned.
- `VDS_AUTO_SYNC ENABLE=1` — nastavovat materiál automaticky po zavedení nebo vysunutí filamentu a po změně materiálu (také tlačítko v okně `VDS_MAP`).
- `VDS_STATUS`, `VDS_START`, `VDS_STOP`, `VDS_DEHUMIDIFY` — stav a ovládání sušičky z Fluidd a Mainsail. Stav pro Home Assistant: `printer.vds_sync`.

### Funkce

- Funguje s původním displejem i bez něj. S původním displejem je port sušičky sdílený: při každé výměně dat se program původního displeje pozastaví, obvykle na méně než 1 s (nejvýše asi 1,5 s). Během tisku a 60 s po obsazení tiskárny plugin port nepoužívá.
- Pokud jsou v komoře různé filamenty, zvolí se materiál s nejnižší teplotou sušení. Teplota a čas pocházejí z tabulky původního displeje.
- Bez původního displeje se zapisuje jen `device_config.conf`; displej si ho načte při příštím spuštění.
- Testováno na Creator 5 Pro s firmwarem 2.0.2. Creator 5 a firmware 1.9.9 a 2.0.0 by měly fungovat, ale testovány nebyly.

Více: [popis pluginu](https://github.com/EdenNelson/vds-sync/blob/main/Readme.md).

---

## Přidání vlastních barev

Aby tato nastavení fungovala, je třeba vypnout nativní obrazovku tiskárny pomocí makra `DISPLAY_OFF`.

Pro přidání nebo přejmenování barvy otevřete `mod_data/color/cs.json` (místo `cs` použijte svůj jazyk) a přidejte novou barvu nebo přejmenujte existující.

Aby se název barvy zobrazoval na tlačítkách, musí začínat podtržítkem `_`.

**Důležité:** Prvních 24 barev (indexy 0–23) musí zachovat původní HEX kódy a pořadí podle příkladu níže. Jejich názvy můžete měnit, nové barvy však přidávejte pouze na konec seznamu. U C5/C5 Pro se barva filamentu ukládá podle indexu v paletě. Pokud jste již pořadí barev změnili, obnovte je a znovu vyberte barvy filamentu pro všechny extrudery.

Původní firmware podporuje pouze prvních 24 barev. Při spuštění se zapnutou nativní obrazovkou budou přiřazené dodatečné barvy nahrazeny výchozí černou (`161616`, index 23).

**Příklad:**
```json
{
   "ffffff": "bílá",
   "fef043": "jasně žlutá",
   "dcf478": "světle zelená",
   "0acc38": "zelená",
   "067749": "tmavě zelená",
   "0c6283": "modrozelená",
   "0de2a0": "tyrkysová",
   "75d9f3": "světle modrá",
   "45a8f9": "modrá",
   "2750e0": "tmavě modrá",
   "46328e": "fialová",
   "a03cf7": "jasně fialová",
   "f330f9": "purpurová",
   "d4b0dc": "lila",
   "f95d73": "růžová",
   "f72224": "červená",
   "7c4b00": "hnědá",
   "f98d33": "oranžová",
   "fdebd5": "béžová",
   "d3c4a3": "světle hnědá",
   "af7836": "terakotová",
   "898989": "šedá",
   "bcbcbc": "světle šedá",
   "161616": "černá",
   "fffff1": "_průhledná"
}
```

Nápis `_průhledná` se zobrazí na tlačítkách.

---

## Kalibrace parkovacích poloh extruderů

> Funguje pouze **bez nativní obrazovky** (režim `display_off`), v klidovém stavu.

`CALIBRATE_DOCK` určuje souřadnice X a Y držáku vybraného extruderu. Makro použijte, pokud má tiskárna potíže s nasazením nebo zaparkováním extruderu, například po opravě mechanismu výměny nástrojů. Nejde o kalibraci posunů trysek (`CALIBRATE_EXTRUDERS`).

**Jak spustit:**

1. Spusťte podložku dolů, uvolněte prostor pro pohyb vozíku, vypněte ohřev všech trysek a nechte je vychladnout pod 50 °C. Vozík musí být prázdný a všechny čtyři extrudery zaparkované.
2. Spusťte `CALIBRATE_DOCK` z nabídky kalibrací nebo konzole Fluidd/Mainsail. Vyberte T0, T1, T2 nebo T3.
3. Po vypnutí motorů ručně přisuňte vozík až na doraz k vybranému extruderu, bez použití nadměrné síly.
4. Dejte ruce pryč z tiskárny a stiskněte Start. Během automatického měření se vozíku nedotýkejte.
5. Tiskárna nasadí extruder, změří jeho polohu v osách X a Y, vrátí jej do držáku a automaticky uloží souřadnice. V dialogu s výsledkem se zobrazí původní a nové hodnoty a jejich rozdíl v milimetrech.
6. Stiskněte Close (Zavřít) nebo Next (Další) a vyberte jiný extruder.

Před zahájením automatického měření lze postup zrušit tlačítkem Cancel (Zrušit). Pokud vozík zůstane u držáku, nespouštějte tisk, dokud se neujistíte, že jsou všechny nástroje zaparkované a vozík je prázdný.

Parametrem `T` (0–3) lze vybrat extruder přímo; ruční nastavení polohy a potvrzení jsou stále nutné:

```
CALIBRATE_DOCK T=0
```

Automatická část trvá přibližně 30 sekund na extruder. Není nutné kalibrovat všechny čtyři postupně.

---

## Kalibrace extruderů

> Funguje pouze **bez nativní obrazovky** (režim `display_off`).

Díky kalibraci extruderů tiskárna zná přesnou vzájemnou polohu všech čtyř trysek. To je nezbytné pro kvalitní vícebarevný tisk.

**Kdy je třeba kalibrovat:**
- Po výměně nebo opravě extruderu.
- Pokud si všimnete, že se barvy na modelu neshodují (posun v X, Y nebo Z).

**Jak spustit:**

1. **Sejměte tiskovou desku** z podložky!
2. Spusťte makro `CALIBRATE_EXTRUDERS` z menu nebo zadejte do konzole:
   ```
   CALIBRATE_EXTRUDERS
   ```
3. Zobrazí se potvrzovací okno. Klikněte na `OK`.

**Co se stane:**

- Tiskárna provede najetí do výchozí polohy (G28).
- Zahřeje podložku na 65 °C.
- Postupně nasadí vybrané extrudery (ve výchozím nastavení všechny čtyři).
- Pro každý extruder: zahřeje trysku, provede proplach, očistí ji o gumovou stěrku a poté pomocí senzorů určí přesné souřadnice X, Y a Z.
- Výsledky se automaticky zapíší do souboru `rw/extruder.json`.
- Na konci tiskárna vypíše do konzole nalezené posuny pro každý extruder.

**Výběrová kalibrace:**

Parametry `T0`, `T1`, `T2`, `T3` umožňují vybrat extrudery: `1` — kalibrovat (výchozí), `0` — přeskočit. Měřicí stanice TS se kalibruje vždy. Pokud se soubor `extruder.json` úspěšně načte, původní posuny přeskočených extruderů zůstanou zachovány.

Pouze T2:

```
CALIBRATE_EXTRUDERS T0=0 T1=0 T3=0
```

Pouze T0 a T3:

```
CALIBRATE_EXTRUDERS T1=0 T2=0
```

**Další parametry** (pro pokročilé):

| Parametr | Výchozí | Popis |
|---|---|---|
| `BED_TEMP` | 65.0 | Teplota podložky při kalibraci |
| `SEARCH` | 14.0 | Poloměr hledání senzoru (mm) |
| `HOVER` | 0.6 | Výška nad měřeným bodem |
| `SAFE_Z` | 10.0 | Bezpečná výška Z |

**Příklad s parametry:**

```
CALIBRATE_EXTRUDERS BED_TEMP=70 SEARCH=12
```

> **Pozor!** Nepřerušujte kalibraci. Proces trvá několik minut.

---

## Kalibrace VFA

> Funguje pouze **bez nativní obrazovky** (režim `display_off`).

Kalibrace VFA (Vertical Fine Artifacts) umožňuje omezit vertikální artefakty na povrchu tisku způsobené rezonancemi krokových motorů.

**Jak spustit:**

Zadejte do konzole:
```
CALIBRATE_VFA T=0
```

Kde `T=0` je číslo extruderu (0–3), který bude během kalibrace použit.

V aktuální verzi Z-Mod s podporou alternativní kalibrace lze algoritmus výslovně zvolit:

- `CALIBRATE_VFA T=0 ALTERNATIVE=0` — standardní (doporučeno).
- `CALIBRATE_VFA T=0 ALTERNATIVE=1` — algoritmus z OpenCreator.

Obě varianty po úspěšné kalibraci a vytvoření grafů automaticky uloží výsledky pomocí `SAVE_CONFIG`. Ruční uložení není nutné. Bez parametru `ALTERNATIVE` se použije nastavení konfigurace (ve výchozím stavu standardní algoritmus).

**Co se stane:**

- Tiskárna nasadí zadaný extruder.
- Vynuluje všechny G-code posuny.
- Přesune hlavu do středu podložky (X130 Y130).
- Spustí vybraný algoritmus VFA (v nativním Klipperu bez podpory Z-Mod tovární kalibraci).
- Odloží extruder zpět.
- Při použití Klipperu ze Z-Mod vytvoří grafy, uloží konfiguraci (`SAVE_CONFIG`) a restartuje Klipper.

> **Tip:** Kalibraci VFA doporučujeme provést, když se na povrchu tisku objeví viditelné vertikální pruhy.

[Výzkum VFA: srovnání standardního algoritmu a algoritmu z OpenCreator, výsledky a doporučení](vfa.md).

### Dočasné vypnutí kompenzace VFA { #vfa_settings }

`DISABLE_VFA_SETTINGS` — vypne kompenzaci VFA.

`ENABLE_VFA_SETTINGS` — obnoví předchozí koeficienty.

Příkazy jsou dostupné v Klipperu ze Z-Mod mimo tisk a pauzu. Konfigurace ani Input Shaper se nemění. Po restartu Klipperu je kompenzace opět zapnutá. Před kalibrací VFA kompenzaci zapněte; `VFA_GRAPH` lze spustit i při vypnuté kompenzaci.

### Diagnostika VFA (`VFA_GRAPH`) { #vfa_graph }

Příkaz `VFA_GRAPH` ověřuje účinnost kalibrace VFA měřením vibrací s kompenzací a bez ní. Nastavení kalibrace se nemění.

Vyžaduje Klipper ze Z-Mod s podporou `VFA_GRAPH`. Před spuštěním uvolněte tiskovou podložku. Test nelze spustit během tisku ani při pozastavení.

Ve Fluidd klikněte v sekci kalibrací na **VFA_GRAPH** nebo zadejte do konzole:

```gcode
VFA_GRAPH
```

Ve výchozím nastavení test používá nástroj T0, oba motory X a Y, oba směry a rychlosti od 20 do 320 mm/s v krocích po 10 mm/s.

Volitelné parametry:

- `T=0` — číslo nástroje (0–3).
- `AXIS=XY` — oba motory; `X` nebo `Y` — jeden motor.
- `MIN_SPEED=20`, `MAX_SPEED=320`, `STEP=10` — rozsah a krok rychlosti. Maximální povolená rychlost je 400 mm/s, nejvýše však aktuální limit tiskárny.
- `REPEAT=1` — počet opakování (1–10). Pro spolehlivější porovnání použijte `REPEAT=3`.
- `ADAPTIVE=1` — adaptivní délka pohybu; `ADAPTIVE=0` — celá úhlopříčka.

Příklad rozšířeného testu:

```gcode
VFA_GRAPH MAX_SPEED=400
```

Výsledky najdete v **Konfigurace → mod_data/vfa/RRRRMMDD_HHMM**. Pro každý motor se ukládají grafy zrychlení a odhadované výchylky snímače, soubory CSV s měřením a společný souhrn `summary.json`.

Červené křivky zobrazují vibrace bez kompenzace, zelené s kompenzací. Nižší amplitudy jsou lepší. Podélné vibrace probíhají ve směru pohybu tiskové hlavy, příčné kolmo k němu. Celkové vyhodnocení vychází z mediánu amplitud příčné výchylky do 400 Hz.

Oranžová oblast označuje frekvence nad 400 Hz, při kterých může snímač amplitudy podhodnocovat. Limit měření je 720 Hz, nejvýše však 45 % skutečné vzorkovací frekvence. Konzole a grafy uvádějí rychlosti s výrazným nárůstem příčných vibrací (alespoň 20 % a 0,05 µm, do 400 Hz). V grafech výchylky jsou tyto body označeny křížky. Jde o prahové hodnoty pro výběr problémových bodů, nikoli přesnost snímače.

[Podrobná dokumentace diagnostiky VFA](https://github.com/ghzserg/zmod_klipper_c5/blob/main/docs/VFA_GRAPH.md)

---

## Makro `T_INFO`

Makro `T_INFO` zobrazuje aktuální stav všech extruderů a senzorů tiskárny.

**Jak spustit:**
```
T_INFO
```

**Co se vypíše do konzole:**

```
// T0: home
// T1: HEAD
// T2: home
// T3: home
// Door: Close
// Top: Close
// Offset: X=0.000 Y=0.000 Z=0.061 (0.000)
```

**Jak to číst:**

- `home` — extruder je na svém místě (v doku neboli parkovací kapse).
- `HEAD` — extruder je nasazen na tiskové hlavě.
- `?` — neurčitý stav (senzory nezareagovaly).
- `ERROR (both)` — chyba: extruder je současně hlášen jako zaparkovaný i na hlavě (senzory nejsou synchronní).
- `Door` — stav předních dvířek (`Close` / `Open`).
- `Top` — stav horního krytu (`Close` / `Open`).
- `Offset` — aktuální G-code posuny podél os X, Y, Z.

---

## Režimy ventilace

Creator 5 Pro je vybaven systémem ventilace komory s několika ventilátory. Správné řízení ventilace je kriticky důležité pro kvalitu tisku různých materiálů.

**Vnější ventilace (PLA, TPU):**

Makro `AIR_CIRCULATION_EXTERNAL` zapíná odsávání z komory a přívod čerstvého vzduchu. Je potřeba pro PLA a TPU, aby plast rychle chladl a nezměkl teplem komory.
```
AIR_CIRCULATION_EXTERNAL
```
| Ventilátor | Rychlost |
|---|---|
| `chamber_fan` (odsávání) | 0.5 |
| `chamber_cool_fan` (chlazení) | 0.7 |
| `chamber_heat_fan` (ohřev) | 0.0 |
| `chamber_loop_fan` (cirkulace) | 0.0 |

**Vnitřní cirkulace (ABS, ASA):**

Makro `AIR_CIRCULATION_INTERNAL` zapíná vnitřní cirkulaci a ohřev komory. Je potřeba pro ABS a ASA, aby se zabránilo delaminaci a kroucení vlivem teplotních rozdílů.
```
AIR_CIRCULATION_INTERNAL
```
| Ventilátor | Rychlost |
|---|---|
| `chamber_fan` (odsávání) | 0.0 |
| `chamber_cool_fan` (chlazení) | 0.0 |
| `chamber_heat_fan` (ohřev) | 0.9 |
| `chamber_loop_fan` (cirkulace) | 0.3 |

**Zastavení ventilace:**
Makro `AIR_CIRCULATION_STOP` zcela vypne všechny ventilátory komory.
```
AIR_CIRCULATION_STOP
```

### Kam přidat makra ventilace

> **Doporučení:** Nejlepší je přidat volání maker ventilace do **kódu filamentu** ve sliceru. Tím se zajistí automatické přepnutí režimu při změně materiálu.

**V OrcaSliceru:**

1. Otevřete nastavení filamentu.
2. Přejděte na kartu „Nastavení filamentu“.
3. Do pole **Počáteční G-code filamentu** přidejte potřebné makro:
   - Pro PLA: `AIR_CIRCULATION_EXTERNAL`
   - Pro ABS: `AIR_CIRCULATION_INTERNAL`
   - Pro TPU: `AIR_CIRCULATION_EXTERNAL`

**Příklad pro PLA:**
```
; Filament start gcode
AIR_CIRCULATION_EXTERNAL
```

**Příklad pro ABS:**
```
; Filament start gcode
AIR_CIRCULATION_INTERNAL
```

Takto se při vícebarevném tisku s různými materiály ventilace automaticky přepne do potřebného režimu pro každý extruder.

---

## Zrychlení tisku

Pro vypnutí zpomalování firmwaru na krátkých perimetrech otevřete webové rozhraní Fluidd -> levý sloupec -> karta `Konfigurace` -> `mod_data`/`user.cfg` a přidejte tři řádky:

```
[printer]
short_move_limit: False
short_extrude_move_limit: False
```

Počínaje továrním firmwarem 1.9.9 toto nastavení výrazně zrychluje tisk, ale může způsobit pády tiskárny při tisku s fuzzy skin.

---

## Nastavení virtual_sdcard

Parametry pro C5/C5 Pro s nativní obrazovkou i bez ní.

| Parametr | Výchozí hodnota v Z-Mod | `False` | `True` |
| --- | --- | --- | --- |
| `enable_speed_return` | `False` | Hlava se po uchopení hotendu vrací k modelu rychlostí a po trajektorii nastavené ve sliceru. | Návrat rychlostí 600 mm/s po trajektorii zvolené firmwarem. Může dojít k nárazu do okrajů čisticí věže (prime tower). |
| `enable_preheat` | `False` | Vypíná prediktivní skenování G-code a snižuje zatížení procesoru i disku. Předehřev přesněji vypočítá OrcaSlicer. | Zapíná vestavěný prediktivní předehřev trysek při použití více než dvou trysek v krátkém intervalu. Tiskárna nedokáže ohřívat více než dvě trysky současně. |
| `ignore_fan_when_chamberHeat` | `True` | Příkazy pro řízení odtahového ventilátoru z tiskového souboru se provádějí jako obvykle. | Při příkazu `M141` nebo `M191` s teplotou vyšší než nula z tiskového souboru se odtahový ventilátor vypne a následující příkazy `M106 P3` ze souboru se ignorují až do `M141 S0` nebo `M191 S0`. |

Stav blokování odtahového ventilátoru zůstává zachován při pozastavení tisku a obnoví se na výchozí stav při načtení nového souboru. Ruční ovládání odtahového ventilátoru ani ovládání ostatních ventilátorů není blokováno.

Chcete-li změnit nastavení, přidejte potřebné řádky do `mod_data/user.cfg`. Například pro vypnutí všech tří funkcí:

```
[virtual_sdcard]
enable_speed_return: False
enable_preheat: False
ignore_fan_when_chamberHeat: False
```

Pokud již v tomto souboru existuje sekce `[virtual_sdcard]`, přidejte parametry do stávající sekce. Uložte soubor a po dokončení tisku restartujte Klipper.

---

## Vypnutí oznámení o otevřených dvířkách

Chcete-li odstranit oznámení o otevřeném krytu nebo dvířkách v režimu bez nativní obrazovky:

Přidejte do `mod_data/user.cfg`:

```
[gcode_button topDoor]
press_gcode:
release_gcode:

[gcode_button frontDoor]
press_gcode:
release_gcode:
```

---

## Vypnutí okna výběru barvy při zasunutí filamentu

Aby se okno výběru barvy a typu při zasunutí filamentu v režimu bez nativní obrazovky nezobrazovalo:

Přidejte do `mod_data/user.cfg`:

```
[gcode_macro _SENSOR_INSERT_HANDLER]
gcode:
```
