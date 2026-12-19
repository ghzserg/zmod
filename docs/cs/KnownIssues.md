# Známé chyby původního Klipperu

Pro stabilní provoz se doporučuje Z-Mod Klipper. Původní Klipper 11/12 zůstává dostupný kvůli kompatibilitě, jednotlivé opravy jeho interních chyb však nemusí být přeneseny. Tato stránka uvádí známé chyby, které zůstávají v původním Klipperu neopravené.

## Hromadění příkazů ventilátoru při vyloučení objektů { #stock-fan-pwm }

**Modely:** AD5M / AD5M Pro, AD5X, Creator 5 / Creator 5 Pro s původním Klipperem. Nezávisle na režimu displeje.

Pokud vyloučený objekt obsahuje mnoho změn rychlosti ventilátoru, starší Klipper může naplánovat velké množství aktualizací PWM a výrazně zpozdit změnu rychlosti nebo vypnutí ventilátoru. Hromadění bylo potvrzeno [regresními testy](https://github.com/ghzserg/base/actions/runs/49581616584) v modelu plánovače. Skutečné zpoždění na tiskárně a výskyt E0011 v tomto scénáři nebyly ověřeny.

**Řešení:**

- AD5M / AD5M Pro / AD5X — [jak zapnout Klipper 14](System.md#update_mcu): `UPDATE_MCU FORCE=new`. Před přepnutím si přečtěte celý návod včetně obnovení původního Klipperu. Klipper 14 tímto testem prochází.
- Creator 5 / Creator 5 Pro — [jak zapnout Z-Mod Klipper C5](Global.md#klipper_c5): `SAVE_ZMOD_DATA KLIPPER_C5=1`, poté restartujte tiskárnu. Použijte aktuální verzi Klipperu C5 obsahující [opravu](https://github.com/ghzserg/zmod_klipper_c5/pull/31). Firmware MCU není nutné měnit.

Ostatní příčiny [E0011](Global.md#fix_e0011) a [E0017](Global.md#fix_e0017) jsou popsány samostatně.

## Příkaz CANCEL není podporován { #stock-cancel }

**Modely:** AD5M / AD5M Pro, AD5X, Creator 5 / Creator 5 Pro s původním Klipperem. Nezávisle na režimu displeje.

Příkaz [CANCEL](Main.md#cancel) není v původním Klipperu podporován. Pro jeho použití je nutné zapnout Z-Mod Klipper: [Klipper 14 pro AD5M / AD5M Pro / AD5X](System.md#update_mcu) nebo [Z-Mod Klipper C5 pro Creator 5 / Creator 5 Pro](Global.md#klipper_c5).
