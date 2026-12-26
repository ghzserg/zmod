<h1 align="center">Systém</h1>

Makro je malý program napsaný v jazyce Klipper/Gcode.

Lze ho vyvolat:

- ze souboru G-code
- z konzole Fluidd/Mainsail (ve Fluiddu stiskněte latinské písmeno `C`)

!!! note "Poznámka"
    *Hodnota v závorkách je výchozí hodnota*

---

### DISPLAY_ON

Zapne standardní obrazovku a restartuje tiskárnu.

---
### DISPLAY_OFF

Vypne standardní obrazovku a restartuje tiskárnu. Ušetří 13 MB RAM (20 MB u starších verzí firmwaru).

Použijte tlačítko s výběrem parametru v seznamu „Makra“ nebo příkaz v konzoli:

- `DISPLAY_OFF GUPPY=1 HELIX=0` — zapne GuppyScreen.
- `DISPLAY_OFF GUPPY=0 HELIX=1` — zapne [HelixScreen](https://github.com/prestonbrown/helixscreen) + `PLUGINS`.
- `DISPLAY_OFF GUPPY=0 HELIX=0 RIVET=1` — zapne [Rivet](https://github.com/lDOCI/rivet) + `PLUGINS` (AD5M / AD5M Pro / AD5X).

**GuppyScreen** (alternativní implementace obrazovky):

- Podporuje všechny funkce nativní obrazovky kromě nastavení Wi-Fi.
- Používá 4,8 MiB RAM na AD5M / AD5M Pro (nativní obrazovka: 26,4 MiB), 8,8 MiB na AD5X (nativní obrazovka: 44,8 MiB) a 8,8 MiB na C5 / C5 Pro.
- Nezamrzá při restartu Klipperu.
- Obsahuje další funkce, např. seznam všech maker včetně vašich vlastních.
- Doporučeno pro pracovní postupy bez nativní obrazovky.
- Lepší obnova přerušených tisků.
- Založeno na [tomto forku](https://github.com/ghzserg/guppyscreen_ff5m), který vychází z [původního repozitáře](https://github.com/ballaswag/guppyscreen) a dalšího [forku](https://github.com/consp/guppyscreen/tree/flashforge_ad5m).

**[HelixScreen](https://github.com/prestonbrown/helixscreen)** – další alternativní implementace obrazovky.

**[Rivet](https://github.com/lDOCI/rivet)** je alternativní rozhraní pro AD5M, AD5M Pro a AD5X. Na tiskárnách AD5M a AD5M Pro využívá Rivet asi 10 MB paměti RAM a je přizpůsoben rezistivnímu dotykovému displeji. Na AD5X můžete ovládat IFS a během tisku sledovat aktivní cívku. AD5X vyžaduje Rivet v0.1.22-alpha nebo novější. Na AD5X se nevracejte ke starším verzím.

1. Spusťte `PLUGINS`, povolte aktualizace pro `rivet` a uložte nastavení.
2. Nainstalujte Rivet v sekci aktualizací ve Fluidd nebo Mainsail.
3. Po instalaci spusťte příkaz `DISPLAY_OFF GUPPY=0 HELIX=0 RIVET=1`.

Pokud se nová verze nespustí a je k dispozici záloha, Rivet automaticky obnoví poslední funkční verzi.

**Varování:**

- Nevypínejte obrazovku, pokud plně nerozumíte vyrovnávání podložky, Z-offsetu a makrům `START_PRINT`/`END_PRINT`.
- Nepřidávejte toto makro do startovacího G-code.
- Po restartu nativní obrazovka ještě 10 sekund běží, ale Z-offset neovlivňuje, protože tisk přes ni neprobíhá.

Dobu aktivace lze upravit globálním parametrem [`DISPLAY_OFF_TIMEOUT`](/cs/Global/#display_off_timeout).

Nastavte `START_PRINT` a potřebný Z-offset přes jeho parametry nebo přes globální parametry.

[Zjistěte více o režimech obrazovky](/cs/FAQ/#jak-se-liší-z-mod-od-klippermodnativního-firmwaru).

---
### MEM

Zobrazí využití paměti.

---
### TEST_EMMC

Otestuje výkon a úroveň opotřebení EMMC.
Parametry:

- `SIZE` — velikost dat k zápisu v MB (výchozí: `100`).
- `SYNC` — `1` = synchronní režim (měření rychlosti), `0` = asynchronní zápis na pozadí (výchozí: `1`).
- `FLASH` — cílové úložiště: `0` = EMMC, `1` = USB flash, `2` = RAM (výchozí: `0`).
- `RANDOM` — použití náhodných dat: `1` = ano, `0` = ne (výchozí: `0`).

**Na stock firmwaru:** stáhněte [zfs.sh](https://github.com/ghzserg/z_ff5m/blob/1.7/.shell/zfs.sh) a spusťte:
```bash
./zfs.sh 400 1
```

---
### EXPAND_EMMC

Experimentální rozšíření oddílu `userdata` u Creator 5 / Creator 5 Pro s kapacitou eMMC nejméně 10 GB (10 000 000 000 bajtů). Umožňuje využít prostor mimo tovární rozdělení disku. U jedné tiskárny s eMMC o kapacitě 58,24 GiB se souborový systém zvětšil z 5,69 na 57,03 GiB.

!!! warning "Varování"
    Před rozšířením zálohujte data a nastavení tiskárny na jiné zařízení. Chyba zápisu nebo výpadek napájení mohou způsobit ztrátu dat a znemožnit spuštění tiskárny. Kompatibilita s aktualizacemi původního firmwaru nebyla ověřena: aktualizace může obnovit původní rozdělení disku a způsobit ztrátu dat. Po rozšíření souborového systému neobnovujte původní GPT.

Příkazy spouštějte postupně v konzoli Fluidd/Mainsail, pouze pokud tiskárna netiskne ani není pozastavena. Makro je dostupné také ve skupině „2. System“ ve Fluiddu.

1. `EXPAND_EMMC` — kontrola bez změny eMMC. Pokračujte až po úspěšné kontrole. Pokud před druhým krokem tiskárnu restartujete, kontrolu zopakujte.
2. `EXPAND_EMMC EXPAND_GPT=1` — opětovná kontrola vyhrazených oblastí, uložení zálohy GPT do `mod_data` a rozšíření oddílu. Zkopírujte zálohu na jiné zařízení.
3. Po úspěšném dokončení druhého kroku **restartujte tiskárnu**. Ověřte, že se normálně spustila.
4. `EXPAND_EMMC EXPAND_EXT4=1` — rozšíření souborového systému. Počkejte na zprávu o úspěšném dokončení.
5. `EXPAND_EMMC` — ověření výsledku.

Během zápisu GPT ani rozšiřování souborového systému tiskárnu nevypínejte. Pokud předchozí krok nebyl dokončen, makro oznámí, co je třeba udělat. V případě chyby nepokračujte k dalšímu kroku.

---

### CLEAR_EMMC

Vymaže úložiště EMMC.
Parametry:

- `LOG` — vymazat logy: `1` = ano, `0` = ne (výchozí: `1`).
- `ANY` — vymazat všechny soubory (G-code, obrázky, videa): `1` = ano, `0` = ne (výchozí: `0`).

---
### DATE_GET

Zobrazí aktuální systémový čas.

---
### DATE_SET

Nastaví datum a čas systému.

- `DT` — datum/čas ve formátu `YYYY.MM.DD-HH:MM:SS`.

---
### WEB

Přepíná mezi webovými rozhraními Fluidd a Mainsail.

Po spuštění makra:

- V prohlížeči stiskněte Ctrl + F5, Ctrl + Shift + R nebo Option + Command + E.
- Pokud problém přetrvává v Orca, stiskněte tam také Ctrl + F5, Ctrl + Shift + R nebo Option + Command + E.

Pokud používáte Mainsail, zadejte pouze tyto velikosti náhledů: ```140x110/PNG, 64x64/PNG```

V Orca: `Printer Profile` -> `General Information` -> `Advanced` -> `G-Code Thumbnails`

Upozorňujeme, že nativní obrazovka pak již nebude zobrazovat náhledy.

Pozor! Autor používá Fluidd; Mainsail je testován pouze uživateli. Pokud máte s Mainsail problémy, vytvořte [tiket](/cs/Help/)

---
### SET_TIMEZONE

Nastaví časové pásmo.

- `ZONE` — identifikátor časového pásma (výchozí: `Asia/Yekaterinburg`).

Příklad: `SET_TIMEZONE ZONE=Europe/Prague`. `SET_TIMEZONE` bez parametrů vypíše seznam dostupných pásem.

Časové pásmo umožňuje [GuppyScreen](/cs/System/#display_off) spočítat, kdy tisk skončí.

---
### CHECK_MD5

Igor Polunovskiy

> Poznámka: Platí pouze při odesílání G-code. Pro 3MF není potřeba.

Doporučuje se použít [globální parametr FORCE_MD5](/cs/Global/#force_md5) `SAVE_ZMOD_DATA FORCE_MD5=1`

Ověří integritu souboru pomocí kontrolního součtu MD5.

- `DELETE` — smazat poškozené soubory: `yes`/`no` (výchozí: `yes`).

**Použití:**

1. Vyberte a stáhněte soubor pro vaši architekturu a operační systém:

- [zmod_preprocess-windows-amd64.exe](https://github.com/ghzserg/zmod_preprocess/releases/latest/download/zmod_preprocess-windows-amd64.exe) - Windows
- [zmod_preprocess-linux-amd64](https://github.com/ghzserg/zmod_preprocess/releases/latest/download/zmod_preprocess-linux-amd64) - Linux. Nezapomeňte spustit ```chmod +x zmod_preprocess-linux-amd64```
- [zmod_preprocess-darwin-arm64](https://github.com/ghzserg/zmod_preprocess/releases/latest/download/zmod_preprocess-darwin-arm64) - macOS Apple Silicon. Nezapomeňte spustit ```chmod +x zmod_preprocess-darwin-arm64```
- [zmod_preprocess-darwin-amd64](https://github.com/ghzserg/zmod_preprocess/releases/latest/download/zmod_preprocess-darwin-amd64) - macOS Intel. Nezapomeňte spustit ```chmod +x zmod_preprocess-darwin-amd64```
- [zmod-preprocess.py](https://github.com/ghzserg/zmod_preprocess/releases/latest/download/zmod-preprocess.py) - Univerzální Python. Nezapomeňte spustit ```chmod +x zmod-preprocess.py```
- [zmod-preprocess.sh](https://github.com/ghzserg/zmod_preprocess/releases/latest/download/zmod-preprocess.sh) - Linux/macOS Bash. Nezapomeňte spustit ```chmod +x zmod-preprocess.sh```

2. V Orca je třeba zadat: `Process Profile` -> `Other` -> `Post Processing Scripts`.

Pokud cesta obsahuje mezery, uzavřete celou cestu do uvozovek — je ale lepší mezery v názvech složek nepoužívat.

Zde jsou možnosti přidání:

- ```"C:\path_to_file\zmod_preprocess-windows-amd64.exe";```
- ```"C:\python_folder\python.exe" "C:\Scripts\zmod-preprocess.py";```
- ```"/usr/bin/python3" "/home/user/zmod-preprocess.py";```
- ```"/home/user/zmod-preprocess.py";```
- ```"/home/user/zmod_preprocess-darwin-amd64";```
- ```"/home/user/zmod_preprocess-darwin-arm64";```
- ```"/home/user/zmod_preprocess-linux-amd64";```

Zdrojové kódy: [https://github.com/ghzserg/zmod_preprocess](https://github.com/ghzserg/zmod_preprocess)

3. Přidejte `CHECK_MD5` nebo `CHECK_MD5 DELETE=true` do vašeho startovacího G-code. Pokud používáte makro `START_PRINT`, není to nutné — kontrola proběhne automaticky.

**Poznámka:** Ve výchozím nastavení povoleno pomocí [`FORCE_MD5`](/cs/Global/#force_md5).

---
### UPDATE_MCU

Aktualizuje MCU tiskárny.

Změní firmware MCU z nativní verze Klipperu (11 pro FF5M/FF5MPRO, 12 pro AD5X) na Klipper 14 a zpět.

Klipper 14 je ve výchozím nastavení vypnutý.

Parametr FORCE:

- `native` — nainstaluje nativní firmware MCU (Klipper 11 pro AD5M / AD5M Pro, Klipper 12 pro AD5X)
- `new` — nainstaluje firmware MCU pro Klipper 14
- `11` a `12` — původní označení nativního firmwaru, zachováno kvůli kompatibilitě
- `13` a `14` — původní označení nového firmwaru, zachováno kvůli kompatibilitě

Bez `FORCE` makro přepne na druhou verzi firmwaru.

Příklady: `UPDATE_MCU FORCE=new` nainstaluje firmware MCU pro Klipper 14; `UPDATE_MCU FORCE=native` obnoví nativní firmware MCU.

Pokud nerozumíte, jak [obnovit nativní Klipper z USB flash disku](/cs/Native_FW/#fix_klipper), nespouštějte tento příkaz.
Před aktualizací Klipperu si přečtěte [změny v nových verzích](https://www.klipper3d.org/Releases.html); standardní konfigurační soubory není nutné upravovat.

Pokud se něco pokazí, jediná cesta zpět vede přes [tovární firmware](/cs/Native_FW/).

Po spuštění makra:

1. Počkejte na melodii (zahraje i tehdy, když byl zvuk na nativní obrazovce vypnutý)
2. Vypněte tiskárnu
3. **Počkejte 10 sekund**
4. Tiskárnu znovu zapněte

---

### RESET_PASSWD

Obnoví heslo SSH uživatele `root` na `root`.

Po aktualizaci přes nativní obrazovku, jakmile oznámí nutnost restartovat zařízení, stačí spustit toto makro: mod se aktivuje automaticky ([podrobnosti](/cs/Setup/#aktualizace-nativního-firmwaru)).

---
### CHECK_SYSTEM

Zkontroluje integritu systémových souborů.

- `RESTORE` — `0` = bez opravy, `1` = opravit poškozené soubory (výchozí: `0`).

Kontroly:

- Oprávnění souborů / MD5 součty.
- Oprávnění adresářů.
- Symbolické odkazy.

Symbolické odkazy a oprávnění souborů a adresářů se obnovují automaticky.

Kontrola trvá přibližně 10 minut.

**Obnova:** Stáhněte neporušené soubory z [tohoto odkazu](https://github.com/ghzserg/FF/tree/main/stock).

Pokud není konzole k dispozici, připojte se k tiskárně přes SSH:

`/usr/data/zmod/zmod/.shell/zcheckmd5.sh`

---

### SCREEN

Pořídí snímek obrazovky tiskárny.

Snímek bude uložen do ```mod_data/screen.jpg```
