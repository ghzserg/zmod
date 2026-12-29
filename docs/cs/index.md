---
hide:
  - navigation
---

# FF5M / FF5M Pro / AD5X / Creator 5 / Creator 5 Pro Z-Mod

<img width="660" height="263" alt="Logo" src="../../images/2befbddc-c055-4006-9864-90ab3b182512.png" />

[Z-Mod LINK je k dispozici na tomto odkazu ->](https://zmod.link/link/)

### **Z-Mod pro FlashForge AD5M/AD5M PRO/AD5X/Creator 5/Creator 5 Pro: Plná kontrola nad vaší tiskárnou**

Gratulujeme k nákupu tiskárny FlashForge! Tovární firmware je skvělý pro začátek, ale pokud chcete odemknout plný potenciál vašeho zařízení, Z-Mod je výkonné a bezplatné řešení, které z vaší tiskárny udělá z „domácího spotřebiče“ „profesionální nástroj“.

### Co je Z-Mod?
Z-Mod je vlastní modifikace firmwaru instalovaná *na* tovární software. **Nenahrazuje** původní firmware — místo toho ho rozšiřuje a přidává obrovské množství funkcí známých z pokročilých tiskáren, přičemž zachovává výhody a snadnost použití nativního rozhraní. Pokud chcete ještě více, [vítejte v dokumentaci](/cs/SetupCalibrations/) se spoustou nastavení.

*Z-Mod: Qui non legit, non intrat*

> **Proč „Z-Mod“?** Autor je přes 20 let znám pod přezdívkou [zserg](https://zserg.ru/). Když přišel čas pojmenovat mod, odpověď byla zřejmá: první písmeno přezdívky plus „mod“. Žádný skrytý význam, žádná symbolika — je to opravdu přesně tak jednoduché, jak to vypadá.

### Klíčové výhody Z-Mod oproti továrnímu firmwaru
Zde je, co získáte instalací Z-Mod:

#### 1. Plná vzdálená kontrola
**Tovární firmware**: Můžete posílat soubory přes Wi-Fi, ale pouze přes Orca FF nebo aplikaci FlashForge (obojí může být nedostupné kvůli problémům se servery).
**Z-Mod**: Kompletní ovládání přes prohlížeč z vašeho PC nebo telefonu:

- **Fluidd / Mainsail**: Intuitivní webová rozhraní zobrazující živé statistiky tisku, teploty, ovládání rychlosti ventilátoru, pohyb os a plný přístup ke konzoli.
- **Odesílání souborů přes „Octo/Klipper“**: Bezproblémová integrace s Orca Slicer a dalšími slicery pro přímý přenos G-code souborů. V OrcaSliceru vyberte agenta `Moonraker`. K odesílání tisku a ovládání tiskárny přímo z OrcaSliceru lze také použít [Z-Mod Printer Agent](OrcaSlicer.md).
- **Přístup k webovému rozhraní tiskárny přes internet** pomocí cloudové služby [zmod.link](https://zmod.link)
- **Oznámení v Telegramu a více než 100 dalších službách** [plugin notify](https://github.com/ghzserg/notify/) nebo pouze Telegram s menší spotřebou paměti: [plugin Telegram Notify](https://github.com/mlengle/telegram_notify/blob/main/Readme.md)

#### 2. Pokročilá kalibrace a vyrovnávání podložky
**Tovární firmware**: Základní automatické vyrovnávání podložky (ABL).
**Z-Mod**:

- **Adaptivní síť (KAMP)**: Tiskárna měří síť podložky jen v oblasti, kde se nachází váš model — šetří čas a zlepšuje přesnost.
- **Ladění PID**: Přesná kalibrace tepelného chování extruderu a podložky pro stabilní teploty bez kmitání.
- **Input Shaping**: Analyzuje a kompenzuje vibrace rámu, což umožňuje rychlejší tisk bez artefaktů „zvonění“.
- **Spektrogram řemenů**: Diagnostikuje stav řemenů pro prediktivní údržbu.
- **Vyrovnání podložky šrouby**: Vyrovnejte podložku za méně než 10 minut.

#### 3. Inteligentní funkce spolehlivosti
**Tovární firmware**: Základní detekce docházejícího filamentu. Žádná kontrola integrity firmwaru a přenesených souborů → chyby tisku.
**Z-Mod**:

- **Detekce kolize trysky**: Používá tenzometry k detekci kolizí trysky s tiskem nebo podložkou — a automaticky zastaví tisk, aby se předešlo poškození.
- **Obnovení po ztrátě napájení**: Pamatuje si poslední pozici tisku a pokračuje po obnovení napájení.
- **Kontrola integrity firmwaru**: Ověřuje tovární firmware i soubory Z-Mod, zda nejsou poškozené.
- **Kontrola integrity G-code souborů**: Ověřuje MD5 kontrolní součty během přenosu souborů.

#### 4. Flexibilní manipulace s filamentem (zejména pro AD5X)
**Tovární firmware**: Standardní výběr cívky přes menu UI.
**Z-Mod (pro AD5X)**:

- **Chytré menu COLOR**: Vizuálně vybírejte cívky, změny barev a typy materiálů přímo z webového UI.
- **Režim nekonečné cívky**: Pokud více cívek používá stejný materiál, tiskárna se automaticky přepne na další, jakmile aktuální dojde.
- **Jemné nastavení odpadu**: Snižte objem čisticího filamentu během změn barev, čímž šetříte materiál.

#### 5. Ekosystém a integrace
**Tovární firmware**: Uzavřený systém.
**Z-Mod**:

- **Telegram Bot**: Získávejte oznámení v reálném čase a snímky z kamery v Telegramu při zahájení/dokončení tisku.
- **Podpora pluginů**: Rozšiřte funkčnost pomocí modulů (např. `bambufy` pro lepší kompatibilitu s Bambu Studio).
- **Alternativní nastavení kamery**: Nastavitelné rozlišení, FPS a optimalizace paměti pro stabilní streamování.
- **Přehrávání melodií**: Přehrává vlastní melodie při zahájení nebo dokončení tisku.

#### 6. Optimalizace a nízkoúrovňové ovládání
**Tovární firmware**: Omezená konfigurovatelnost.
**Z-Mod**:

- **Vypnutí nativní obrazovky**: Uvolňuje RAM (kritické na AD5M s pouze 128 MB).
- **GuppyScreen**: Vylepšené náhradní UI pro displej tiskárny.
- **HelixScreen**: Další náhradní UI pro displej tiskárny.
- **Rivet**: Lehké alternativní rozhraní pro AD5M, AD5M Pro a AD5X.
- **Prohlížení logů**: Plné systémové logy pro diagnostiku.
- **Firmwarová retrakce**: Upravujte parametry retrakce za chodu, není třeba znovu slicovat.
- **Plný ROOT přístup**: Vždy je k dispozici plná kontrola nad systémem.

#### 7. Klipper 14
**Tovární firmware**: AD5M běží na zastaralém Klipperu v11, který je plný chyb (E0011, E0017, nesprávné vyloučení objektů, porušené SCV, chybné obnovení atd.).
**Z-Mod**:

- Opravuje známé chyby Klipperu a umožňuje moderní, stabilní verzi.

---

### Shrnutí: Pro koho je Z-Mod určen?

| Pokud jste… | Z-Mod vám poskytne… |
|-------------|-----------------|
| **Začátečník** | Snadné dálkové ovládání a automatizované kalibrace pro spolehlivou kvalitu na první pokus. |
| **Nadšenec** | Plnou kontrolu nad každým parametrem tisku, pokročilé nástroje pro ladění a experimentování s rychlostí. |
| **Majitel AD5X** | Nejpohodlnější pracovní postup pro vícebarevný tisk a snížení plýtvání filamentem. |

Z-Mod *nenahrazuje* tovární firmware — vylepšuje ho a dává vám na **výběr**: zůstat u známého dotykového UI, nebo využít moderní nástroje pro 3D tisk a získat z vaší FlashForge absolutní maximum. Je to logický další krok pro každého majitele FlashForge, který chce maximalizovat schopnosti své tiskárny.

!!! danger
    *Pokud chcete nainstalovat tento mod na svůj AD5M (Pro) / [AD5X](AD5X.md), mějte na paměti, že riskujete ztrátu záruky nebo poškození tiskárny. Pokud chcete tento mod vyzkoušet, postupujte na vlastní nebezpečí!*
    
    Pokud nevíte, co to je, nerozumíte, proč je potřeba webové rozhraní Klipper, nebo jste prostě spokojeni s továrním firmwarem, NENAINSTALUJTE tuto modifikaci. Pro všechny ostatní – **prosím, pečlivě si přečtěte celé pokyny!**
    
    Po instalaci modu, pokud se nechcete zabývat detaily – prostě tiskněte jako obvykle. Nejsou vyžadovány žádné další konfigurace ani změny. Pokud se rozhodnete prozkoumat více – pokračujte čtením [dokumentace](/cs/SetupCalibrations/).

## Než začnete

#### Mod nemusíte instalovat, pokud potřebujete jen následující opravy továrního firmwaru

Tyto funkce jsou přeneseny do továrního firmwaru:

1. Chci Klipper. (Klipper už v tiskárně je, ale chybí webové rozhraní)
2. [Instalovat root](/cs/Native_FW/#root)
3. [Oprava chyby E0011](/cs/Global/#fix_e0011)
4. [Oprava chyby E0017](/cs/Global/#fix_e0017)
5. [Vypnout aktualizace/telemetrii/čínský cloud tiskárny](/cs/Global/#china_cloud)
6. [Tovární reset](/cs/Setup/#obnovení-továrního-nastavení-tiskárny-nutné-pro-instalaci-modifikace)
7. [Převést FF5M na FF5MPro](/cs/Native_FW/#5m-na-5mpro)
8. [Převést FF5MPro na FF5M](/cs/Native_FW/#5mpro-na-5m)


### Kompatibilita
Kompatibilní s čistými verzemi firmwaru:

- FF5M/FF5MPro: v2.7.5 nebo vyšší (2.7.5, 2.7.6, 2.7.7, 2.7.8, 2.7.9, 3.1.3, 3.1.4, 3.1.5, 3.1.9, **3.2.3**, 3.2.4, 3.2.5, 3.2.6, 3.2.7, 5.0.3, 5.1.7, 5.1.8, 5.1.9, 5.2.0)
- [AD5X](AD5X.md): pouze (1.0.2, 1.0.7, 1.0.8, 1.0.9, 1.1.1, 1.1.6, **1.1.7**, 1.1.9, 1.2.0, 1.2.1, 1.2.2, 1.2.3, 3.0.3, 3.0.9, 3.1.0, 3.1.5, 3.1.6, 3.1.7, 3.1.8, 3.1.9) _verze IFS libovolná_
- [Creator 5](C5PRO.md) **pouze** (1.9.9, 2.0.0, 2.0.1, 2.0.2).
- [Creator 5 Pro](C5PRO.md) **pouze** (1.9.9, 2.0.0, 2.0.2).

Soubory nativního firmwaru se nacházejí [zde](/cs/Native_FW/).

## Instalace/Aktualizace/Odstranění

[Průvodce instalací/aktualizací/odstraněním](/cs/Setup/)

## FAQ

[Musíte si přečíst](/cs/FAQ/)

## Doporučení pro stabilitu tiskárny

[Přečtěte si, pokud narazíte na problémy](/cs/Recommendations/)

## Pluginy

Z-Mod podporuje [Pluginy](/cs/Plugin/)

## Použité doplňky

- Root je založen na implementaci [@darksimpson](https://t.me/darksimpson). Přihlašovací jméno a heslo: root. [Odkaz](https://t.me/c/2000598629/12695/186253)
- Beeper je založen na implementaci [@drmax_gc](https://t.me/drmax_gc). M300. M356 Für Elise. [Odkaz](https://t.me/FF_5M_5M_Pro/1/333800)
- Kontrola MD5 od Igora Polunovského. [Odkaz](https://t.me/FF_5M_5M_Pro/12695/272417)
- [GuppyScreen](https://github.com/ballaswag/guppyscreen)

Mod využívá poznatky z [KlipperMod](https://github.com/xblax/flashforge_ad5m_klipper_mod/), ale není jeho vývojem ani pokračováním a není s ním kompatibilní ani syntaxí maker, ani binárně.

## Podpořte vývoj

Protože se lidé ptali, přijímám dary, ale pamatujte prosím, že na Z-Mod pracuji pro zábavu a ne pro peníze. Nebudu přijímat dary za práci na konkrétních chybách nebo funkcích.

Dostupné metody podpory najdete na samostatné [stránce](/cs/Sponsor/)
