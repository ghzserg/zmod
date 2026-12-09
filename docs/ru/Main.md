<h1 align="center">Main</h1>

Макрос - это небольшая программа на языке Klipper/Gcode. 

Он может вызываться:

- Из файла GCODE
- Из консоли Fluidd/Mainsail (нажать английскую букву `C` в fluidd)

!!! note
    *Значение, указанное в скобках, — это значение по умолчанию*

---

### START_PRINT

Замена родного начального g-code (если используется с экраном, то добавить M140 или M190 Sтемпература_стола и M109 или M104 Sтемпература_экструдера)

- EXTRUDER_TEMP - температура экструдера (245)
- BED_TEMP - температура стола (80)
- MESH - имя карты стола, которую подгружать, если не задано, то ничего не подгружается, если не существует, то будет создана ("")
- FORCE_LEVELING - принудительно строить карту стола (False)
- FORCE_KAMP - запустить построение адаптивной карты стола (False) *Рекомендуется также поставить `SAVE_ZMOD_DATA CLEAR=LINE_PURGE`, что позволит использовать для очистки место там, где снята карта стола.*
- Z_OFFSET - Установить Z-offset (0.0)
- INTERNAL - Для PRO версии при работе в режиме без родного экрана, 1 - включить внутреннюю рециркуляцию (0)
- EXTERNAL - Для PRO версии при работе в режиме без родного экрана, 1 - включить внешнюю рециркуляцию (0)

*Любой вызов калибровки FORCE_KAMP или FORCE_LEVELING вызывает [CLEAR_NOZZLE](/ru/Main/#clear_nozzle)*

*Во время запуска START_PRINT вызывается [ZSSH_RELOAD](/ru/Zmod/#zssh_reload), который восстанавливает SSH-подключение, если это требуется*

В OrcaSlicer можно использовать [Z-Mod Printer Agent](OrcaSlicer.md) для [автоматической настройки G-code](OrcaSlicer.md#автоматическая-настройка-g-code). Ниже приведены примеры ручной настройки.

Пример для Orca с родным экраном. Удаляете стартовый код и ставите то, что ниже
```
START_PRINT EXTRUDER_TEMP=[nozzle_temperature_initial_layer] BED_TEMP=[bed_temperature_initial_layer_single]
{single_extruder_multi_material ? "; T0" : "T" + initial_extruder}
M190 S[bed_temperature_initial_layer_single]
M104 S[nozzle_temperature_initial_layer] T{single_extruder_multi_material ? 0 : initial_extruder}
SET_PRINT_STATS_INFO TOTAL_LAYER=[total_layer_count]
```
Пример для Orca в режиме без родного экрана
```
START_PRINT EXTRUDER_TEMP=[nozzle_temperature_initial_layer] BED_TEMP=[bed_temperature_initial_layer_single]
{single_extruder_multi_material ? "; T0" : "T" + initial_extruder}
M190 S[bed_temperature_initial_layer_single]
M104 S[nozzle_temperature_initial_layer] T{single_extruder_multi_material ? 0 : initial_extruder}
SET_PRINT_STATS_INFO TOTAL_LAYER=[total_layer_count]
```

Чтобы корректно считались слои во Fluidd, в стартовый код прописать:
```
SET_PRINT_STATS_INFO TOTAL_LAYER=[total_layer_count]
```

И в код смены слоя добавить:
```
SET_PRINT_STATS_INFO CURRENT_LAYER={layer_num + 1}
```

Для быстрого расчёта области KAMP [настройте G-код заголовка файла в OrcaSlicer](/ru/Setup/#orca-file-header-gcode).

[Какие есть варианты снятия карты стола?](/ru/FAQ/#какие-есть-варианты-снятия-карты-стола)

*дикобраз*

#### Это не параметры START_PRINT, это глобальные флаги/параметры, которые ставятся через [SAVE_ZMOD_DATA](/ru/Global/#параметры-начала-печати-построения-карты-стола-start_print):

- [PRECLEAR](/ru/Global/#preclear) - использовать предочистку сопла в [CLEAR_NOZZLE](/ru/Main/#clear_nozzle) 0-нет, 1-да (0).
- [CLEAR](/ru/Global/#clear) - Выбрать алгоритм очистки сопла (LINE_PURGE) 
- [PRINT_LEVELING](/ru/Global/#print_leveling) - при каждой печати строить карту стола 0-нет, 1-да (0).
- [USE_KAMP](/ru/Global/#use_kamp) - Где возможно, использовать адаптивную карту стола (KAMP) вместо полной карты стола 0-нет, 1-да (0)
- [DISABLE_PRIMING](/ru/Global/#disable_priming) - запретить очистку сопла линией 0-нет, 1-да (0)
- [FORCE_MD5](/ru/Global/#force_md5) - если 1 (по умолчанию 1) - проверять MD5-сумму файла, при ошибке - удалять файл.
    >Замечание: Только при отправке G-Code. Для 3mf не требуется.

    1. Нужно подобрать и скачать к себе на компьютер файл для вашей архитектуры и операционной системы:

    - [zmod_preprocess-windows-amd64.exe](https://github.com/ghzserg/zmod_preprocess/releases/latest/download/zmod_preprocess-windows-amd64.exe) - Windows
    - [zmod_preprocess-linux-amd64](https://github.com/ghzserg/zmod_preprocess/releases/latest/download/zmod_preprocess-linux-amd64) - Linux. Не забудьте выполнить ```chmod +x zmod_preprocess-linux-amd64```
    - [zmod_preprocess-darwin-arm64](https://github.com/ghzserg/zmod_preprocess/releases/latest/download/zmod_preprocess-darwin-arm64) - macOS Apple Silicon. Не забудьте выполнить ```chmod +x zmod_preprocess-darwin-arm64```
    - [zmod_preprocess-darwin-amd64](https://github.com/ghzserg/zmod_preprocess/releases/latest/download/zmod_preprocess-darwin-amd64) - macOS Intel. Не забудьте выполнить ```chmod +x zmod_preprocess-darwin-amd64```
    - [zmod-preprocess.py](https://github.com/ghzserg/zmod_preprocess/releases/latest/download/zmod-preprocess.py) - Универсальный Python. Не забудьте выполнить ```chmod +x zmod-preprocess.py```
    - [zmod-preprocess.sh](https://github.com/ghzserg/zmod_preprocess/releases/latest/download/zmod-preprocess.sh) - Linux/MacOS Bash. Не забудьте выполнить ```chmod +x zmod-preprocess.sh```

    2. В Orca нужно прописать. `Профиль процесса` -> `Прочее` -> `Скрипты пост обработки`.

    Вот варианты добавления:

    - ```"C:\путь_до_файла\zmod_preprocess-windows-amd64.exe";```
    - ```"C:\python_folder\python.exe" "C:\Scripts\zmod-preprocess.py";```
    - ```"/usr/bin/python3" "/home/user/zmod-preprocess.py";```
    - ```"/home/user/zmod-preprocess.py";```
    - ```"/home/user/zmod_preprocess-darwin-amd64";```
    - ```"/home/user/zmod_preprocess-darwin-arm64";```
    - ```"/home/user/zmod_preprocess-linux-amd64";```

- [DISABLE_SKEW](/ru/Global/#disable_skew) - 1 - запретить SKEW-коррекцию, 0 - загрузить профиль `skew_profile` (будет вызван макрос `SKEW_PROFILE LOAD=skew_profile`) (1)
- AUTO_REBOOT - автоматическая перезагрузка принтера после окончания печати 0-нет, 1-да, 2-FIRMWARE_RESTART (только в режиме без родного экрана, с экраном REBOOT) (0).
- CLOSE_DIALOGS - автоматически закрывать диалоги по окончании и отмене печати 0-нет, 1-да медленно, 2-да быстро *Для работы быстрого закрытия диалогов необходимо через меню экрана принтера перейти на вкладку "Настройки" -> "Иконка WiFi" -> "Сетевой режим" -> **включить ползунок** "Только локальные сети"* (0).
- STOP_MOTOR - Автоматически выключать моторы после печати/отмены печати через 25 секунд 0-нет, 1-да (1).
- MIDI_START - играть MIDI при запуске печати ("")
- MIDI_END - играть MIDI при завершении печати ("")

#### Алгоритм снятия карты:

При `PRINT_LEVELING=0`:

- Если MESH не пустой, то загружается карта с именем, записанным в параметре MESH
- Если стоит FORCE_KAMP = True, то снимается KAMP
- В противном случае
- Если не загружена карта стола (родная голова всегда грузит карту MESH_DATA) или если FORCE_LEVELING = True
- То запускается построение карты стола, но она сама не сохраняется

---

### END_PRINT

Замена родного конечного g-code

#### Это не параметры END_PRINT, это глобальные флаги/параметры, которые ставятся через [SAVE_ZMOD_DATA](/ru/Global/#параметры-окончания-и-отмены-печати-end_print)

- AUTO_REBOOT - автоматическая перезагрузка принтера после окончания печати 0-нет, 1-да, 2-FIRMWARE_RESTART (только в режиме без родного экрана, с экраном REBOOT) (0).
- CLOSE_DIALOGS - автоматически закрывать диалоги по окончании и отмене печати 0-нет, 1-да медленно, 2-да быстро *Для работы быстрого закрытия диалогов необходимо через меню экрана принтера перейти на вкладку "Настройки" -> "Иконка WiFi" -> "Сетевой режим" -> **включить ползунок** "Только локальные сети"* (0).
- STOP_MOTOR - Автоматически выключать моторы после печати/отмены печати через 25 секунд 0-нет, 1-да (1)
- MIDI_END - играть MIDI при завершении печати ("")

---

### _USER_PREPARE_PRINT

Пользовательский макрос, который вызывается перед отправкой файла на печать.

Позволяет вставить собственные макросы и команды до начала печати файла, то есть ещё до выполнения `START_PRINT`.

**Пример переопределения в `mod_data/user.cfg`:**
```gcode
[gcode_macro _USER_PREPARE_PRINT]
gcode:
    # Ваши макросы и команды
    RESPOND MSG="Подготовка к печати"
```

**Примечание:** По умолчанию макрос пустой и может быть переопределен пользователем в соответствии с его нуждами.

---

### _USER_START_PRINT

Пользовательский макрос для добавления собственных действий в начале печати.

Этот макрос вызывается автоматически в конце макроса `START_PRINT`. Используется для расширения стандартного процесса инициализации печати пользовательскими командами.

**Где использовать:**

- Добавить собственные команды нагрева или калибровки
- Выполнить дополнительные настройки перед началом печати
- Включить/выключить устройства (вентилятор, датчики и т.д.)
- Добавить пользовательскую очистку сопла или прочие подготовительные операции

**Пример переопределения в `mod_data/user.cfg`:**
```gcode
[gcode_macro _USER_START_PRINT]
gcode:
    # Включить дополнительный вентилятор
    SET_PIN PIN=my_fan VALUE=1
    # Какая-то ваша команда
    G4 P1000  ; пауза 1 секунда
    # Еще какие-то действия
```

**Примечание:** По умолчанию макрос пустой и может быть переопределен пользователем в соответствии с его нуждами.

---

### _USER_END_PRINT

Пользовательский макрос для добавления собственных действий в конце печати.

Этот макрос вызывается автоматически в конце макроса `END_PRINT`. Используется для расширения стандартного процесса завершения печати пользовательскими командами.

**Где использовать:**

- Выполнить дополнительные действия по окончании печати
- Выключить дополнительные устройства
- Сохранить статистику или логи
- Запустить пользовательскую очистку или обслуживание принтера

**Пример переопределения в `mod_data/user.cfg`:**
```gcode
[gcode_macro _USER_END_PRINT]
gcode:
    # Выключить дополнительный вентилятор
    SET_PIN PIN=my_fan VALUE=0
    # Отправить уведомление
    M118 Печать завершена!
    # Или другие ваши команды
```

**Примечание:** По умолчанию макрос пустой и может быть переопределен пользователем в соответствии с его нуждами.

---

### CANCEL

Отменить печать

---

### CLEAR_NOZZLE

Очистка сопла о стол, как в родной прошивке

- EXTRUDER_TEMP - температура экструдера (230)
- BED_TEMP - температура стола (80)

*PRECLEAR - использовать предочистку сопла в CLEAR_NOZZLE 0-нет, 1-да (0).
Это не параметр CLEAR_NOZZLE, это глобальный флаг, который ставится через `SAVE_ZMOD_DATA PRECLEAR=1`. Подробнее [тут](/ru/Global/#preclear)*

*Переопределение макроса `CLEAR_NOZZLE` в `mod_data/user.cfg` не изменит родную очистку сопла о стол при вызове непосредственно с родного экрана, т.к. родной экран прекрасно работает и без Z-Mod, а значит, не использует макросы Z-Mod*

---

### LED_ON

Включить подсветку

---

### LED_OFF

Выключить подсветку

---

### LED

Включить подсветку на заданное количество процентов

- S - процент (50)

---

### PAUSE

Поставить печать на паузу

---

### RESUME

Восстановить печать после паузы

---

### PLAY_MIDI

Проиграть MIDI-файл

- FILE - имя файла (For_Elise.mid), файлы хранятся в `mod_data/midi/`

---

### REBOOT

Перезагрузить принтер

---

### CLOSE_DIALOGS

Вызывает медленное закрытие диалогов с родного экрана. Используется для закрытия окна по окончании печати или при отмене печати.

Может приводить к зависанию принтера.

Реализация: @darksimpson

Также управляется через [глобальный параметр CLOSE_DIALOGS](/ru/Global/#close_dialogs)

---

### FAST_CLOSE_DIALOGS

Вызывает быстрое закрытие диалогов с родного экрана. Используется для закрытия окна по окончании печати или при отмене печати.

Работает быстрее, не приводит к зависанию принтера.

*Для работы быстрого закрытия диалогов необходимо через меню экрана принтера перейти на вкладку `Настройки` -> `Иконка WiFi` -> `Сетевой режим` -> **включить ползунок** `Только локальные сети`*.

Также управляется через [глобальный параметр CLOSE_DIALOGS](/ru/Global/#close_dialogs)

Реализация: @darksimpson

---

### NEW_SAVE_CONFIG

Вызывает `SAVE_CONFIG` с родного экрана. Можно использовать для перезагрузки Klipper без зависания родного экрана.

Реализация: @darksimpson

Работает около минуты.

Иногда может приводить к некорректной работе родного экрана

---

### SHUTDOWN

Выключить принтер
