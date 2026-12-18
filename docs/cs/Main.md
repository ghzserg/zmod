<h1 align="center">Hlavní</h1>

Makro je malý program napsaný v jazyce Klipper/Gcode.

Lze ho vyvolat:

- ze souboru G-code
- z konzole Fluidd/Mainsail (ve Fluiddu stiskněte latinské písmeno `C`)

!!! note
    *Hodnota v závorkách je výchozí hodnota*

---

### START_PRINT

Nahradí výchozí spouštěcí G-code.
**Pro tiskárny s nativní obrazovkou** přidejte `M140`/`M190 S[bed_temp]` a `M109`/`M104 S[nozzle_temp]`.

Parametry:

- `EXTRUDER_TEMP` — teplota extruderu (výchozí: `245`)
- `BED_TEMP` — teplota podložky (výchozí: `80`)
- `MESH` — název profilu sítě podložky, který se má načíst (prázdné = nic se nenačte; pokud profil neexistuje, vytvoří se)
- `FORCE_LEVELING` — vynutit vyrovnání podložky (výchozí: `False`)
- `FORCE_KAMP` — vytvořit adaptivní síť podložky (KAMP, výchozí: `False`).
  *Doporučuje se nastavit `SAVE_ZMOD_DATA CLEAR=LINE_PURGE`, aby čištění probíhalo v oblasti KAMP.*

- `Z_OFFSET` — nastavit Z-offset (výchozí: `0.0`)
- `INTERNAL` - Pro verzi PRO při provozu bez nativní obrazovky, 1 - zapnout vnitřní cirkulaci vzduchu (0)
- `EXTERNAL` - Pro verzi PRO při provozu bez nativní obrazovky, 1 - zapnout vnější cirkulaci vzduchu (0)

**Poznámky:**

- Jakákoli kalibrace (např. `FORCE_KAMP`/`FORCE_LEVELING`) spustí [CLEAR_NOZZLE](/cs/Main/#clear_nozzle).
- [`ZSSH_RELOAD`](/cs/Zmod/#zssh_reload) se volá během `START_PRINT` pro obnovení SSH, pokud je potřeba.

V OrcaSliceru lze použít [Z-Mod Printer Agent](OrcaSlicer.md) pro [automatické nastavení G-code](OrcaSlicer.md#automatické-nastavení-g-code). Níže je příklad ručního nastavení.

**Startovací G-code pro OrcaSlicer (s nativní obrazovkou i bez ní):**
Nahraďte celý stávající startovací G-code tímto:
```gcode
START_PRINT EXTRUDER_TEMP=[nozzle_temperature_initial_layer] BED_TEMP=[bed_temperature_initial_layer_single]
{single_extruder_multi_material ? "; T0" : "T" + initial_extruder}
M190 S[bed_temperature_initial_layer_single]
M104 S[nozzle_temperature_initial_layer] T{single_extruder_multi_material ? 0 : initial_extruder}
SET_PRINT_STATS_INFO TOTAL_LAYER=[total_layer_count]
```

**Sledování vrstvy ve Fluiddu:**
Přidejte do spouštěcího G-code:
```gcode
SET_PRINT_STATS_INFO TOTAL_LAYER=[total_layer_count]
```
Přidejte do G-code pro změnu vrstvy:
```gcode
SET_PRINT_STATS_INFO CURRENT_LAYER={layer_num + 1}
```

Pro rychlejší výpočet oblasti KAMP [nastavte G-code hlavičky souboru v OrcaSliceru](/cs/Setup/#orca-file-header-gcode).

[Možnosti vyrovnání podložky](/cs/FAQ/#jaké-jsou-možnosti-pro-vyrovnávání-podložky)

---

#### Globální příznaky (nastavte pomocí [`SAVE_ZMOD_DATA`](/cs/Global/#parametry-startu-tisku-a-měření-sítě-podložky-start_print)):

- `PRECLEAR` — předčištění trysky v `CLEAR_NOZZLE`: `0` = vypnout, `1` = zapnout (výchozí: `0`).
- `CLEAR` — metoda čištění trysky (`LINE_PURGE`).
- `PRINT_LEVELING` — měřit síť podložky při každém tisku: `0` = vypnout, `1` = zapnout (výchozí: `0`).
- `USE_KAMP` — použít adaptivní síť podložky (KAMP), kde je to možné: `0` = vypnout, `1` = zapnout (výchozí: `0`).
- `DISABLE_PRIMING` — vypnout předtlačení (priming) trysky: `0` = předtlačení zapnuté, `1` = vypnuté (výchozí: `0`).
- `FORCE_MD5` — ověřit MD5 hashe souborů a při chybě soubor smazat (výchozí: `1`).
    > Poznámka: Platí pouze při odesílání G-code. Pro 3MF není potřeba.

    1. Vyberte a stáhněte soubor pro vaši architekturu a operační systém:

    - [zmod_preprocess-windows-amd64.exe](https://github.com/ghzserg/zmod_preprocess/releases/latest/download/zmod_preprocess-windows-amd64.exe) - Windows
    - [zmod_preprocess-linux-amd64](https://github.com/ghzserg/zmod_preprocess/releases/latest/download/zmod_preprocess-linux-amd64) - Linux. Nezapomeňte spustit `chmod +x zmod_preprocess-linux-amd64`
    - [zmod_preprocess-darwin-arm64](https://github.com/ghzserg/zmod_preprocess/releases/latest/download/zmod_preprocess-darwin-arm64) - macOS Apple Silicon. Nezapomeňte spustit ```chmod +x zmod_preprocess-darwin-arm64```
    - [zmod_preprocess-darwin-amd64](https://github.com/ghzserg/zmod_preprocess/releases/latest/download/zmod_preprocess-darwin-amd64) - macOS Intel. Nezapomeňte spustit ```chmod +x zmod_preprocess-darwin-amd64```
    - [zmod-preprocess.py](https://github.com/ghzserg/zmod_preprocess/releases/latest/download/zmod-preprocess.py) - Univerzální Python. Nezapomeňte spustit ```chmod +x zmod-preprocess.py```
    - [zmod-preprocess.sh](https://github.com/ghzserg/zmod_preprocess/releases/latest/download/zmod-preprocess.sh) - Linux/macOS Bash. Nezapomeňte spustit ```chmod +x zmod-preprocess.sh```
    
    2. V Orca Sliceru zadejte: `Process Profile` -> `Other` -> `Post Processing Scripts`.
    
    Zde jsou možnosti pro přidání:
    
    - ```"C:\cesta_k_souboru\zmod_preprocess-windows-amd64.exe";```
    - ```"C:\slozka_pythonu\python.exe" "C:\Skripty\zmod-preprocess.py";```
    - ```"/usr/bin/python3" "/home/user/zmod-preprocess.py";```
    - ```"/home/user/zmod-preprocess.py";```
    - ```"/home/user/zmod_preprocess-darwin-amd64";```
    - ```"/home/user/zmod_preprocess-darwin-arm64";```
    - ```"/home/user/zmod_preprocess-linux-amd64";```

- `DISABLE_SKEW` — vypnout korekci zkosení (SKEW): `1` = vypnout, `0` = načíst `skew_profile` (volá `SKEW_PROFILE LOAD=skew_profile`) (výchozí: `1`).
- `AUTO_REBOOT` — automatický restart po tisku: `0` = vypnout, `1` = zapnout, `2` = `FIRMWARE_RESTART` (pouze v režimu bez nativní obrazovky; s nativní obrazovkou — `REBOOT`) (výchozí: `0`).
- `CLOSE_DIALOGS` — automatické zavírání dialogů: `0` = vypnout, `1` = pomalé, `2` = rychlé (vyžaduje zapnutí „Pouze místní síť“ na obrazovce tiskárny: Nastavení → Ikona Wi-Fi → Režim sítě) (výchozí: `0`).
- `STOP_MOTOR` — vypnutí motorů 25 sekund po skončení/zrušení tisku: `0` = vypnout, `1` = zapnout (výchozí: `1`).
- `MIDI_START` — MIDI soubor k přehrání na začátku tisku (např. `"start.mid"`).
- `MIDI_END` — MIDI soubor k přehrání na konci tisku.

---

#### Logika vyrovnávání podložky:

Při `PRINT_LEVELING=0`:

1. Načte síť z `MESH`, pokud je zadána.
2. Vytvoří KAMP síť, pokud `FORCE_KAMP = True`.
3. Jinak vytvoří plnou síť, pokud není načtena žádná síť (nativní obrazovka vždy načítá `MESH_DATA`) nebo `FORCE_LEVELING = True`. Samotná síť se neukládá.

---
### END_PRINT

Nahradí výchozí koncový G-code.

#### Globální příznaky (nastavte pomocí [`SAVE_ZMOD_DATA`](/cs/Global/#parametry-koncezrušení-tisku-end_print)):

- `AUTO_REBOOT` — automatický restart po tisku (stejné jako výše).
- `CLOSE_DIALOGS` — automatické zavírání dialogů (stejné jako výše).
- `STOP_MOTOR` — vypnutí motorů po tisku (stejné jako výše).
- `MIDI_END` — MIDI soubor k přehrání na konci tisku.

---
### _USER_PREPARE_PRINT

Uživatelské makro, které se volá před odesláním souboru k tisku.

Umožňuje vložit vlastní makra a příkazy ještě před začátkem tisku souboru, tedy ještě před spuštěním `START_PRINT`.

**Příklad přepsání v `mod_data/user.cfg`:**
```gcode
[gcode_macro _USER_PREPARE_PRINT]
gcode:
    # Vaše makra a příkazy
    RESPOND MSG="Příprava k tisku"
```

**Poznámka:** Ve výchozím stavu je makro prázdné a uživatel ho může přepsat podle svých potřeb.

---

### _USER_START_PRINT

Uživatelské makro pro vlastní akce na začátku tisku.

Toto makro je automaticky voláno na konci makra `START_PRINT`. Slouží k rozšíření standardní přípravy tisku o vlastní příkazy.

**Běžné případy použití:**

- Přidání vlastních příkazů pro ohřev nebo kalibraci
- Provedení dalšího nastavení před zahájením tisku
- Zapnutí/vypnutí zařízení (ventilátory, senzory atd.)
- Přidání vlastního čištění trysky nebo jiné přípravy

**Příklad přepsání v `mod_data/user.cfg`:**
```gcode
[gcode_macro _USER_START_PRINT]
gcode:
    # Povolit další ventilátor
    SET_PIN PIN=my_fan VALUE=1
    # Nějaký vlastní příkaz
    G4 P1000  ; pauza na 1 sekundu
    # Další vlastní akce
```

**Poznámka:** Ve výchozím stavu je makro prázdné a uživatel ho může přepsat podle svých potřeb.

---
### _USER_END_PRINT

Uživatelské makro pro vlastní akce na konci tisku.

Toto makro je automaticky voláno na konci makra `END_PRINT`. Slouží k rozšíření standardního dokončení tisku o vlastní příkazy.

**Běžné případy použití:**

- Provedení dalších akcí po dokončení tisku
- Vypnutí dalších zařízení
- Uložení statistik nebo logů
- Spuštění vlastních rutin čištění nebo údržby

**Příklad přepsání v `mod_data/user.cfg`:**
```gcode
[gcode_macro _USER_END_PRINT]
gcode:
    # Vypnout další ventilátor
    SET_PIN PIN=my_fan VALUE=0
    # Odeslat oznámení
    M118 Tisk dokončen!
    # Nebo jiné vlastní příkazy
```

**Poznámka:** Ve výchozím stavu je makro prázdné a uživatel ho může přepsat podle svých potřeb.

---
### CANCEL

Zruší aktuální operaci. Příkaz bez parametrů zadejte do konzole Fluidd nebo Mainsail.

- Okamžitě vypne všechny ohřevy, aniž by čekal na dokončení aktuálního příkazu.
- Přeruší čekání na teplotu, přípravu tisku a tisk (včetně pozastaveného tisku).
- Přeruší měření mapy podložky po bezpečném zvednutí trysky. Nedokončená mapa se neuloží.

Běžná makra, kalibrace PID a kalibrace input shaperu se násilně nepřerušují. CANCEL není nouzové zastavení.

Je podporován na novém Klipperu s nativní obrazovkou i bez ní. Tlačítko pro zrušení tisku ve Fluidd, Mainsail a GuppyScreen na novém Klipperu také používá CANCEL.

U tiskáren s původním Klipperem je nutné přejít na nový Klipper:

- AD5M / AD5M Pro / AD5X: `UPDATE_MCU FORCE=new`.
- C5 / C5 Pro: `SAVE_ZMOD_DATA KLIPPER_C5=1` a restart tiskárny.

Na původním Klipperu příkaz zobrazí pokyny k přechodu. Zrušení během výměny filamentu IFS na AD5X s nativní obrazovkou nebylo ověřeno.

---
### CLEAR_NOZZLE

Čištění trysky (jako v nativním firmwaru).
Parametry:

- `EXTRUDER_TEMP` — teplota extruderu (výchozí: `230`)
- `BED_TEMP` — teplota podložky (výchozí: `80`)

*`PRECLEAR` není parametr `CLEAR_NOZZLE`, ale globální příznak nastavovaný přes `SAVE_ZMOD_DATA PRECLEAR=1`; povoluje předčištění. [Zjistit více](/cs/Global/#preclear).*

*Přepsání makra `CLEAR_NOZZLE` v `mod_data/user.cfg` nezmění nativní čištění trysky spuštěné přímo z nativní obrazovky: nativní obrazovka funguje bez Z-Mod, a proto makra Z-Mod nepoužívá.*

---
### LED_ON

Zapne LED osvětlení.

---
### LED_OFF

Vypne LED osvětlení.

---
### LED

Zapne osvětlení na zadanou úroveň jasu.

- `S` — procento jasu (výchozí: `50`).

---
### PAUSE

Pozastaví tisk.

---
### RESUME

Obnoví tisk po pozastavení.

---
### PLAY_MIDI

Přehraje MIDI soubor.

- `FILE` — název souboru (výchozí: `For_Elise.mid`). Soubory jsou uloženy v `mod_data/midi/`.

---
### REBOOT

Restartuje tiskárnu.

---
### CLOSE_DIALOGS

Zavře dialogy na nativní obrazovce (pomalá metoda). Používá se k zavření okna na konci tisku nebo při jeho zrušení.
*Může způsobit zamrznutí tiskárny.*

Implementace: @darksimpson

Ovládáno globálním parametrem [`CLOSE_DIALOGS`](/cs/Global/#close_dialogs).

---
### FAST_CLOSE_DIALOGS

Rychle zavře dialogy (doporučeno). Používá se k zavření okna na konci tisku nebo při jeho zrušení. Funguje rychleji a tiskárnu nezamrazí.

Implementace: @darksimpson

*Na obrazovce tiskárny zapněte „Pouze místní síť“: **Nastavení → Ikona Wi-Fi → Režim sítě → přepínač „Pouze místní síť“**.*
Ovládáno globálním parametrem [`CLOSE_DIALOGS`](/cs/Global/#close_dialogs).

---
### NEW_SAVE_CONFIG

Spustí `SAVE_CONFIG` bez zamrznutí nativní obrazovky. Lze použít i k restartu Klipperu bez zamrznutí nativní obrazovky.

Implementace: @darksimpson

*Může trvat ~1 minutu a občas způsobit grafické chyby na obrazovce.*

---
### SHUTDOWN

Vypne tiskárnu.
