# Známé chyby původního Klipperu

Pro stabilní provoz se doporučuje Z-Mod Klipper. Původní Klipper 11/12 zůstává dostupný kvůli kompatibilitě, jednotlivé opravy jeho interních chyb však nemusí být přeneseny. Tato stránka uvádí známé chyby, které zůstávají v původním Klipperu neopravené.

## Hromadění příkazů ventilátoru při vyloučení objektů { #stock-fan-pwm }

**Modely:** AD5M / AD5M Pro, AD5X, Creator 5 / Creator 5 Pro s původním Klipperem. Nezávisle na režimu displeje.

Pokud vyloučený objekt obsahuje mnoho změn rychlosti ventilátoru, starší Klipper může naplánovat velké množství aktualizací PWM a výrazně zpozdit změnu rychlosti nebo vypnutí ventilátoru. Hromadění bylo potvrzeno [regresními testy](https://github.com/ghzserg/base/actions/runs/49581616584) v modelu plánovače. Skutečné zpoždění na tiskárně a výskyt E0011 v tomto scénáři nebyly ověřeny.

**Řešení:**

- AD5M / AD5M Pro / AD5X — přejít na [Klipper 14](System.md#update_mcu), který tímto testem prochází.
- Creator 5 / Creator 5 Pro — použít Z-Mod Klipper C5 po vydání aktualizace s [opravou](https://github.com/ghzserg/zmod_klipper_c5/pull/31); viz [KLIPPER_C5](Global.md#klipper_c5). Oprava nevyžaduje změnu firmwaru MCU C5.

Ostatní příčiny [E0011](Global.md#fix_e0011) a [E0017](Global.md#fix_e0017) jsou popsány samostatně.
