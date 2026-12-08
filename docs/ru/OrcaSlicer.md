# Z-Mod Printer Agent для OrcaSlicer

[Z-Mod Printer Agent](https://github.com/ghzserg/zmod_orca) — плагин для оригинальной OrcaSlicer 2.5.3 и новее с поддержкой Python-агентов. Работает с Z-Mod по локальной сети через Moonraker.

- AD5M / AD5M Pro: отправка файлов, камера, управление принтером.
- AD5X: дополнительно выбор катушек при отправке на печать (IFS, включая IFS Jacker до 16 слотов).
- Creator 5 / Creator 5 Pro: выбор инструментов и катушек, Auto PA.

!!! warning
    Плагин экспериментальный. Основные функции проверялись на C5 Pro; AD5M, AD5X и новые функции требуют тестирования. Используйте только доверенную локальную сеть, не открывайте Moonraker в Интернет.

## Установка

- **Orca Plugin Hub:** подпишитесь на Z-Mod Printer Agent в каталоге, войдите в OrcaSlicer под той же учётной записью Orca Cloud, откройте **Plugins → Refresh → Activate**.
- **Вручную:** скачайте `zmod_orca_any.py` из [последнего релиза](https://github.com/ghzserg/zmod_orca/releases/latest), откройте **Plugins → Install plugin**, выберите файл и активируйте плагин. При необходимости перезапустите OrcaSlicer.

![Plugins](../images/orca-03_plugins_window.jpg)

## Настройка подключения

Выберите профиль своего принтера. До включения режима агентов нажмите значок Wi-Fi рядом с принтером и настройте подключение:

| Параметр | Пример |
|---|---|
| Host Type | `Octo/Klipper` |
| Printer Agent | `Moonraker` |
| Hostname | `192.168.1.100:7125` |
| Device UI URL | `http://192.168.1.100` |

Сохраните пользовательский профиль. Если кнопка Wi-Fi недоступна, временно выключите режим агентов (см. ниже). Для каждого принтера укажите его собственный IP.

## Включение агента

Откройте **Preferences** в главном меню.

![Preferences](../images/orca-01_preferences_menu.jpg)

В разделе **Developer → Experimental Features** включите **Use printer agents instead of print hosts**.

![Experimental Features](../images/orca-02_enable_printer_agents.jpg)

В настройках профиля (Expert mode) выберите **Printer Agent → Z-Mod (Moonraker)**, если плагин не назначил его автоматически. Сохраните профиль и разрешите запрошенный доступ к файлам, фоновым потокам и сети.

## Печать

Нарежьте модель, нажмите **Print plate** или **Send to printer**. Проверьте IP выбранного принтера, цвета и материалы. На AD5X и C5 / Pro проверьте сопоставление филаментов. При использовании [Spoolman](Spoolman.md) и AFC отображаются данные катушек из Z-Mod. Можно выбрать построение карты стола, на C5 / Pro — также Auto PA.

![Print plate](../images/orca-04_send_print_job.jpg)

## Управление принтером

Во вкладке **Device** доступны камера, температуры, прогресс печати, движение, освещение и поддерживаемые операции с филаментом. Состав элементов зависит от модели и сборки OrcaSlicer.

![Device — C5 Pro](../images/orca-05_device_tab.jpg)

На снимках показана более ранняя версия плагина и C5 Pro; интерфейс может отличаться.

## Если не работает

- Проверьте версию OrcaSlicer, активацию плагина, режим агентов и IP принтера.
- Если агент не назначен автоматически, повторно выберите профиль при доступном принтере.
- Чтобы вернуться к обычному Moonraker Print Host, выключите экспериментальный режим агентов.
- [Сообщить об ошибке](https://github.com/ghzserg/zmod_orca/issues): укажите модель, версии OrcaSlicer, Z-Mod и плагина, приложите строки лога `[zmod]` без паролей и ключей.
