# Known issues in stock Klipper

Z-Mod Klipper is recommended for stable operation. Stock Klipper 11/12 remains available for compatibility, but individual fixes for its internal bugs may not be backported. This page lists known issues that remain unfixed in stock Klipper.

## Fan command backlog when excluding objects { #stock-fan-pwm }

**Models:** AD5M / AD5M Pro, AD5X, Creator 5 / Creator 5 Pro running stock Klipper. Independent of screen mode.

If an excluded object contains many fan speed changes, older Klipper versions may schedule a large number of PWM updates and significantly delay fan speed changes or shutdown. The backlog was confirmed by [regression tests](https://github.com/ghzserg/base/actions/runs/49581616584) in a scheduler model; the actual delay on a printer and the occurrence of E0011 in this scenario have not been verified.

**Solution:**

- AD5M / AD5M Pro / AD5X — [how to enable Klipper 14](System.md#update_mcu): `UPDATE_MCU FORCE=new`. Read the full instructions, including how to restore stock Klipper, before switching. Klipper 14 passes this test.
- Creator 5 / Creator 5 Pro — [how to enable Z-Mod Klipper C5](Global.md#klipper_c5): `SAVE_ZMOD_DATA KLIPPER_C5=1`, then reboot the printer. Use an up-to-date Klipper C5 version containing the [fix](https://github.com/ghzserg/zmod_klipper_c5/pull/31). No MCU firmware change is required.

Other causes of [E0011](Global.md#fix_e0011) and [E0017](Global.md#fix_e0017) are covered separately.

## CANCEL command is not supported { #stock-cancel }

**Models:** AD5M / AD5M Pro, AD5X, Creator 5 / Creator 5 Pro running stock Klipper. Independent of screen mode.

The [CANCEL](Main.md#cancel) command is not supported on stock Klipper. To use it, enable Z-Mod Klipper: [Klipper 14 for AD5M / AD5M Pro / AD5X](System.md#update_mcu) or [Z-Mod Klipper C5 for Creator 5 / Creator 5 Pro](Global.md#klipper_c5).
