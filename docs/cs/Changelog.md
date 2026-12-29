# Changelog

- [Historie verzí](#historie-verzí)
      - [Verze 1.7.9](#verze-179)
      - [Verze 1.7.8](#verze-178)
      - [Verze 1.7.7](#verze-177)
      - [Verze 1.7.6](#verze-176)
      - [Verze 1.7.5](#verze-175)
      - [Verze 1.7.4](#verze-174)
      - [Verze 1.7.3](#verze-173)
      - [Verze 1.7.2](#verze-172)
      - [Verze 1.7.1](#verze-171)
      - [Verze 1.7.0](#verze-170)
      - [Verze 1.6.6](#verze-166)
      - [Verze 1.6.5](#verze-165)
      - [Verze 1.6.4](#verze-164)
      - [Verze 1.6.3](#verze-163)
      - [Verze 1.6.2](#verze-162)
      - [Verze 1.6.1](#verze-161)
      - [Verze 1.6.0](#verze-160)
      - [Verze 1.5.4](#verze-154)
      - [Verze 1.5.3](#verze-153)
      - [Verze 1.5.2](#verze-152)
      - [Verze 1.5.1](#verze-151)
      - [Verze 1.5.0](#verze-150)
      - [Verze 1.4.3](#verze-143)
      - [Verze 1.4.2](#verze-142)
      - [Verze 1.4.1](#verze-141)
      - [Verze 1.4.0](#verze-140)
      - [Verze 1.3.1](#verze-131)
      - [Verze 1.3.0](#verze-130)
      - [Verze 1.1.2](#verze-112)
      - [Verze 1.1.1](#verze-111)
      - [Verze 1.1.0](#verze-110)
      - [Verze 1.0.5](#verze-105)
      - [Verze 1.0.4](#verze-104)
      - [Verze 1.0.0](#verze-100)
      - [Verze 0.2.4](#verze-024)
      - [Verze 0.2.3](#verze-023)
      - [Verze 0.2.2](#verze-022)
      - [Verze 0.2.1.1](#verze-0211)
      - [Verze 0.2.1](#verze-021)
      - [Verze 0.2.0](#verze-020)
      - [Verze 0.1.8](#verze-018)
      - [Verze 0.1.7](#verze-017)
      - [Verze 0.1.6](#verze-016)
      - [Verze 0.1.5](#verze-015)
      - [Verze 0.1.4](#verze-014)
      - [Verze 0.1.3](#verze-013)
      - [Verze 0.1.1](#verze-011)
      - [Verze 0.0.9-fix](#verze-009-fix)
      - [Verze 0.0.9](#verze-009)

---

## Historie verzí

### Verze 1.7.9 { #verze-179 }

* AD5X: podpora firmwaru 3.1.9
* AD5M / AD5M Pro: [RUNOUT_LEN](Global.md#runout_len) nahrazuje prodlevu 30 sekund. Při konci filamentu se tisk pokud možno pozastaví při tisku řídké výplně.
* C5 / C5 Pro: Automatická výměna při konci filamentu probíhá pokud možno při tisku řídké výplně.
* Tiskárny s původním Klipperem po dokončení úvodního nastavení nabídnou přechod na Klipper Z-Mod.
* C5 / C5 Pro: Konzole správně zobrazuje používanou verzi Klipperu.
* Z-Mod Printer Agent správně rozpoznává modely tiskáren z vestavěných profilů Flashforge v OrcaSliceru.
* Po zjištění vady [Spaghetti](Plugin.md#spaghetti) pozastaví tisk a nabídne vypnutí detekce do konce aktuálního tisku. Tisk je třeba obnovit ručně. Vyžaduje Spaghetti v0.1.23.
* Příkaz `SPAGHETTI DO=RELOAD` použije nastavení Spaghetti v0.1.23 bez restartování běžící detekce.
* C5 / C5 Pro bez původního displeje: po výměně nástroje zůstane zachováno zrychlení obnovené makrem.
* GuppyScreen 0.1.63: po potvrzení spuštění tisku z displeje se ihned zobrazí stav tisku. Po dokončení nebo zrušení se karta Tisk vrátí na hlavní obrazovku.
* C5 / C5 Pro bez původního displeje: `M104` a `M109` bez parametru `T` ovládají topné těleso nasazené tiskové hlavy, i když příkaz obsahuje komentář.
* Pokud plugin chybí, hlášení poradí, jak příkazem `PLUGINS` otevřít správce pluginů.
* Opraveno připojení přes Z-Mod Link po aktualizaci Moonrakeru.
* Opraveno pořadí načítání souborů v `printer.cfg`: `plugins.cfg` se načítá po ostatních konfiguračních souborech a `user.cfg` jako poslední.
* C5 / C5 Pro: Typy filamentu z původního displeje od PAHT-CF se rozpoznávají správně, ne posunuté nebo jako PLA. Přidány výchozí teploty pro PAHT-CF, BVOH, ASA-CF, ASA-GF, ABS-GF, PPA-CF a PPS-CF. Pokud byly typy S-PAHT až TPU-64D uloženy do slotů bez původního displeje, po aktualizaci je vyberte znovu.
* Na AD5X lze nyní používat [Rivet](System.md#display_off) s ovládáním IFS.
* C5 / C5 Pro: plugin [vds_sync](C5PRO.md#vds) v katalogu pluginů: nastaví materiál komor sušičky FlashForge VDS na původním displeji podle filamentu v hlavách. Autor @EdenNelson
* Přidáno makro [`BELT_WARMUP`](Calibrations.md#belt_warmup) pro rozhýbání řemenů po napnutí. Je dostupné v sekci kalibrací ve Fluidd a Mainsailu.
* Z-Mod Printer Agent 0.1.15 přiřazuje uživatelské předvolby filamentu ke cívkám podle ID ve Spoolmanu. V OrcaSliceru 2.5.4 je nejprve nutné filamenty synchronizovat ručně.
* Z-Mod Printer Agent 0.1.16 při registraci žádá o oprávnění OrcaSlicer tools v sestaveních, která toto API podporují.
* Fluidd 1.39.0: dialog výběru cívek AFC se před tiskem otevře i v případě, že metadata souboru ještě nejsou načtena.
* Fluidd 1.39.0: seznam souborů je rozdělen na stránky, ve výchozím nastavení po 50 souborech.
* Fluidd 1.39.0: opraveno nahrávání a stahování souborů při povinném přihlášení do Moonrakeru.
* Moonraker: skripty volající příkazy Klipperu přes HTTP musí používat `POST`. Dotazy na stav nadále podporují `GET`.

### Verze 1.7.8
18.12.2026

#### Hlavní novinky

* **Přidán [Spaghetti](Plugin.md#spaghetti) – lokální detekce vad tisku s automatickou pauzou a výběrem Standard/Light (nejméně 200 MiB RAM).**
* **Vytvořen experimentální [Z-Mod Printer Agent](OrcaSlicer.md) pro OrcaSlicer: [automatické nastavení G-code](OrcaSlicer.md#automatické-nastavení-g-code), [odesílání tisku a přiřazení filamentů](OrcaSlicer.md#tisk), [ovládání tiskárny](OrcaSlicer.md#ovládání-tiskárny).**
* **Přidán příkaz [CANCEL](Main.md#cancel) na novém Klipperu: okamžité vypnutí ohřevů, zrušení čekání na teplotu, přípravy tisku, tisku a měření mapy podložky. Tlačítka pro zrušení ve Fluidd, Mainsail a GuppyScreen používají nový mechanismus.**
* **Přepracováno obnovení tisku po výpadku napájení (`ZRESTORE`), včetně obnovení nástroje a výšky.**
* **Rychlejší kontrola MD5 pro G-code a 3MF, při zapnuté kontrole i při opakovaném tisku rozbalených úloh 3MF.**
* **Rychlý KAMP načítá hranice první vrstvy z metadat 3MF nebo z řádku `ZMOD_BOUNDS` v hlavičce G-code bez procházení celého souboru.**
* **C5 / C5 Pro: Experimentální [rozšíření eMMC](System.md#expand_emmc) od 10 GB (`EXPAND_EMMC`).**
* **C5 / C5 Pro: Přidána kalibrace parkovacích poloh extruderů (`CALIBRATE_DOCK`), dostupná také na kartě Tune v GuppyScreen.**
* **AD5X: Přidán [test objemu proplachu při změně barvy](AD5X.md#ifs_purge_test) (`IFS_PURGE_TEST`).**

#### Z-Mod

* Podpora původního firmwaru 2.0.2 (C5 / C5 Pro).
* Opraveno spuštění přehrávání MIDI na tiskárnách s neplatným odkazem na knihovnu.
* AD5X / C5 / C5 Pro: Opravena výška tónů při přehrávání MIDI.
* Opravena chyba při spuštění Klipperu způsobená zbylým odkazem na konfiguraci po přerušeném odebrání pluginu.
* AD5M / AD5M Pro / AD5X: Z-offset upravený ze Z-Mod během tisku se uloží na nativní obrazovku při [LOAD_ZOFFSET=1](Global.md#load_zoffset), zapnutém režimu LAN a nulové dočasné automatické korekci offsetu.
* Opraven výběr formátu obrazu USB kamery při použití uStreameru.
* C5 / C5 Pro: Příkazy `M141` a `M191` ovládají ohřev komory při vypnuté původní obrazovce. Parametr `R` příkazu `M191` nastavuje minimální teplotu komory pro pokračování tisku.
* Opravena kontrola mapy podložky a zpracování parametrů `START_PRINT`.
* Opraveno odložené parkování a rychlost návratu při obnovení tisku.
* Opraveno obnovení limitů pohybu a hodnoty Pressure Advance.
* C5 / C5 Pro: Zrušení dialogu kalibrace extruderů už nevypíná snímače pohybu filamentu.
* Po úvodní přípravě probíhají delší kroky spuštění tisku na pozadí. Čekající spuštění lze zrušit.
* Již rozbalenou úlohu 3MF lze spustit i pokud místní služba Moonraker odmítne spojení.
* Pluginy mohou při zrušení tisku spustit akce před zaparkováním pomocí háčku `_BEFORE_CANCEL_PRINT`.
* C5 / C5 Pro: Vlastní barvy palety jsou dostupné při vypnuté původní obrazovce a již nebrání jejímu spuštění.
* C5 / C5 Pro: Po neúspěšném nasazení nástroje se při obnovení tisku obnoví aktivní objekt.
* Odstraněn parametr `SKIP_LEVELING` z `START_PRINT`.

#### Klipper

* AD5M / AD5M Pro / AD5X: Chyby šablon `delayed_gcode` se zobrazují v konzoli.
* AD5M / AD5M Pro / AD5X: Při chybě během přípravy návratu do výchozí polohy se uvolní již aktivované koncové spínače.
* C5 Pro: Opraveno zpracování dlouhých intervalů mezi kroky a prodlužování synchronizace koncových spínačů (TRSYNC).
* C5 Pro: Omezeno opakované zpracování při odběru stejných stavových údajů Klipperu více klienty.
* C5 / C5 Pro: Při přeskakování vyloučeného objektu se opakované příkazy ventilátorů slučují, aby se nepřetížila fronta MCU.

#### GuppyScreen

* Změna doby vypnutí displeje se použije ihned. Volba `None` časovač vypne.
* AD5X / C5 Pro: Přiřazení cívek ze [Spoolmanu](Spoolman.md) prázdným slotům ve Fluidd a GuppyScreen, včetně zadání ID.
* Větší tlačítka a položky výběru slotu v okně Spoolmanu.
* Záporný zbývající čas na obrazovce tisku a v minipanelu ukazuje, o kolik tisk překročil odhadovanou dobu.
* U tiskáren s jedním světlem ikona na hlavní obrazovce ukazuje jeho stav a umožňuje jej klepnutím zapnout nebo vypnout s uloženým jasem.
* Mapu vyloučení objektů lze otevřít klepnutím na rámeček náhledu i u úlohy bez náhledu.

#### Moonraker

* Opravena chyba odběru stavových údajů Klipperu při připojení během jeho spouštění.
* Opraveno mizení náhledů při aktualizaci metadat během opakovaného tisku souborů 3MF.
* AD5M / AD5M Pro: Moonraker načte metadata aktuálního souboru G-code během tisku nebo pozastavení i při vypnutém sledování souborů.

#### Orca FF

* AD5X / C5 / C5 Pro: OrcaSlicer dostává přesné barvy cívek ze Spoolmanu/AFC pro automatické přiřazení filamentu.

#### Fluidd

* Panel AFC zobrazuje barvy vícebarevného filamentu ze Spoolmanu.
* Opraveno obnovení rozhraní po restartu Klipperu ([#2081](https://github.com/fluidd-core/fluidd/pull/2081)).
* Vytížení CPU se počítá ze skutečného intervalu mezi měřeními Klipperu.
* Opraveno obnovení komponent při vypnutých aktualizacích ([#2089](https://github.com/fluidd-core/fluidd/pull/2089)).
* Opraveno zrušení výběru cívky AFC ([#2090](https://github.com/fluidd-core/fluidd/pull/2090)).

#### Mainsail

* Automatické přiřazení slotů AFC před tiskem zohledňuje materiál, zbývající filament a podobnost barev v celém přiřazení.
* Panel AFC zobrazuje barvy vícebarevného filamentu na cívkách.

#### OrcaSlicer

* Opraveno upozornění „Plugin Not Identified“ při ukládání projektu se Z-Mod Printer Agent v OrcaSliceru 2.6.
* `Configure Z-Mod G-code` nastaví G-code profilu tiskárny a po potvrzení povolí odesílání souborů 3MF.
* Při odesílání G-code nebo 3MF doplní Z-Mod Printer Agent chybějící údaje o barvách a kontrolní součty MD5.
* Z-Mod Printer Agent respektuje nastavení odesílání 3MF v profilu tiskárny.
* Spuštění tisku a ovládací příkazy už při čekání na odpověď tiskárny neblokují rozhraní OrcaSliceru.
* AD5X / C5 / C5 Pro: Materiál a barvu fyzických slotů lze měnit z OrcaSliceru, pokud slot nemá přiřazenou cívku ze Spoolmanu.

* V oficiálním OrcaSliceru 2.6.0: úplné hranice první vrstvy v metadatech 3MF včetně podpor, skirtu, brimu a čisticí věže pro KAMP a čištění trysky bez pluginu ([#17719](https://github.com/OrcaSlicer/OrcaSlicer/pull/17719)).
* Opraveny hranice první vrstvy seskupených objektů ([#17885](https://github.com/OrcaSlicer/OrcaSlicer/pull/17885)).
* Podpora adresářů pro nahrávání v dialozích agentů ([#18225](https://github.com/OrcaSlicer/OrcaSlicer/pull/18225)).
* Opraven dialog přiřazení filamentu pro agenty s jedním logickým extruderem ([#18224](https://github.com/OrcaSlicer/OrcaSlicer/pull/18224)).
* Vestavěný agent Moonraker spouští tisk přes `/printer/print/start`, včetně přípravy 3MF na tiskárně ([#18247](https://github.com/OrcaSlicer/OrcaSlicer/pull/18247)).
* Aktuální teplota komory u C5 / C5 Pro a skrytí externí cívky u C5 / C5 Pro a AD5X s IFS ([#18248](https://github.com/OrcaSlicer/OrcaSlicer/pull/18248)).
* Opraven výběr materiálu cívek pro agenty třetích stran, včetně trysek 0,25 mm ([#18259](https://github.com/OrcaSlicer/OrcaSlicer/pull/18259)).

#### Dokumentace

* Bloky kódu mají tlačítko pro kopírování.

### Verze 1.7.7
01.12.2026

#### Z-Mod

* Podpora původního firmwaru 5.2.0 (AD5M / AD5M Pro) a 2.0.1 (C5 / C5 Pro).
* Opraven start tisku 3MF. Tisk se spustí po aktualizaci metadat.
* Opraveny pohyby při pauze, výměně filamentu a čištění trysky. Opakovaný příkaz `PAUSE` se ignoruje.
* C5 / C5 Pro: Přidáno automatické zotavení po chybě při parkování extruderu.
* C5 Pro: Opraveno vynulování Z-offsetu pro právě nasazený extruder.
* C5 / C5 Pro: Opraveno řízení snímačů pohybu filamentu při proplachování, kalibraci PA, ručním nasazení extruderu a obnovení tisku.
* AD5X: Automatické zavádění filamentu se během tisku již nespouští.
* AD5X / C5 Pro: Seznam souborů a náhledy G-code se aktualizují automaticky.
* AD5M / AD5M Pro: Přidána alternativní obrazovka Rivet (`DISPLAY_OFF RIVET=1`).
* C5 / C5 Pro: Zrychlena kalibrace Auto PA a zlepšeno obnovení nastavení po kalibraci.
* C5 / C5 Pro: Přidáno nastavení [`RESTORE_T_ACCEL`](Global.md#restore_t_accel) pro obnovení zrychlení po výměně filamentu.
* C5 / C5 Pro: Při vypnuté původní obrazovce lze nastavit [rychlost a zrychlení výměny nástroje](C5PRO.md#zmod_color) i rychlost návratu v osách XY.
* AD5X / C5 Pro: AFC považuje neznámý typ filamentu `?` za PLA. Parametr [`AFC_RESET`](Global.md#afc_reset) určuje, kdy se přiřazení resetují.
* C5 Pro: Přidán parametr `AUTOINSERT` pro řízení automatického zavádění filamentu.
* C5 Pro: Přidán parametr `TEMP_WAIT` do `T_IN_ZCOLOR`.
* Nabídka `PLUGINS` nyní nedovolí aktivovat vzájemně nekompatibilní pluginy. QuickSwap a NoPoop lze používat společně.
* Opraveno zpracování souborů kalibrace Input Shaper.
* AD5M / AD5X: `UPDATE_MCU` přijímá `FORCE=native`, `FORCE=new` i dosavadní číselné hodnoty.
* Opraveno nastavení časového pásma pomocí `SET_TIMEZONE` v hostitelském systému i v prostředí Z-Mod.
* Opravena kontrola klíčů SSH a jejich zobrazení v `ZLINK`.
* Plugin `recommend` se automaticky přidává do správce aktualizací.

#### Klipper

* AD5M / AD5X: Přechod z Klipperu 13 na 14. Nastavení `klipper13` se automaticky převede na `klippernew`.
* AD5M / AD5X: Zvětšen buffer plánování pohybu pro snížení rizika chyb `Timer too close`.
* AD5M / AD5X / C5 Pro: Zvýšena časová rezerva při homingu a sondování. Opraveno ovládání LED a ventilátorů po prodlevách systému.
* AD5M / AD5X: Opraven start desek s N32G455. Při spuštění Klipper automaticky obnoví MCU, pokud zůstala ve stavu shutdown.
* C5 Pro: Opraveno zamrznutí při ztrátě spojení s MCU.
* C5 Pro: Při selhání inicializace homingu se uvolní již aktivované koncové spínače.
* AD5X: Zlepšeno zpracování G-code přes `virtual_sdcard` a opraven výběr verze pro Klipper 14.
* C5 / C5 Pro: Opravena a zrychlena výchozí kalibrace VFA, zlepšeno zotavení po chybách a do Fluidd přidány [grafy vibrací (`VFA_GRAPH`)](C5PRO.md#vfa_graph). Volitelně lze použít [algoritmus OpenCreator](vfa.md).
* C5 / C5 Pro: [Dočasné vypnutí kompenzace VFA](C5PRO.md#vfa_settings).
* C5 Pro: Nové shapery Klipperu (`KLIPPER_C5`) jsou ve výchozím nastavení zapnuté.
* AD5M / AD5M Pro / AD5X: Přidána experimentální automatická kalibrace PA bez tisku testovacího modelu (`TEST_PA`, `TEST_PA_EMPTY`). Výsledek je nutné ověřit a nepoužije se automaticky. Na AD5M / AD5M Pro je nutné ručně ověřit přítomnost filamentu v extruderu.
* C5 Pro: Opraven výpočet koeficientů PID při `PID_CALIBRATE`.
* C5 Pro: Chyby maker zobrazují řádek a příčinu. Opraven zápis do logu po odpojení MCU.
* C5 Pro: Opravena zobrazovaná rychlost v Motion Report po ukončení pohybu.

#### GuppyScreen

* Zakázány nebezpečné akce během tisku a pauzy; tlačítko Pokračovat je chráněno před opakovanými stisky.
* Na AD5M klesla spotřeba paměti GuppyScreen z 12 504 na 6 220 KB RSS (−50 % oproti Z-Mod 1.5.1).
* Omezeno překreslování rozhraní během tisku.
* Přepracována navigace a hlavní obrazovky. Stop je stále vidět, Home zobrazuje hodiny a dlaždice senzorů a Print nabízí přístup k souborům a odhad zbývajícího času.
* AD5X: Opravena detekce kanálů IFS a zavádění, vysouvání filamentu a ColdPull přes jediný fyzický extruder T0. T0–T3 zobrazují skutečný stav IFS; kanály se ovládají přes COLOR.
* Opraveno zachování režimu absolutních a relativních souřadnic při ručním pohybu.
* Opraveny chyby náhledů a metadat souborů i zobrazení teploty aktivního extruderu na AD5X.
* Mapa vyloučení objektů se automaticky přizpůsobí, podporuje zoom a posun jedním prstem a zvýrazňuje aktuální i vyloučené objekty. Potvrzení lze vypnout.
* Vylepšeno ovládání extruderů a zvětšeny indikátory kanálů IFS na AD5X.
* Jednotné zobrazení barev filamentu na obrazovkách Home, Extrude a PID. Barevné proužky vždy ukazují barvu filamentu, barvy teplotních grafů lze nastavit.
* Upraveny posuvníky ventilátorů, zrychlení, retrakce a osvětlení. Na jednu obrazovku se vejde až pět ventilátorů.
* Upraveny teplotní grafy: tečkovaná mřížka, nastavitelná teplotní stupnice a větší graf PID.
* AD5M Pro / C5 Pro: Ovládání cirkulace vzduchu přesunuto na obrazovku ventilátorů; aktivní režim je zvýrazněn.
* Zjednodušeny obrazovky Fine Tune, Retract a Limits. Přidána volba kroku a reset Z-offsetu a PA.
* Seřízení šroubů je na obrazovce Bed Mesh. U každého šroubu je vidět směr a velikost otočení.
* Přidáno mazání souborů G-code s potvrzením, včetně podsložek.
* C5 Pro: Přidána dlaždice „Vyjmout“ pro sejmutí extruderu z vozíku.
* Obnoveno šest barevných motivů rozhraní.
* Opraveny překlady popisků, jednotek a názvů senzorů.

#### Moonraker

* Procházení souborů již neblokuje smyčku událostí Moonrakeru. Služební a dočasné adresáře jsou z procházení vyloučeny. Opraveny chyby při odstraňování souborů nebo adresářů během procházení.
* Opraveno určování odhadované doby tisku z G-code.
* GuppyScreen se po aktualizaci automaticky restartuje. Nový parametr `post_update_gcode` spustí makro po aktualizaci webové komponenty.

#### Orca FF

* Spotřeba paměti `orca_ff` klesla u všech modelů ze 17 na 2 MB.

#### Fluidd

* Aktualizováno na verzi 1.38.1.

#### OrcaSlicer

* Opraveno nahrávání souborů s ruskými a dalšími ne-ASCII znaky v názvu přes místní API Flashforge [#17254](https://github.com/OrcaSlicer/OrcaSlicer/pull/17254).
* Přidán přepínač kalibrace průtoku před tiskem na Creator 5 / 5 Pro [#17237](https://github.com/OrcaSlicer/OrcaSlicer/pull/17237).

#### Dokumentace

* Kompletní příručka Z-Mod je k dispozici ke stažení ve formátu PDF ve čtyřech jazycích.

**Děkujeme všem, kteří přispěli k vývoji Z-Mod 1.7.7:**

* @mlengle
* @DIEHARDave
* @lDOCI
* @Marzipanschwein
* @Lexapskov
* @ninjamida

Zvláštní poděkování @mlengle za nové rozhraní GuppyScreen.

### Verze 1.7.6
11.11.2026

* AD5X / Creator 5 / Creator 5 Pro: nový globální parametr [ORCA_FF](/cs/Global/#orca_ff) — emulátor nativní obrazovky. Cívky pro barvy se vybírají přímo ve sliceru při odeslání k tisku, ne v nabídce Fluidd. Funguje i s Flash Studiem (typ hostitele `FlashForge`)
* AD5X / Creator 5 Pro: [synchronizace filamentu s OrcaSlicerem](/cs/AD5X/#synchronizace-filamentu-s-orcaslicerem) — sloty se publikují do Moonrakeru (parametr `orca_lanes`), tlačítko „Synchronizovat filament“ přebírá barvy a typy filamentu; v OrcaSliceru je nutný agent `Moonraker`
* AD5X / Creator 5 Pro: [panel AFC](/cs/Global/#afc) je zabudován do Z-Mod: sloty, barva, typ a cívky Spoolman ve Fluidd a Mainsail, okno výběru lane před tiskem. Plugin zmod_afclite byl odstraněn, jeho nastavení, cívky a hmotnosti se převedou automaticky. Děkujeme @DIEHARDave za plugin zmod_afclite a opravy panelu
* AD5M / AD5M Pro: [zrychlení eMMC](/cs/FAQ/#zrychlení-emmc-na-ad5m--ad5m-pro) — režim HS52 na 50 MHz, čtení zhruba 2krát rychlejší (~11 → ~22 MB/s). Volitelně DDR52 — až ~44 MB/s
* AD5M / AD5M Pro: [+7 MB operační paměti](/cs/FAQ/#paměť-ram-navíc-extra_ram) (extra_ram). Metodu navrhl @mlengle
* Creator 5 / Creator 5 Pro: nový globální parametr [KLIPPER_C5](/cs/Global/#klipper_c5) — shapery z Klipperu 13
* C5Pro: rozsah a počet průchodů [Auto PA](/cs/C5PRO/#vytvoření-sítě-podložky-a-auto-pa) lze nastavit (`pa_min`, `pa_max`, `pa_count`)
* Wi-Fi: hlídač spojení, opravena ztráta IPv4 po krátkém výpadku, na AD5M a AD5X vypnuto úsporné řízení napájení adaptéru. Autor @mlengle
* Kamera: vlastní mjpg-streamer pro všechny tiskárny. Autor @mlengle
* Přenos obrazovky tiskárny nyní funguje i na AD5M / AD5M Pro
* Z-Mod: nabídka [PLUGINS](/cs/Global/#plugins) ve 12 jazycích
* AD5M / AD5M Pro: plugin [telegram_notify](https://github.com/mlengle/telegram_notify) v katalogu pluginů. Autor @mlengle
* HelixScreen: uživatelské soubory se zachovají při aktualizacích Moonrakeru. Autor Preston Brown
* Z-Mod: KAMP — rychlost přejezdů v Line_Purge a Smart_Park lze nastavit (`variable_travel_speed`), ve výchozím stavu je poloviční
* Z-Mod: limity rychlosti, zrychlení a SCV se ukládají na začátku START_PRINT a na konci se obnovují (dříve jen u Creator 5 Pro)
* Z-Mod: [_USER_PREPARE_PRINT](/cs/Main/#_user_prepare_print) a `_PREPARE_PRINT` dostávají parametry volání
* Z-Mod: v prostředí Z-Mod je dostupný příkaz `ping`
* Z-Mod: 3MF — opraveno určení podložky pro AD5M, AD5X a Creator 5, u souborů jiných než 3MF se číslo podložky ignoruje
* AD5X: podpora firmwaru 3.1.8
* Odstraněno makro MF_GCODE
* Opravy chyb

### Verze 1.7.5
28.10.2026

* Z-Mod: Podpora formátu 3MF
* Z-Mod: Při tisku 3MF probíhá přiřazení barev okamžitě — [preprocesor](/cs/Global/#force_md5) už není potřeba
* Z-Mod: Rychlý KAMP — zapíná se automaticky a funguje bez pomalého vylučování objektů. U 3MF jsou data pro KAMP k dispozici okamžitě, u G-code po prohledání souboru
* C5Pro: Podpora až 100 barev v souboru s přiřazením ke 4 extruderům
* Nové makro [PLUGINS](/cs/Global/#plugins) — nabídka správy pluginů
* Nové makro [_USER_PREPARE_PRINT](/cs/Main/#_user_prepare_print) — volá se před odesláním souboru k tisku
* Nový globální parametr [PURGE_ALL_EXTRUDERS](/cs/Global/#purge_all_extruders) — profouknutí všech použitých extruderů při startu tisku
* Nový globální parametr [UNUSED_EXTRUDERS_OFF_TIME](/cs/Global/#unused_extruders_off_time) — vypnutí ohřevu nečinných extruderů po nastavené době
* Telegram bot podpory [@zmod_help_bot](https://t.me/zmod_help_bot) nyní využívá AI
* Fluidd: Podpora 3MF
* Mainsail: Podpora 3MF
* Moonraker: Podpora 3MF
* Opravy chyb

**Změny přijaté do hlavních projektů:**

* Fluidd: seskupování akčních tlačítek v dialozích prompt [#1977](https://github.com/fluidd-core/fluidd/pull/1977)
* Mainsail: podpora HEX barev ve třetím parametru prompt maker, společně s @function3d [#2687](https://github.com/mainsail-crew/mainsail/pull/2687)
* OrcaSlicer (bude ve verzi 2.5.0, nyní v betě):
    * Tolerance zjednodušení obrysů vylučovaných objektů je nyní uživatelským nastavením [#16503](https://github.com/OrcaSlicer/OrcaSlicer/pull/16503)
    * Pro AD5M/AD5M Pro, AD5X, Creator 5 / 5 Pro nastavena tolerance 0.2 mm — méně bodů obrysu, více objektů na podložce bez chyby „Timer too close“ [#16687](https://github.com/OrcaSlicer/OrcaSlicer/pull/16687)
    * Skripty postprocesingu se aplikují na G-code uvnitř .gcode.3mf [#16464](https://github.com/OrcaSlicer/OrcaSlicer/pull/16464)
    * Opraven posun bbox první vrstvy v plate_N.json na všech podložkách kromě první [#16860](https://github.com/OrcaSlicer/OrcaSlicer/pull/16860)

### Verze 1.7.4
24.09.2026 

* C5Pro: Funguje vše, co na AD5X, kromě Klipperu 13 
* C5Pro: Přidán režim bez nativní obrazovky 
* C5Pro: Přidány kalibrace: extruderů, VFA 
* C5Pro: Streamování obrazovky tiskárny 
* AD5X: Streamování obrazovky tiskárny 
* GuppyScreen: Podpora pro více extruderů

### Verze 1.7.3
09.09.2026

* Alfa podpora Creator 5 / Creator 5 Pro (bez podpory režimu bez nativní obrazovky a Klipperu 13, ne všechna makra otestována)
* AD5M: Podpora pro nativní firmware 5.1.9
* AD5X: Zrychlení cyklu dotazování od @ninjamida

### Verze 1.7.2
16.08.2026

* Aktualizovány Fluidd/Mainsail/Klipper


### Verze 1.7.1
14.05.2026

* Aktualizovány Fluidd/Mainsail/Klipper
* Automatické obnovení konfigurace GuppyScreen, pokud ji uživatel smaže
* Ochrana Klipperu před OOM-killerem
* Výpis událostí načtení/vymazání `BED_MESH` do konzole
* Zápis `dmesg` do archivu konfigurace
* Oprava funkce Wi-Fi
* Indikace `SAVE_CONFIG...` při ukládání
* Kontrola zaseknutí tenzometrů
* Snížení podložky o 5 mm při pozastavení z nativní obrazovky
* Makro `IP` – výpis IP adresy do konzole po spuštění
* Rebranding: `ZMOD` → `Z-Mod`

### Verze 1.7.0
15.03.2026

* Aktualizovány Fluidd/Mainsail/Klipper
* [NoPoop 2](/cs/AD5X/#čištění-řízené-slicerem-slicer-controlled-purge) od @ninjamida
* HelixScreen - alternativní obrazovka. (`ENABLE_EXTRA_PLUGINS`, `DISPLAY_OFF HELIX=1`)
* Na vydání této verze se významně podílel @xyzroe

### Verze 1.6.6
27.01.2026

* Aktualizovány Fluidd/Mainsail/Klipper
* Aktualizace pro Klipper, Fluidd, Mainsail a Moonraker jsou nezávislé na aktualizacích modu

### Verze 1.6.5
14.01.2026

* Aktualizovány Fluidd/Mainsail/Klipper
* Jsou k dispozici další nastavení kamery
* Automatické ladění Z-offsetu

### Verze 1.6.4
11.12.2025

* Jednodušší nastavení a použití
* Aktualizace Fluidd/Mainsail/Klipper
* Plugin notify
* Odstraněno praskání IFS

### Verze 1.6.3
25.11.2025 — Z-Mod slaví první rok!

* [zmod.link](https://zmod.link/link/) | [ZLINK](/cs/Zmod/#zlink) — vzdálený přístup k tiskárně přes cloud
* Makro [SCREEN](/cs/System/#screen) — pořízení snímku obrazovky tiskárny
* Makro [LOAD_ZOFFSET_NATIVE](/cs/Calibrations/#load_zoffset_native) — přenos nastavení Z-offsetu z nativní obrazovky do režimu bez nativní obrazovky
* [AD5X](AD5X.md): Přidán globální parametr [REMOVE_FILAMENT](/cs/Global/#remove_filament) — vysunutí filamentu po dokončení tisku
* Přidán [plugin doporučených nastavení](https://github.com/ghzserg/recommend)
* Přidána podpora českého jazyka
* Implementována kontrola verze MCU pro Klipper 13
* [AD5X](AD5X.md): Přidáno tlačítko pro měření sítě podložky
* [AD5X](AD5X.md): Opravy pro Klipper 13
* [AD5X](AD5X.md): Vylepšení čištění trysky
* [AD5X](AD5X.md): Odstraněno praskání IFS
* `CAMERA_ON VIDEO=video99` — test všech dostupných kamer
* Kontrola aktualizací po dokončení tisku
* Při měření sítě podložky přes Fluidd/Mainsail se tenzometry vynulují — ale uživatel musí předem ručně vyčistit trysku a předehřát podložku
* Opraven `PURGE_LINE` — již netiskne přes podpory
* Opraven náraz do okraje při opakovaném tisku
* Opraveno zobrazení tenzometrů — zabraňuje absurdním hodnotám v řádech tun
* Opraveno vypínání ventilátoru komory po dokončení tisku
* Opraveno zobrazení zbývajícího času v GuppyScreen pro jiné než ruské lokalizace

### Verze 1.6.2
27.10.2025

* [Podpora pluginů](/cs/Plugin/)
* [Plugin g28_tenz](https://github.com/ghzserg/g28_tenz) - Parkování osy Z pomocí tenzometrů
* [Plugin bambufy](https://github.com/function3d/bambufy) - Kompatibilní s Bambu Studio a Orca Slicer, zlepšuje správu čisticí věže, poskytuje přesné odhady času a spotřeby materiálu, snižuje odpad, podporuje rychlé změny barev a nabízí pokročilé funkce tisku. Od @function3d
* [Plugin nopoop](https://github.com/ghzserg/nopoop) - Maximální snížení odpadu od @ninjamida
* Fluidd: Podpora barev
* Mainsail: Podpora barev od @function3d, opraveny chyby 404 po obnovení
* Guppy: Podpora barev. Opravena integrace HA.
* Přidáno automatické připojování flash disků při práci s Guppy
* Přidána možnost zapnout [Wi-Fi](/cs/Global/#wifi) přímo bez nativní obrazovky
* [AD5X](AD5X.md): Vyřešeny problémy s odpadním košem a řezáním filamentu v nových revizích
* [AD5X](AD5X.md): Podpora barev při obnovení tisku
* [AD5X](AD5X.md): Možnost vytvářet [vlastní typy filamentů a barev](AD5X.md#7-přidat-nebo-odebrat-typy-filamentů) při práci bez nativní obrazovky
* Aktualizovány Klipper a Moonraker
* Přidána podpora pro ens160.py od @minicx
* Přidán portugalský jazyk
* Opravy chyb
* Vylepšená kompatibilita s nejnovějšími verzemi nativního firmwaru

### Verze 1.6.1
06.09.2025

- [AD5X](AD5X.md) - Podpora Klipperu 13. [UPDATE_MCU](/cs/System/#update_mcu)
- [AD5X](AD5X.md) - Teplotní senzor v hlavě
- [AD5X](AD5X.md) - Práce bez nativní obrazovky. IFS plně funguje, s nastavitelným množstvím proplachu
- Drobné opravy

### Verze 1.6.0
14.08.2025

- AD5M - Podpora Klipperu 13. [UPDATE_MCU](/cs/System/#update_mcu)
- AD5M - Teplotní senzor v hlavě
- Drobné opravy

Díky za podporu MCU: [@darksimpson](https://github.com/darksimpson)

Díky za podporu tenzometrů: [@minicx](https://github.com/loss-and-quick/)

### Verze 1.5.4
28.06.2025

- AD5X - zvuk funguje
- AD5X - tenzometry a kontrola nárazu trysky do podložky fungují
- AD5X - Telegram bot funguje
- AD5X - senzor přítomnosti filamentu funguje
- AD5X - kalibrace PID podložky funguje
- AD5X - obnoveno čištění trysky při měření sítě podložky
- AD5X - testován provoz modu na firmwaru 1.0.9, 1.1.0, 1.1.1
- AD5X - vytvořen [flash disk instalující verzi obrazovky 1.0.7 a všechny ostatní moduly verze 1.1.1](/cs/Native_FW/)
- AD5X - vytvořen [flash disk pro resetování tiskárny do továrního nastavení](/cs/Native_FW/)
- AD5X - vytvořen [flash disk pro aktivaci modu po aktualizaci nativního firmwaru](/cs/Native_FW/)

### Verze 1.5.3
03.06.2025

* Opravena chyba Klipperu [#119](https://github.com/ghzserg/zmod/issues/119), kvůli které bylo nutné se v názvech objektů vyhýbat nelatinkovým znakům
* Kontrola trysky je nyní aktivní i při tisku z obrazovky
* Drobné kosmetické opravy

### Verze 1.5.2
15.05.2025

* Aktualizace struktury dokumentace díky @TMTYD
* Nové makro RESTORE_TAR_CONFIG
* Oprava zobrazení Guppy
* **AD5X** Oprava chyby HOME
* Aktualizace Moonrakeru
* Změna zrychlení parkování
* CHINA_CLOUD ve výchozím stavu zapnutý

### Verze 1.5.1
23.04.2025

- **AD5X**: podpora firmwaru AD5X-1.0.8-1.0.5-20250418
- **AD5X**: oprava _LINE_PURGE
- **AD5X**: podpora aktualizace MCU IFS
- **AD5X**: oprava MESH_TEST
- **AD5X**: oprava _SMART_PARK
- **AD5X**: oprava driver_fan
- **AD5X**: oprava _HOME
- Kosmetické opravy CHECK_MD5
- chamber_fan vrácen do Moonrakeru
- Oprava vyloučení objektů
- Oprava GuppyScreen pro různé jazyky

### Verze 1.5.0
17.04.2025
Podpora jazyků rozhraní:

- Z-Mod - angličtina, němčina, francouzština, italština, španělština, čínština, japonština, korejština
- GuppyScreen - angličtina, němčina, francouzština, italština, španělština

### Verze 1.4.3
23.03.2025

- Automatická konfigurace webkamery.
- Oznámení při přepínání webových rozhraní.
- **AD5X**: Opraveno rychlé zavírání dialogů.
- **AD5X**: Opraveno parkování.
- Opraven problém s vypínáním obrazovky na novějších revizích tiskárny.

### Verze 1.4.2
19.03.2025

- Vylepšená [detekce kolize trysky](/cs/Global/#nozzle_control) s volitelnou pauzou místo vypnutí. Úkol [#23](https://github.com/ghzserg/zmod/issues/23).
- Kontrola trysky nefunguje na AD5X, viz [#75](https://github.com/ghzserg/zmod/discussions/75#discussion-8196449)
- Vylepšená funkce kontroly systému.
- Aktualizované barevné schéma Fluidd.
- Přidán globální parametr [SAVE_MOONRAKER](/cs/Global/#save_moonraker) - umožňuje vlastní rozložení tlačítek maker.
- **AD5X**: Funguje GuppyScreen.
- **AD5X**: Nové makro [COLOR](/cs/Filament/#color) - správa typu a barvy plastu, zavádění a vysouvání filamentu z barevných cívek.
- Změněn algoritmus testování podložky před tiskem, nový globální parametr [MESH_TEST](/cs/Global/#mesh_test).
- Opraveno:
    - [#13](https://github.com/ghzserg/zmod/issues/13) (Tisk ve vzduchu po KAMP).
    - [#14](https://github.com/ghzserg/zmod/issues/14) (Obnovení tisku na nativní obrazovce).
    - [#31](https://github.com/ghzserg/zmod/issues/31) (Zamrzání GuppyScreen).
    - [#25](https://github.com/ghzserg/zmod/issues/25) (AD5X. Nesprávně funguje kalibrace podložky).
    - [#26](https://github.com/ghzserg/zmod/issues/26) (AD5X. Chybí spektrogram řemenů).
    - [#27](https://github.com/ghzserg/zmod/issues/27) (AD5X. Chyba instalátoru).

### Verze 1.4.1
09.03.2025

- Při instalaci Z-Mod se kontroluje MD5 součet rozbalených souborů. Tiskárna při kopírování souborů z flash disku do souborového systému občas soubory poškodí.
- Makro CHECK_SYSTEM nově obsahuje vlastní kontrolu systému
- Na verzi Pro funguje tlačítko vypnutí
- Lze použít i jiné než MJPEG kamery
- Alfa podpora FF5X:
  Známé zvláštnosti:

  - Není Entware, proto nefungují NEW_SAVE_CONFIG a CLOSE_DIALOGS
  - Nehraje hudba
  - Není kalibrace PID podložky, protože podložka není řízena PID
  - Při aktivaci kamery uveďte VIDEO3
  - Nejsou tenzometry, a proto chybí ochrana podložky a reset tenzometrů.
  - Není senzor pohybu filamentu dostupný z Klipperu

### Verze 1.4.0
04.03.2025

- Aktualizace Moonraker, Fluidd, Python
- [Obnovení tisku po výpadku napájení](/cs/Zmod/#zrestore)
- [Spektrogram řemenů](/cs/Macros/#belts_shaper_calibration)
- Kontrola vložené desky: ověřuje, že síť podložky přibližně odpovídá aktuálně vložené desce
- Podpora [senzoru pohybu filamentu](/cs/Global/#motion_sensor)
- GuppyScreen: vylučování objektů, výpis chyb, retrakce z firmwaru, kalibrace PID, reset hmotnosti, podpora FF5M Pro
- Spuštění makra v [další vrstvě](/cs/Macros/#set_pause_next_layer) nebo [v konkrétní vrstvě](/cs/Macros/#set_pause_at_layer)
- Logování všech zpráv nativní obrazovky v Klipperu a odpovědí na ně
- Změněn algoritmus kalibrace shaperů, grafy shaperů zohledňují SCV
- Makro MUTE - vypnutí zvuku do restartu
- Nový parametr - [doba vypnutí nativní obrazovky](/cs/Global/#display_off_timeout)
- Nový soubor `mod_data/power_off.sh` - umožňuje psát kód, který se spustí při vypnutí tiskárny
- Při použití KAMP je zapnuto chytré parkování
- Opraveno odstranění, vypnutí a úplné odstranění modu
- Opraveno předčištění
- Opravena kontrola nárazu trysky do podložky. Funguje pouze během tisku.
- Opraven pohyb hlavy tlačítky ve Fluidd/GuppyScreen
- Opravena pauza v režimu bez nativní obrazovky
- Opraveno KAMP

### Verze 1.3.1

- Vylepšení GuppyScreen: COLDPULL, ovládání PID, retrakce z firmwaru, kalibrace shaperů, kalibrace řemenů, kosmetické opravy
- Kontrola trysky nyní funguje pouze při tisku
- BELTS_SHAPER_CALIBRATION
- Vylepšený režim bez nativní obrazovky
- Vylepšené pomalé zavírání oken a NEW_SAVE_CONFIG

### Verze 1.3.0
08.02.2025

- Podpora [GuppyScreen](/cs/System/#display_off)
- Klipper 12, [v testovacím režimu](/cs/Macros/#update_mcu) (ve výchozím stavu vypnutý). Nefunguje v něm: ohřev extruderu, teplota extruderu, váhy.
- SSH klient a SSH server `dropbear` nahrazeny aktuální verzí.
- `mjpg_streamer` nahrazen verzí s patchem od Alexandra, která snižuje spotřebu paměti 2-4krát.
- Opraveno vylučování objektů od Igor Polunovskiy (nyní se zohledňují podpory).
- Grafy shaperů zohledňují SCV ([square_corner_velocity](https://www.klipper3d.org/Config_Reference.html#printer)) [FIX_SCV](/cs/Global/#fix_scv).
- [CHECK_SYSTEM](/cs/System/#check_system) - přidána kontrola oprávnění souborů a adresářů, kontrola odkazů a obnova.
- Odstraněno makro SOFT_REMOVE.
- Aktualizace Moonraker, Fluidd, Mainsail

### Verze 1.1.2
03.02.2025

- Nové makro [CHECK_SYSTEM](/cs/System/#check_system) - kontrola operačního systému tiskárny na poškozené soubory.
- Nové makro [NOZZLE_CONTROL](/cs/Global/#nozzle_control) - nouzové vypnutí tiskárny při odtržení dílu nebo nárazu trysky do podložky.
- Nové makro [UPDATE_MCU](/cs/Macros/#update_mcu) - aktualizace MCU tiskárny.
- Nový globální příznak [NICE](/cs/Global/#nice) - priorita procesu Klipper, 1 - nejnižší, 40 - nejvyšší (20).
- Nový globální příznak [FIX_E0011](/cs/Global/#fix_e0011) - oprava chyby E0011 a také `Communication timeout during homing`
- Vyčištění smazaných souborů ze souborového systému tiskárny zrychluje EMMC.
- Spousta drobných oprav

### Verze 1.1.1
24.01.2025

- Opraven problém s pořadím, když se zpětné volání zablokuje v obsluze tlačítek [#6440](https://github.com/Klipper3d/klipper/pull/6440), který našel [Alexander K](https://github.com/drA1ex) - [LOAD_CELL_TARE](/cs/Macros/#load_cell_tare) nyní funguje správně.
- Odstraněny globální parametry: `ALTER_CELL_TARE`, `IGNORE_CELL_TARE`, `CELL_WEIGHT`
- Prodloužen timeout zsend. Vypisují se další zprávy.
- G28 nyní nejdříve zaparkuje Z, potom X a Y
- Nové makro [CAMERA_RESTART](/cs/Macros/#camera_restart) - restart alternativní implementace kamery
- Opraven kód zrušení tisku bez nativní obrazovky
- Implementace EXCLUDE_OBJECT_DEFINE od Igor Polunovskiy
- Při opakovaném tisku se motory nevypínají a tiskárna se nerestartuje, i když je to nastaveno v globálních parametrech
- Makro [TEST_EMMC](/cs/Macros/#test_emmc) vypisuje opotřebení EMMC
- Opraveno vypnutí čínských cloudů

### Verze 1.1.0
15.01.2025

- Aktualizace Moonraker
- Výrazně zrychlené spouštění Moonraker
- Skryto `level_h1`, `level_h2`, `level_h3`, `power_off`, `clear_power_off`, `level_clear`, `check_level_pin_alt`
- Reset tenzometrů v režimu bez nativní obrazovky používá implementaci Igor Polunovskiy
- Reset tenzometrů nyní pouze na nahřáté podložce
- Nový globální parametr `ALTER_CELL_TARE`. Umožňuje obejít chybu resetu tenzometrů.
- Nový globální parametr `CELL_WEIGHT` určuje hmotnost, při které se kalibrace tenzometrů neprovádí
- Nový globální parametr [CHINA_CLOUD](/cs/Global/#china_cloud) - umožňuje vypnout čínské cloudy
- Přepsána aktualizace konfigurace tiskárny
- Na verzi Pro nyní správně fungují ventilátory chlazení. Výchozí úhly 165/105
- Při kalibraci extruderu se nyní nastavuje rychlost ventilátoru
- Čas a časové pásmo v Moonraker nyní odpovídají času Klipperu
- Na kartě `Informace o systému` se zobrazuje verze nativního firmwaru.
- Mod je méně upovídaný

### Verze 1.0.5
13.01.2025

- Do [AUTO_REBOOT](/cs/Global/#auto_reboot) přidán parametr umožňující restart firmwaru
- G28 se v makrech volá jen když je to potřeba
- Algoritmus MD5 byl téměř celý přepsán. Kontrola MD5 nyní funguje odkudkoli a nevyžaduje ohřev podložky ani extruderu
- Vylepšené makro [MEM](/cs/Macros/#mem): nyní vypisuje paměť Moonraker, Klipper, obrazovky a využití SWAP
- Proces Klipper má vyšší prioritu než ostatní procesy
- Globální parametr [PRINT_LEVELING](/cs/Global/#print_leveling) nyní funguje i v režimu bez nativní obrazovky
- Makro [BED_LEVEL_SCREWS_TUNE](/cs/Calibrations/#bed_level_screws_tune) nyní správně používá teplotu
- Makro [TEST_EMMC](/cs/Macros/#test_emmc) umí testovat EMMC, USB flash i RAM.
- Swap lze nyní (ale není nutné) umístit na USB flash
- Makro [CLEAR_EMMC](/cs/System/#clear_emmc) - mazání logů a/nebo GCODE
- Řešení problému [E0017](/cs/Global/#fix_e0017)

### Verze 1.0.4
05.01.2025

- Podpora [retrakce z firmwaru](/cs/FAQ/#co-je-to-firmwarová-retrakce)
- Řešení problému [E0017](/cs/Global/#fix_e0017)
- Automatické zapnutí chlazení driverů při zapnutí motorů. Řeší kalibraci shaperů bez chlazení na stocku.
- Nové makro [TEST_EMMC](/cs/Macros/#test_emmc) - zapíše SIZE MB na EMMC a vypíše rychlost čtení/zápisu.
- Nové makro [CLEAR_EMMC](/cs/System/#clear_emmc) - vyčistí EMMC.
- Automatický [restart bota při práci přes SSH](/cs/Macros/#zssh_on)
- [Automatické mazání](https://github.com/ghzserg/zmod_ff5m/blob/1.4/telegram/docker-compose.yml) videí starších než 10 dní v botovi.
- Nastavení [požadovaného časového pásma](https://github.com/ghzserg/zmod_ff5m/blob/1.4/telegram/docker-compose.yml) v botovi
- Automatický přechod z čištění KAMP [LINE_PURGE](/cs/Global/#clear) na _CLEAR2, pokud nejsou nalezeny objekty
- Opraveno [SKIP_ZMOD](/cs/Macros/#skip_zmod)
- Aktualizace Fluidd/Mainsail už nevyžaduje restart
- Přepnutí z Fluidd na Mainsail už nevyžaduje restart
- Z-Mod upozorní na soubory, které používají oblouky
- Opraven skript `addMD5.sh`
- Opraveno ovládání chlazení driverů v režimu bez nativní obrazovky
- Při startu tiskárny v režimu bez nativní obrazovky se načítá síť podložky `auto`

### Verze 1.0.0
23.12.2024

- Nový systém aktualizací a instalace; téměř všechny aktualizace lze nyní získat přes síť
- Nový parametr makra [CAMERA_ON](/cs/Zmod/#camera_on), VIDEO - video zařízení (video0)

### Verze 0.2.4
21.12.2024

- Z-Mod automaticky hlásí, zda je nutná aktualizace z flash disku - nyní červeně
- Pokud se používá měření sítě podložky nativní obrazovkou (PRINT_LEVELING=1), parametry FORCE_LEVELING, FORCE_KAMP, SKIP_LEVELING, MESH v START_PRINT se ignorují
- Pauza v pravém zadním rohu i při tisku z obrazovky
- Parametr PRECLEAR nyní funguje i při tisku s měřením sítě z obrazovky
- Změněn algoritmus instalace: po úspěšné instalaci už není nutné vyjímat flash disk - tiskárna se sama restartuje a instalační soubor smaže.

### Verze 0.2.3
19.12.2024

- Z-Mod automaticky hlásí, zda je nutná aktualizace z flash disku
- Vylepšené makro [M600](/cs/Macros/#m600) - výměna filamentu s pauzou během tisku
- Vylepšená kontrola MD5 - nyní se zobrazí zpráva, pokud MD5 není nalezen

### Verze 0.2.2
17.12.2024

- Nové makro [FAST_CLOSE_DIALOGS](/cs/Macros/#fast_close_dialogs) - rychlé zavírání dialogů nativní obrazovky. Používá se k zavření okna na konci tisku nebo při jeho zrušení. *Pro rychlé zavírání přejděte na obrazovce tiskárny do "Nastavení" -> "Ikona WiFi" -> "Režim sítě" a zapněte "Pouze místní sítě".* Implementace: @darksimpson
- Nové makro `LEVELING_PRINT_FILE` - tisk souboru s měřením sítě podložky z nativní obrazovky. *Pro LEVELING_PRINT_FILE přejděte na obrazovce tiskárny do "Nastavení" -> "Ikona WiFi" -> "Režim sítě" a zapněte "Pouze místní sítě"*
- Nové makro [COLDPULL](/cs/Filament/#coldpull) - cold pull (čištění trysky) bez násilí. Implementace [tohoto algoritmu](https://t.me/FF_5M_5M_Pro/2836/447172)
- Nové parametry [SAVE_ZMOD_DATA](/cs/Global/#save_zmod_data):
    - [PRINT_LEVELING](/cs/Global/#save_zmod_data) - při každém tisku měřit síť podložky nativní obrazovkou 0-ne, 1-ano (0). *Pro měření sítě z nativní obrazovky přejděte do "Nastavení" -> "Ikona WiFi" -> "Režim sítě" a zapněte "Pouze místní sítě"*
    - [USE_KAMP](/cs/Global/#save_zmod_data) - kde je to možné, použít adaptivní síť podložky (KAMP) místo plné sítě 0-ne, 1-ano (0). *Umožňuje použít KAMP při měření sítě přes síť z nativní obrazovky*
    - [CLOSE_DIALOGS](/cs/Global/#save_zmod_data) - automaticky zavírat dialogy na konci a při zrušení tisku 0-ne, 1-ano pomalu, 2-ano rychle. *Pro rychlé zavírání přejděte do "Nastavení" -> "Ikona WiFi" -> "Režim sítě" a zapněte "Pouze místní sítě"* (0).
    - [USE_SWAP](/cs/Global/#save_zmod_data) - použít SWAP 0-ne, 1-ano (1). *Pokud nemáte přepájený procesor, je SWAP povinný*

### Verze 0.2.1.1
10.12.2024

- Asynchronní algoritmus přehrávání MIDI
- Oprava instalace
- Opraven SHUTDOWN z hlavního menu
- Nový skript [addMD5.sh](https://github.com/ghzserg/zmod_ff5m/blob/1.4/addMD5.sh) - kontrola MD5 pro macOS/Linux - díky Alexandrovi
- Nový parametr [STOP_MOTOR](/cs/Global/#save_zmod_data) - automaticky vypnout motory 25 sekund po skončení/zrušení tisku.
- Nový parametr [AUTO_REBOOT](/cs/Global/#save_zmod_data) - automaticky restartovat tiskárnu 1,5 minuty po tisku.
- Nový parametr [PRECLEAR](/cs/Global/#save_zmod_data) - použít předčištění trysky v START_PRINT
- Nová hudba: BattleCity, IndianaJones, WeWillRockYou od [@drmax_gc](https://t.me/drmax_gc)

### Verze 0.2.1
10.12.2024

- Grafy shaperů přímo z tiskárny. Makro [ZSHAPER](/cs/Calibrations/#zshaper)
- Oprava chyby v režimu bez nativní obrazovky

### Verze 0.2.0
09.12.2024

- Aktualizace Fluidd/Mainsail
- Přidány mc, opkg, gdb
- Restart přes horní menu Fluidd
- Opravy chyb
- Výrazné přepracování makra [START_PRINT](/cs/Main/#start_print)
- Makro [NEW_SAVE_CONFIG](/cs/Macros/#new_save_config) - uložit změny/restartovat Klipper bez zamrznutí nativní obrazovky. Implementace: @darksimpson
- Makro [CLOSE_DIALOGS](/cs/Macros/#close_dialogs) - zavřít okna na konci a při zrušení tisku. Implementace: @darksimpson
- Makro [STOP_ZMOD](/cs/Macros/#stop_zmod) - vypnout Moonraker
- Makro [START_ZMOD](/cs/Macros/#start_zmod) - zapnout Moonraker
- Makro [SAVE_ZMOD_DATA](/cs/Global/#save_zmod_data) - uložit parametry Z-Mod
    - CLOSE_DIALOGS - automaticky zavírat dialogy na konci a při zrušení tisku 0-ne, 1-ano (0)
    - NEW_SAVE_CONFIG - použít alternativní NEW_SAVE_CONFIG při kalibraci PID 0-ne, 1-ano (0)
    - LED - jas LED při zapnutí (50)
    - MIDI_ON - přehrát MIDI při zapnutí ("")
    - MIDI_START - přehrát MIDI při startu tisku ("")
    - MIDI_END - přehrát MIDI na konci tisku ("")

### Verze 0.1.8
04.12.2024

- Podpora připojení Telegram bota
- Makro [ZSSH_ON](/cs/Macros/#zssh_on) - ZSSH_ON SSH_SERVER SSH_PORT SSH_USER VIDEO_PORT MOON_PORT
- Makro [ZSSH_OFF](/cs/Macros/#zssh_off) - vypnout SSH klienta
- Makro [ZSSH_RESTART](/cs/Macros/#zssh_restart) - restart SSH klienta

### Verze 0.1.7
03.12.2024

- Mnoho oprav maker
- Makro [STOP_ZMOD](/cs/Macros/#stop_zmod) - dočasně vypne Fluidd/Mainsail a Moonraker

### Verze 0.1.6
02.12.2024

- Opraveno umístění logů
- Opraveno makro [LOAD_CELL_TARE](/cs/Macros/#load_cell_tare)
- Opraveno makro kalibrace PID extruderu a podložky
- Makro [CLEAR_NOZZLE](/cs/Macros/#clear_nozzle) - čištění trysky jako v nativním firmwaru
- Makro [KAMP](/cs/Calibrations/#kamp) extruder_temp=[nozzle_temperature_initial_layer] bed_temp=[bed_temperature_initial_layer_single]. Adaptivní síť podložky s čištěním trysky.
- [AUTO_FULL_BED_LEVEL](/cs/Calibrations/#auto_full_bed_level) - makro kompletně přepsáno

### Verze 0.1.5
30.11.2024

- Přidán Mainsail. Přepínání makrem WEB
- Makro STOP - vypne motory, zapisuje se do koncového gcode
- Makro [ZSHAPER](/cs/Calibrations/#zshaper) - kalibrace shaperů a export CSV do /mod_data v konfiguraci. Další analýza přes [Klipper-Input-Shaping-Assistant](https://github.com/theycallmek/Klipper-Input-Shaping-Assistant/releases)
- Makro [LOAD_CELL_TARE](/cs/Macros/#load_cell_tare) - reset tenzometrů
- Opravena kalibrace podložky. Nyní lze nastavit teplotu podložky a extruderu pro kalibraci. Výchozí 120/80
- Opraveno vypínání obrazovky v režimu bez nativní obrazovky. Vypne se po 4 minutách.

### Verze 0.1.4
29.11.2024

- Přidáno ovládání kamery z modu. Šetří paměť a umožňuje pracovat s kamerou při vypnuté obrazovce. Lze také změnit rozlišení kamery. (Implementace inspirována Pavlem Mironovem)
- Opravena chyba instalátoru, který v předchozí verzi mohl odstranit [heater_bed] z konfiguračních souborů
- Nové obrázky při instalaci. Vytvořil [@drmax_gc](https://t.me/drmax_gc)
- Makra rozdělena do kategorií a přeložena do ruštiny
- Makro [DATE_GET](/cs/Macros/#date_get) - zobrazit aktuální čas
- Makro [DATE_SET](/cs/Macros/#date_set) - nastavit aktuální čas
- Makro [CAMERA_ON](/cs/Zmod/#camera_on) - použít alternativní implementaci kamery
- Makro [CAMERA_OFF](/cs/Macros/#camera_off) - vypnout alternativní implementaci kamery

### Verze 0.1.3
28.11.2024

- Přidáno přehrávání MIDI. Soubory jsou v mod_data/midi - přístup přes kartu „Konfigurace“. Díky [@drmax_gc](https://t.me/drmax_gc)
- Makro [PLAY_MIDI](/cs/Macros/#play_midi). Přehraje melodii: PLAY_MIDI FILE=Pain-Shut-your-mouth.mid
- Makro `SOFT_REMOVE`. Odstraní pouze Z-Mod, ponechá audio, md5, root
- Po aktualizaci se nastavení Moonraker zachovají
- Uživatelská nastavení Klipperu přesunuta do mod_data/user.cfg
- Uživatelská nastavení Moonraker přesunuta do mod_data/user.moonraker.conf
- Při vypnutí obrazovky se na ní zobrazí text, že je obrazovka vypnutá. Díky @drmax_gc
- Opravena kalibrace podložky makrem. Podložka se nyní ohřívá.
- Opraveno seřízení podložky makrem. Podložka se nyní ohřívá.

### Verze 0.1.1
27.11.2024

- Podpora práce s vypnutým nativním displejem. Ušetří 20 MB RAM. Režim zapnete makrem DISPLAY_OFF. Klipper se restartuje a použije alternativní konfigurační soubory. Doporučuje se změřit síť podložky a uložit ji do profilu default. Po restartu bude obrazovka po 5 minutách nedostupná a načte se síť podložky z profilu default.
- Makro [MEM](/cs/Macros/#mem) - ukáže, kolik paměti se používá a kterou aplikací.
- Makro [DISPLAY_ON](/cs/System/#display_on) - vrátí obrazovku do standardního režimu, tiskárna se restartuje
- Makro [LED](/cs/Macros/#led) - zapne osvětlení na 50 %
- Makro [LED_ON](/cs/Macros/#led_on) - zapne osvětlení na 100 %
- Makro [LED_OFF](/cs/Macros/#led_off) - vypne osvětlení

### Verze 0.0.9-fix
25.11.2024

- Opravena chyba instalace.

### Verze 0.0.9
25.11.2024

- Pauza při tisku, zpracovávaná přes nativní obrazovku
- Obnovení po pauze, zpracovávané přes nativní obrazovku
- Zrušení tisku, zpracovávané přes nativní obrazovku
- [REBOOT](/cs/Macros/#reboot) - makro pro restart tiskárny
- [SHUTDOWN](/cs/Macros/#shutdown) - makro pro vypnutí tiskárny
- [SKIP_ZMOD](/cs/Macros/#skip_zmod) - makro pro restart bez spuštění Moonraker a Fluidd
- [REMOVE_ZMOD](/cs/Macros/#remove_zmod) - makro pro odstranění modu
- Opraveno: "Po pauze kvůli senzoru pohybu filamentu se tisk obnoví, ale tiskne ve vzduchu asi 3 cm nad místem, kde má"
