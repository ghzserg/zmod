# Pluginy v Z-Modu

Každý uživatel může vytvořit a připojit svůj vlastní plugin do **Z-Mod**.

Pluginy obsažené v Z-Mod:

1. [Recommend](https://github.com/ghzserg/recommend) - Nastavení doporučená ihned po instalaci modu.
2. [G28_tenz](https://github.com/ghzserg/g28_tenz) – Parkování osy Z pomocí tenzometrů.
3. [Nopoop](https://github.com/ghzserg/nopoop) - Maximální snížení odpadu od ninjamida.
4. [TimeLapse](https://github.com/ghzserg/timelapse) - Moonraker Timelapse.
5. [Notify](https://github.com/ghzserg/notify) - Oznámení v Telegramu a ve více než 100 dalších službách.
6. [Spaghetti](#spaghetti) - Lokální detekce vad tisku („špaget“) podle obrazu z kamery

Externí pluginy, které nevyvíjí autor Z-Mod:

1. [Bambufy](https://github.com/function3d/bambufy/blob/master/README_ru.md) - Kompatibilní s Bambu Studio, vylepšuje správu čisticí věže, poskytuje přesné odhady doby tisku a spotřeby materiálu, snižuje odpad, podporuje Mainsail, rychlé změny barev a pokročilé tiskařské funkce. NELZE POUŽÍT S NATIVNÍ OBRAZOVKOU.
2. [lessWaste](https://github.com/Hrybmo/lessWaste/blob/master/README_ru.md) - fork pluginu Bambufy.
3. [Dryer](https://github.com/pantata/dryer) - Sušení filamentu pomocí vyhřívané podložky
4. [IFS Jacker](https://github.com/ninjamida/ifs_jacker_plugin) – Doplněk pro podporu [hardwarového modu IFS Jacker](https://github.com/ninjamida/ifs-jacker), který umožňuje automatickou detekci počtu dostupných kanálů a integraci ventilátorů, LED a senzorů připojených přes IFS Jacker do Klipperu.
5. [HelixScreen](https://github.com/prestonbrown/helixscreen) – alternativní implementace obrazovky
6. [QuickSwap](https://github.com/ninjamida/quickswap-5x) - Plugin pro rychlejší změnu barev na AD5X
7. [Flook32](https://github.com/ghzserg/flook32_plugin) - Plugin pro připojení sušičky [Flook32](https://github.com/schreider/flook32) [En](https://github.com/ghzserg/flook32)
8. [Print Handy](https://github.com/catduckgnaf/print-handy) - Bambu Handy pro každou tiskárnu: vložte odkaz na model do Discordu, Telegramu nebo Matrixu a Print Handy ho naslicuje, přiřadí cívky ze Spoolmanu, před tiskem se zeptá, hlídá kameru kvůli špagetám a vtipkuje o vašem modelu.
9. ~~Zmod AFC Lite~~ - odstraněn a nahrazen vestavěnou podporou [AFC](/cs/Global/#afc).
10. [Telegram Notify](https://github.com/mlengle/telegram_notify/blob/main/Readme.md) - Oznámení o tisku do Telegramu bez knihovny Apprise: start, dokončení, chyba, pauza, průběh, snímek z kamery a zprávy Z-Mod. Oproti notify ušetří asi 5 MB paměti Moonrakeru. Nezapínejte současně s notify.
11. [Rivet](https://github.com/lDOCI/rivet) — alternativní rozhraní pro AD5M, AD5M Pro a AD5X
12. [VDS Sync](https://github.com/EdenNelson/vds-sync) - Sušička FlashForge VDS na Creator 5 / 5 Pro: nastaví materiál každé komory sušičky na původním displeji podle filamentu v jejích hlavách (doporučená teplota a čas), navíc stav a ovládání sušičky z Klipperu. Nastavení materiálu sušení nikdy nespustí. [Nastavení](C5PRO.md#vds)

Chcete-li povolit repozitář externích pluginů, spusťte příkaz `PLUGINS`.

---

## Správa pluginů

**Povolit plugin:**
```gcode
ENABLE_PLUGIN name=g28_tenz
```
— stáhne plugin a v případě úspěchu restartuje Klipper.

**Zakázat plugin:**
```gcode
DISABLE_PLUGIN name=g28_tenz
```

---

## PLUGINS

Zobrazí nabídku správy pluginů.

<img width="849" height="838" alt="{9D0BE78C-816B-4F22-B3F1-8FC678AD8977}" src="../../images/a23b06e2-abe3-4ff0-93c7-079d2d057e1b.png" />

V této nabídce můžete zapínat, vypínat a úplně odstraňovat doplňkové pluginy.

- Levý sloupec (aktivace): kliknutím plugin zapnete nebo vypnete.
    - Zelené tlačítko — plugin je aktivní.
    - Šedé tlačítko — plugin je vypnutý.
- Pravý sloupec (aktualizace): zapíná nebo vypíná automatické aktualizace přes Moonraker.
    - UPDATE: ON — aktualizace jsou zapnuté.
    - UPDATE: OFF — aktualizace jsou vypnuté.

**Jak plugin úplně odstranit:**

Pokud plugin již nepotřebujete, přepněte obě jeho tlačítka na šedou (vypněte samotný plugin i jeho aktualizace), stiskněte SAVE (MOONRAKER RESTART) a poté restartujte tiskárnu. Systém automaticky smaže jeho složku z `mod_data/plugins/`.

---
## Spaghetti

[Spaghetti](https://github.com/ghzserg/zmod_spaghetti/blob/main/README.md) je experimentální detektor vad tisku založený na modelech PrintGuard Standard a Light. Neuronová síť běží přímo v tiskárně, bez cloudu a externího počítače.

Podporovány jsou AD5X, Creator 5 / Creator 5 Pro a AD5M / AD5M Pro s rozšířenou RAM. Je potřeba nejméně **200 MiB fyzické paměti** (bez swapu), zapnutá kamera a verze pluginu v0.1.14 nebo novější. Na standardních AD5M / AD5M Pro se 128 MiB se detektor nespustí. Oba modely byly vyzkoušeny na AD5M s RAM rozšířenou na 256 MB.

**Instalace:**

1. Ve Fluidd spusťte `PLUGINS`, povolte aktualizace spaghetti a uložte nastavení (SAVE).
2. Nainstalujte spaghetti pomocí správce aktualizací Fluidd.
3. Restartujte tiskárnu z nabídky napájení ve Fluidd. Detektor se spustí automaticky a při prvním spuštění vytvoří konfigurační soubor.

**Nastavení:** v sekci konfigurace Fluidd otevřete soubor `mod_data/spaghetti/spaghetti.conf`.

```ini
enable = 1
light = 0
interval = 3
threshold = 0.75
consecutive = 3
gcode = _SPAGHETTI_DETECTED
```

`light = 0` vybírá Standard (výchozí volba i při chybějícím parametru); `light = 1` vybírá Light (od [v0.1.21](https://github.com/ghzserg/zmod_spaghetti/releases/tag/v0.1.21)). Do paměti se načítá pouze vybraný model, mimo tisk se z paměti uvolní. Práh, počet po sobě jdoucích snímků a interval se nastavují stejně pro oba modely.

Snímky se analyzují pouze během tisku, ve výchozím nastavení každé 3 sekundy na AD5X a Creator 5 / Pro a každých 10 sekund na AD5M / Pro. Na AD5M / Pro se hodnota `interval` menší než 5 změní na 10. Pokud analýza trvá déle než interval, další snímek se pořídí ihned po jejím dokončení. Snímek se uloží při každém dosažení prahu rizika 0.75; tři po sobě jdoucí snímky s hodnotou alespoň tohoto prahu vyvolají pozastavení tisku a oznámení (pokud jsou nastaveny oznamovací pluginy). Pro pouhý záznam do logu a ukládání snímků nastavte `gcode =`. Parametr `PAUSE=0` již není podporován.

Se Spaghetti v0.1.23 a Z-Mod s makrem `SPAGHETTI` se při detekci zobrazí dialog: **OK** jej zavře; **Ignorovat do konce tisku** navíc vypne analýzu do dokončení nebo zrušení tisku. Obě tlačítka ponechají tisk pozastavený; použijte RESUME/CANCEL. Ignorování přetrvá pauzu, pokračování, reload i dočasný výpadek spojení.

- `SPAGHETTI DO=START` — Spustit.
- `SPAGHETTI DO=STOP` — Zastavit.
- `SPAGHETTI DO=RESTART` — Restart (povolen při pauze, zakázán během tisku).
- `SPAGHETTI DO=RELOAD` — Načíst konfiguraci nebo spustit službu.
- `SPAGHETTI DO=IGNORE` — Ignorovat aktuální tisk.

Po uložení nastavení spusťte `SPAGHETTI DO=RELOAD` v konzoli Fluidd/Mainsail. Při `enable = 0` se proces ukončí, při `enable = 1` se zastavená služba spustí. Neplatná konfigurace nenahradí stávající.

Logy (pět souborů, rotace při 1 MiB) a snímky při poplachu (`alerts/`) jsou uloženy v `mod_data/log/spaghetti/`. Snímky se automaticky nemažou. Plugin aktualizujte pouze mimo tisk a poté restartujte tiskárnu.

**Výběr modelu.** Předběžná měření během tisku na AD5M s 256 MB RAM ukázala u Standard přibližně 4,4 s na snímek a 33,7 MiB PSS, u Light po prvním snímku přibližně 2,0 s a 25,3 MiB PSS. Light je přibližně 2,2krát rychlejší a spotřebuje o 25 % méně paměti (PSS). Podmínky měření nebyly zcela totožné; pro oba modely nadále platí minimum 200 MiB RAM.

Při testu 39 časosběrných videí (17 654 snímků) s výchozími oblastmi zájmu, prahem 0.75 a třemi po sobě jdoucími snímky oba modely vyvolaly poplach u 5 ze 6 neúspěšných tisků. Standard neměl žádný falešný poplach u 33 úspěšných tisků, Light u 4 z 33. Ve skupině Creator 5 Light rozpoznal obě vady a Standard jednu; ani jeden nevyvolal falešný poplach u 9 úspěšných tisků. Jako výchozí se doporučuje Standard. Light nejprve zkoušejte bez automatického pozastavení; vzorek je malý a nezaručuje stejnou kvalitu detekce u jiných tisků.

Detektor může vady přehlédnout nebo vyvolat falešný poplach; nenahrazuje dohled nad tiskem.

[Podrobný popis a nastavení (anglicky)](https://github.com/ghzserg/zmod_spaghetti/blob/main/README.md).

---

## Instalace klasických pluginů Klipperu s moduly Pythonu

Pro klasické pluginy Klipperu, které pracují s moduly Pythonu (např. [klipper-led_effect](https://github.com/julianschill/klipper-led_effect)), je vyžadován speciální instalační proces, který zahrnuje vytvoření symbolického odkazu na modul Klipperu.

### Příklad: Instalace led_effect

`led_effect` je plugin pro ovládání RGB LED pásků WS2812 přes Klipper.

**Krok 1: Klonujte repozitář**

Spusťte tyto příkazy v prostředí chroot:

```bash
# Pro AD5M:
chroot /data/.mod/.zmod/
# Pro AD5X:
chroot /usr/data/.mod/.zmod/

# Společné pro všechny modely:
cd /opt/config/mod_data/plugins/
git clone https://github.com/julianschill/klipper-led_effect.git
```

**Krok 2: Přidejte záznam do konfigurace Moonrakeru**

Do souboru `mod_data/user.moonraker.conf` přidejte následující sekci:

```ini
[update_manager led_effect]
type: git_repo
channel: stable
path: /opt/config/mod_data/plugins/klipper-led_effect
origin: https://github.com/julianschill/klipper-led_effect.git
is_system_service: False
primary_branch: master
```

**Krok 3: Vytvořte symbolický odkaz na modul Klipperu**

Vytvořte symbolický odkaz pro připojení modulu ke Klipperu:

```bash
exit
# Native Klipper
ln -s /opt/config/mod_data/plugins/klipper-led_effect/src/led_effect.py /usr/prog/klipper/klippy/extras/led_effect.py
# Klipper 14
ln -s /opt/config/mod_data/plugins/klipper-led_effect/src/led_effect.py /usr/data/zmod/klipper/klippy/extras/led_effect.py
```

Nahraďte:

- `klipper-led_effect` názvem složky vašeho pluginu
- `led_effect.py` názvem modulu (může se lišit v závislosti na pluginu)

**Krok 4: Restartujte Klipper**

Po vytvoření symbolického odkazu musíte restartovat Klipper pomocí tlačítka pro restart ve webovém rozhraní Fluidd/Mainsail.

### Důležité poznámky

> **Modul musí být kompatibilní s vaší verzí Klipperu**
> Ujistěte se, že verze pluginu je kompatibilní s vaší nainstalovanou verzí Klipperu.

---
## Vytvoření vlastního pluginu

Příklad pluginu: https://github.com/ghzserg/g28_tenz
(Ve všech níže uvedených příkladech se používá název `g28_tenz` — nahraďte jej názvem vašeho pluginu.)

---

### Přidání pluginu

Do souboru `mod_data/user.moonraker.conf` přidejte následující sekci:

```ini
[update_manager g28_tenz]
type: git_repo
channel: dev
path: /root/printer_data/config/mod_data/plugins/g28_tenz
origin: https://github.com/ghzserg/g28_tenz.git
is_system_service: False
primary_branch: main
```

- **Cesta k pluginu**: `/root/printer_data/config/mod_data/plugins/g28_tenz`
- **Zdroj**: `https://github.com/ghzserg/g28_tenz.git`

> Stabilní pluginy mohou být zahrnuty v distribuci Z-Mod, ale jsou aktualizovány a udržovány jejich příslušnými autory.

---

### Instalační skript

Po volání `ENABLE_PLUGIN` se automaticky spustí soubor `install.sh`.
Po volání `DISABLE_PLUGIN` se automaticky spustí soubor `uninstall.sh`.

### Skript aktualizace

Když správce aktualizací aktualizuje plugin, soubor `update.sh` se automaticky spustí, pokud existuje.

### Plugin s jedním jazykem
Musí obsahovat soubor:
```
g28_tenz.cfg
```
Veškerá funkčnost je uvnitř tohoto souboru.

### Plugin s více jazyky
Soubory jsou umístěny v podadresářích specifických pro daný jazyk:
```
en/g28_tenz.cfg
ru/g28_tenz.cfg
de/g28_tenz.cfg
...
```

Všechny výstupní řetězce musí být escapovány, například:
```gcode
RESPOND PREFIX="info" MSG="===Řežu filament==="
```

---

#### Překlad

Překlady jsou uloženy v adresáři `translate/` v souborech jako `de.csv`:

```csv
Cutting the filament;Filament schneiden
```

Formát:
```
Anglická fráze;Překlad do cílového jazyka
```

Pro vygenerování jazykových souborů spusťte:
```bash
./Make.sh
```
Skript vytvoří požadované adresáře a `.cfg` soubory.
