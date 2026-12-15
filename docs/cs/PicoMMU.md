# PicoMMU — čtyřbarevný tisk na AD5M

PicoMMU je externí systém podávání filamentu z projektu [LH Stinger](https://github.com/lhndo/LH-Stinger/wiki/Pico-MMU).

**Autoři úpravy a původního návodu pro FlashForge Adventurer 5M (duben 2025): Dmitrij [@demosVLZ](https://t.me/demosVLZ) a Dmitrij [@Sly_Lynxx](https://t.me/Sly_Lynxx).** Poděkování [@darksimpson](https://t.me/darksimpson) a [@Voron_Kor](https://t.me/Voron_Kor) za návod k rozšíření RAM a @zedserg za Z-Mod. Původní konfiguraci BTT EBB42 poskytli Nick1 a DasSammy; makra LH Stinger PicoMMU mají licenci [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).

!!! warning "Experimentální úprava"
    Autoři sestavili dva AD5M se Z-Mod, Klipperem 0.11 a RAM rozšířenou na 256 MB. Sériových 128 MB RAM, AD5M Pro ani aktuální Klipper 14 nebyly ověřeny. Úprava vyžaduje další napájecí a USB připojení. Nepracujte pod napětím. Chybná kabeláž, firmware nebo nastavení mohou poškodit tiskárnu. Staré konfigurace nepoužívejte bez ověření kompatibility.

## Varianty

- @demosVLZ: boční kryty, sejmuté horní sklo, stolní držáky cívek.
- @Sly_Lynxx: otevřený původní rám, držáky cívek v původních otvorech bez vrtání.

## Díly

| Díl | Množství |
| --- | --- |
| Servo EMAX ES3004 | 1 |
| BIGTREETECH EBB42 CAN (konfigurace pro V1.2) | 1 |
| NEMA 17 17HS4401, délka max. 40 mm | 1 |
| Hřídel D 5 × 90 mm | 2 |
| Ložisko MR115 | 4 |
| Ložisko MR83 | 4 |
| Kalená kola BMG s aretačním šroubem | 4 sady |
| PTFE trubička, vnější 4 mm, vnitřní 3 mm | 4 m |
| Kleština ECAS 4 | 8 + 4 pro držáky |
| Měkký řemen GT2 (šířku upravit dle návodu projektu) | 25 cm |
| Koncový spínač Kailh GM 4.0 Red Dot | 1 |
| Ocelová kulička 4 mm | 1 |
| Zatavitelná vložka M3 × D5 × L4 | 1 balení |
| Dvoužilový napájecí kabel 24 V | 1,2 m |
| Dvoužilový kabel spínače | 70 cm |
| USB Type-C, konektor na straně tiskárny a feritové filtry | 1 sada |
| Šrouby M3 | dle potřeby |

Autoři použili PETG pro většinu dílů, pro hub doporučili ABS. U jedné sestavy vytiskli hřídele D z PETG. Historická cena v únoru–březnu 2025: 4811 RUB u @Sly_Lynxx, asi o 3000 RUB více u @demosVLZ; nejde o aktuální rozpočet.

## Firmware EBB42

Původní archiv obsahoval `klipper_v0.11.0-312.bin` a STM32CubeProgrammer. Pro aktuální Z-Mod nejprve ověřte kompatibilitu MCU s verzí Klipperu; starý binární soubor neinstalujte automaticky. Ověřte revizi a zapojení desky: [BTT EBB](https://github.com/bigtreetech/EBB), [STM32CubeProgrammer](https://www.st.com/en/development-tools/stm32cubeprog.html).

## Tisk, montáž a připojení

Postupujte podle [návodu LH Stinger](https://github.com/lhndo/LH-Stinger/wiki/Pico-MMU) a použijte 3D model ke kontrole montáže. Vytiskněte kryty převodů a desky, držák rámu, hub a případně [stolní držáky cívek ECAS](https://github.com/lhndo/LH-Stinger/tree/main/User_Mods/MMU/Spool%20Holder%20-%20%40LH). Archiv autorů obsahuje zvláštní modely hubu, držáků a krytů pro AD5M; pro přesnou reprodukci jsou tyto soubory nutné.

PicoMMU upevněte vpravo nahoře, hub šroubem ke krytu hlavy Pro. Pro běžnou hlavu je nutný vhodný tištěný kryt. Autoři použili trubičky 465 mm (500 mm s kryty); vzdálenost k parkovací poloze kalibrujte samostatně. Zkontrolujte vůli vůči osvětlení a krytům v celém rozsahu pohybu, zabraňte kolizím.

Připojení je přes 24 V a USB. Původní sestava vyžadovala doplnění chybějícího USB konektoru na základní desku a výrobu kabelu. Před zapnutím zkontrolujte zapojení pinů konkrétních desek, polaritu a nepřítomnost zkratu.

## Nastavení Z-Mod

Původní návod vznikl před [pluginy Z-Mod](Plugin.md). Dříve se ručně kopírovaly `sp_mmu.cfg`, `sp_mmu_code.cfg` a `user.cfg` do `mod_data`. **Nenahrazujte celý existující `user.cfg`.** Moderní plugin musí oddělit nastavení konkrétní tiskárny od aktualizovatelného kódu.

Před použitím ověřte připojení MCU (původně `/dev/ttyACM0`), proud motoru, úhly serva, vzdálenosti a tvarování špičky; integraci senzoru a příkazů zavedení/vyjmutí filamentu, `RESUME`, `PAUSE`, zrušení, teplotní ochrany a obnovu stavu (starý kód přepisuje `RESUME`), ukládání do existujícího `mod_data/variables.cfg` bez přepsání a kompatibilitu displeje a Klipperu.

Při `SP: WARNING - gcode vs toolhead Z saved position greater than the warning threshold!` starý návod doporučoval upravit `position_endstop` a znovu změřit podložku. V aktuálním Z-Mod to **neprovádějte bez diagnostiky** souřadnic, Z-offsetu a mapy podložky. Kontrolu nevypínejte a koncový spínač neměňte automaticky.

Před odpojením USB deaktivujte konfiguraci PicoMMU a zastavte tiskárnu: bez nakonfigurovaného MCU Klipper nenastartuje.

## Kalibrace a slicer

Postupujte podle [Klipper a Slicer Setup](https://github.com/lhndo/LH-Stinger/wiki/Pico-MMU). Nejprve ověřte servo, senzor a každý kanál, poté kalibrujte vzdálenosti podávání, zavádění, vyjímání a tvarování špičky. Až poté otestujte výměnu barvy a obnovu po chybě při malém tisku pod dohledem.

## GuppyScreen, Fluidd a Mainsail

V původním `user.cfg` otevírá `_GUPPY_MACRO` nabídku zavedení/výměny kanálů 0–3 a `_EXIT` ji zavírá. [Video autorů](https://t.me/FF_5M_5M_Pro/1/665044?single). Vynucení či reset zavedeného kanálu mění jen uložený stav, nikoli fyzický filament. Nepoužívejte jej, pokud skutečný stav neznáte.

## Spoolman

[Spoolman](Spoolman.md) běží samostatně na externím zařízení. Původní konfigurace přiřazuje každému kanálu ID cívky a při změně barvy přepíná aktivní cívku. Použijte pouze potřebnou sekci `[spoolman]` s adresou vlastního serveru; nekopírujte stará nastavení autorizace. Cívku přepínejte až po úspěšné výměně filamentu.

Do dokončení adaptace a hardwarových testů tento návod popisuje původní projekt; hotový plugin pro aktuální Z-Mod zatím nebyl zveřejněn.
