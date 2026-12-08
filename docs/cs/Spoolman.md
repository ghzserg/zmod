# Spoolman

[Spoolman](https://github.com/Donkie/Spoolman) slouží k evidenci cívek a zbývajícího filamentu.

Na AD5M / AD5M Pro a Creator 5 lze vybrat aktivní cívku. Na AD5X a Creator 5 Pro lze při zapnutém panelu AFC přiřadit samostatnou cívku každému slotu IFS nebo extruderu.

## Instalace

Nainstalujte Spoolman na PC, NAS nebo Raspberry Pi, který je dostupný z tiskárny po síti. Jeden server lze používat pro více tiskáren.

Příklad souboru `compose.yml` pro Docker:

```yaml
services:
  spoolman:
    image: ghcr.io/donkie/spoolman:latest
    restart: unless-stopped
    ports:
      - "7912:8000"
    volumes:
      - ./data:/home/app/.local/share/spoolman
```

Spusťte `docker compose up -d`. Otevřete `http://IP_SERVERU:7912` a přidejte výrobce, filamenty a cívky. Viz [instalace Spoolmanu](https://github.com/Donkie/Spoolman/wiki/Installation).

## Připojení k Z-Mod

Ve Fluidd/Mainsail otevřete soubor `mod_data/user.moonraker.conf` a přidejte:

```ini
[spoolman]
server: http://192.168.1.100:7912
sync_rate: 5
```

Nahraďte IP adresu a port adresou svého serveru Spoolman. `sync_rate` je interval odesílání údajů o spotřebě v sekundách (výchozí hodnota 5). Uložte soubor a restartujte Moonraker.

!!! warning
    Neupravujte hlavní soubor `moonraker.conf`, používejte pouze `mod_data/user.moonraker.conf`.

## Výběr cívky

Zapněte panel Spoolman v nastavení rozložení řídicího panelu Fluidd (Adjust dashboard layout).

Na AD5M / AD5M Pro a Creator 5 vyberte před tiskem cívku v panelu Spoolman. Po výměně filamentu vyberte novou cívku.

## Spoolman a AFC

Pouze AD5X a Creator 5 Pro. Vyžaduje Z-Mod 1.7.6 nebo novější. AFC funguje s původním displejem i bez něj.

1. V konzoli spusťte `SAVE_ZMOD_DATA AFC=1` a restartujte Klipper.
2. V nastavení rozložení Fluidd zapněte Spoolman a AFC. Panel Mmu není pro IFS potřeba.
3. Pokud se panely nezobrazí, obnovte stránku pomocí Ctrl+F5.

![Nastavení panelů Fluidd](../images/spoolman-dashboard-en.svg)


1. Klikněte na obrázek cívky požadovaného slotu v panelu AFC. Od Fluidd 1.38.1 lze cívku přiřadit i prázdnému slotu před zavedením filamentu.
2. Vyberte odpovídající cívku ze Spoolmanu a stiskněte **Select**. Sloupec **Lane Loaded** ukazuje, ke kterému slotu již byla cívka přiřazena.
3. V případě potřeby zaveďte filament po výběru cívky.

![Výběr cívky ze Spoolmanu](../images/spoolman-selection-en.svg)


Barva a materiál filamentu se automaticky převezmou ze Spoolmanu. Opakujte pro ostatní sloty. Po zavedení filamentu zkontrolujte, zda přiřazení zůstalo zachováno.

![Cívky v panelu AFC](../images/spoolman-afc-en.svg)


Při změně nástroje Z-Mod automaticky přepne aktivní cívku v Moonrakeru. Spotřeba se eviduje u aktivní cívky. Vyjmutí filamentu nebo ruční změna barvy či materiálu může přiřazení zrušit; po výměně cívky jej zkontrolujte.

Viz také: [AD5X](/cs/AD5X/#panel-afc), [Creator 5 Pro](/cs/C5PRO/#panel-afc).

## Spoolman v GuppyScreen

Na displeji tiskárny otevřete **Extrude → Spoolman**. Tabulka zobrazuje ID, název, materiál, barvu a zbývající množství v gramech a metrech.

Na AD5M / AD5M Pro a Creator 5 klepněte na ▶ vedle požadované cívky a vyberte ji jako aktivní.

![Výběr aktivní cívky v GuppyScreen](../images/spoolman-ad5m-en.png)

Na AD5X a Creator 5 Pro se zapnutým AFC:

1. Vyberte slot (S1, S2 atd.) v horním seznamu. Filament není nutné zavádět předem.
2. Klepněte na ▶ vedle požadované cívky nebo na **ID** a zadejte číslo cívky.
3. Potvrďte přiřazení. Zaškrtnutí označuje cívku vybraného slotu; v pravém sloupci je uveden přiřazený slot.
4. Po zavedení filamentu zkontrolujte přiřazení.

![Přiřazení cívky slotu AFC v GuppyScreen](../images/spoolman-ad5x-en.png)

Tlačítko × zruší přiřazení vybraného slotu. **Archived** zobrazí archivované cívky, tlačítko s kruhovou šipkou obnoví seznam. Archivovanou cívku ani cívku přiřazenou jinému slotu nelze přiřadit.

Přiřazení lze změnit mimo tisk nebo při pozastavení tisku, nikoli během aktivního tisku.

Snímky GuppyScreen pocházejí z testovacího prostředí s ukázkovými cívkami.

## Řešení problémů

| Problém | Co zkontrolovat |
|---|---|
| Spoolman se nezobrazuje | Sekci `[spoolman]` v uživatelské konfiguraci, dostupnost serveru z tiskárny, restart Moonrakeru a nastavení panelů. |
| Chybí AFC | Zapněte AFC, restartujte Klipper, zkontrolujte nastavení panelů a verzi Z-Mod. |
| Spotřeba filamentu se nezaznamenává | Zkontrolujte, zda je vybrána cívka a zda se aktivní cívka v panelu Spoolman mění při změně nástroje. Zkontrolujte zbytek přímo ve Spoolmanu. |
| Ve Fluidd chybí dialog výběru slotů před tiskem | Je vyžadován Fluidd 1.37.3 nebo novější. Aktualizujte komponenty jednotlivě s restarty, nikoli během tisku. |
