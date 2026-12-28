# Плагины в Z-Mod

Любой пользователь может создать и подключить свой плагин к **zmod**.

Плагины, включённые в поставку Z-Mod:

1. [Recommend](https://github.com/ghzserg/recommend/blob/main/Readme_ru.md) - Настройки, которые рекомендуется использовать сразу после установки мода
2. [G28_tenz](https://github.com/ghzserg/g28_tenz/blob/main/Readme_ru.md) - Парковка оси Z по тензодатчикам
3. [Nopoop](https://github.com/ghzserg/nopoop/blob/master/Readme_ru.md) - Максимальное уменьшение количества отходов от ninjamida.
4. [TimeLapse](https://github.com/ghzserg/timelapse/blob/main/Readme_ru.md) - Moonraker TimeLapse
5. [Notify](https://github.com/ghzserg/notify/blob/main/Readme_ru.md) - Получение уведомлений в Telegram и более чем 100 других сервисах
6. [Spaghetti](#spaghetti) - Локальное обнаружение дефектов печати («спагетти») по изображению с камеры

Внешние плагины, не разрабатываемые автором Z-Mod. 

1. [Bambufy](https://github.com/function3d/bambufy/blob/master/README_ru.md) - Совместим с Bambu Studio, улучшает управление башней подачи, обеспечивает точную оценку времени и расхода материала, снижает отходы, поддерживает Mainsail, быструю смену цвета и расширенные функции печати. НЕЛЬЗЯ ИСПОЛЬЗОВАТЬ С РОДНЫМ ЭКРАНОМ.
2. [lessWaste](https://github.com/Hrybmo/lessWaste/blob/master/README_ru.md) - форк Bambufy
3. [Dryer](https://github.com/pantata/dryer) - Сушка филамента на нагревательном столе
4. [IFS Jacker](https://github.com/ninjamida/ifs_jacker_plugin) — Плагин для поддержки [железа IFS Jacker](https://github.com/ninjamida/ifs-jacker); обеспечивает автоопределение количества доступных каналов и интеграцию в Klipper вентиляторов, светодиодов и датчиков, подключенных через IFS Jacker.
5. [HelixScreen](https://github.com/prestonbrown/helixscreen) - альтернативная реализация экрана
6. [QuickSwap](https://github.com/ninjamida/quickswap-5x) - Плагин для более быстрой смены цветов на AD5X
7. [Flook32](https://github.com/ghzserg/flook32_plugin) - Плагин для подключения сушилки [Flook32](https://github.com/schreider/flook32) [En](https://github.com/ghzserg/flook32)
8. [Print Handy](https://github.com/catduckgnaf/print-handy) - Bambu Handy для любого принтера: вставьте ссылку на модель в Discord, Telegram или Matrix, и Print Handy нарежет её, подберёт катушки из Spoolman, спросит перед печатью, проследит по камере за «спагетти» и подшутит над вашей моделью.
9. ~~Zmod AFC Lite~~ - удалён и заменён встроенной поддержкой [AFC](/ru/Global/#afc).
10. [Telegram Notify](https://github.com/mlengle/telegram_notify/blob/main/Readme_ru.md) - Уведомления о печати в Telegram без библиотеки Apprise: старт, окончание, ошибка, пауза, прогресс, снимок с камеры и сообщения Z-Mod. Экономит около 5 МБ памяти Moonraker по сравнению с notify. Не включайте вместе с notify.
11. [Rivet](https://github.com/lDOCI/rivet/blob/main/README.ru.md) — альтернативный экран для AD5M, AD5M Pro и AD5X
12. [VDS Sync](https://github.com/EdenNelson/vds-sync) - Сушилка FlashForge VDS на Creator 5 / 5 Pro: материал камер выставляется на родном экране по пластику в головах (рекомендуемые температура и время), статус и управление сушилкой из Klipper. Выставление материала сушку не запускает. [Настройка](C5PRO.md#vds)

Чтобы включить репозиторий внешних плагинов, выполните команду `PLUGINS`.

---

## Управление плагином

**Включить плагин:**
```gcode
ENABLE_PLUGIN name=g28_tenz
```
— скачает плагин и перезапустит Klipper при успехе.

**Выключить плагин:**
```gcode
DISABLE_PLUGIN name=g28_tenz
```
---

## PLUGINS

Выводит меню управления плагинами 

<img width="849" height="838" alt="{9D0BE78C-816B-4F22-B3F1-8FC678AD8977}" src="../../images/a23b06e2-abe3-4ff0-93c7-079d2d057e1b.png" />

В этом меню вы можете включать, выключать и полностью удалять дополнительные плагины.

- Левый столбец (активация): нажмите, чтобы включить или выключить плагин.
    - Зелёная кнопка — плагин активен.
    - Серая кнопка — плагин выключен.
- Правый столбец (обновления): включает или выключает автоматические обновления через Moonraker.
    - UPDATE: ON — обновления включены.
    - UPDATE: OFF — обновления отключены.

**Как полностью удалить плагин:**

Если плагин вам больше не нужен, сделайте обе его кнопки серыми (отключите сам плагин и его обновления), нажмите кнопку SAVE (MOONRAKER RESTART), а затем перезагрузите принтер. Система автоматически сотрёт его папку из директории `mod_data/plugins/`.

---

## Spaghetti

[Spaghetti](https://github.com/ghzserg/zmod_spaghetti/blob/main/README-RU.md) — экспериментальный детектор дефектов печати на основе моделей PrintGuard Standard и Light. Нейросеть работает на самом принтере, без облака и внешнего компьютера.

Поддерживаются AD5X, Creator 5 / Creator 5 Pro и AD5M / AD5M Pro с увеличенной ОЗУ. Требуется не менее **200 МиБ физической памяти** (swap не учитывается), включённая камера и версия плагина v0.1.14 или новее. На штатных AD5M / AD5M Pro со 128 МиБ детектор не запустится. Обе модели проверены на AD5M с увеличенной до 256 МБ ОЗУ.

**Установка:**

1. Во Fluidd выполните `PLUGINS`, включите обновления spaghetti и сохраните настройки (SAVE).
2. Установите spaghetti через менеджер обновлений Fluidd.
3. Перезагрузите принтер через меню питания Fluidd. Детектор запустится автоматически, конфигурационный файл будет создан при первом запуске.

**Настройка:** откройте в разделе конфигурации Fluidd файл `mod_data/spaghetti/spaghetti.conf`.

```ini
enable = 1
light = 0
interval = 3
threshold = 0.75
consecutive = 3
gcode = _SPAGHETTI_DETECTED
```

`light = 0` — Standard (по умолчанию, в том числе при отсутствии параметра), `light = 1` — Light (с [v0.1.21](https://github.com/ghzserg/zmod_spaghetti/releases/tag/v0.1.21)). В память загружается только выбранная модель; вне печати модель выгружается. Порог, число кадров и интервал задаются одинаково для обеих моделей.

Снимки анализируются только во время печати, по умолчанию каждые 3 секунды на AD5X и Creator 5 / Pro и каждые 10 секунд на AD5M / Pro. На AD5M / Pro значение `interval` меньше 5 заменяется на 10. Если обработка длится дольше интервала, следующий снимок берётся сразу после завершения. Снимок сохраняется при каждом достижении порога 0.75; после трёх последовательных кадров с такой оценкой риска печать ставится на паузу и отправляются уведомления (при настроенных плагинах уведомлений). Для записи только журнала и снимков укажите `gcode =`. Параметр `PAUSE=0` больше не поддерживается.

С Spaghetti v0.1.23 и Z-Mod с макросом `SPAGHETTI` при обнаружении дефекта появляется диалог: **OK** закрывает его, **Игнорировать до конца печати** дополнительно отключает анализ до завершения или отмены печати. Обе кнопки оставляют печать на паузе; используйте RESUME/CANCEL. Игнорирование сохраняется при паузе, возобновлении, reload и временной потере связи.

- `SPAGHETTI DO=START` — Запуск.
- `SPAGHETTI DO=STOP` — Остановка.
- `SPAGHETTI DO=RESTART` — Полный перезапуск (разрешён в паузе, запрещён при печати).
- `SPAGHETTI DO=RELOAD` — Перечитать конфиг или запустить сервис.
- `SPAGHETTI DO=IGNORE` — Игнорировать текущую печать.

После сохранения настроек выполните `SPAGHETTI DO=RELOAD` в консоли Fluidd/Mainsail. При `enable = 0` процесс завершится, при `enable = 1` отсутствующий процесс запустится. Ошибочный конфиг не заменяет действующий.

Журналы (пять файлов с ротацией по 1 МиБ) и аварийные снимки (`alerts/`) находятся в `mod_data/log/spaghetti/`. Снимки не удаляются автоматически. Обновляйте плагин только вне печати, после обновления перезагрузите принтер.

**Выбор модели.** На AD5M с 256 МБ ОЗУ предварительные замеры при печати показали около 4.4 с на кадр и 33.7 МиБ PSS для Standard, около 2.0 с и 25.3 МиБ PSS для Light после первого кадра. Light быстрее примерно в 2.2 раза и потребляет на 25% меньше памяти (PSS). Условия замеров не были строго идентичными; минимум 200 МиБ ОЗУ сохраняется для обеих моделей.

При проверке 39 таймлапсов (17 654 кадра) со штатными ROI, порогом 0.75 и тремя последовательными кадрами обе модели подали тревогу на 5 из 6 аварийных записей. Standard — без ложных тревог на 33 успешных печатях, Light — 4 из 33. В группе Creator 5 Light обнаружила обе аварии, Standard — одну; обе без ложных тревог на 9 успешных печатях. Standard рекомендуется по умолчанию. Light стоит сначала проверять без автоматической паузы; выборка небольшая и не гарантирует качество на других печатях.

Детектор может пропускать дефекты и давать ложные срабатывания; он не заменяет контроль печати.

[Подробное описание и параметры](https://github.com/ghzserg/zmod_spaghetti/blob/main/README-RU.md).

---

## Установка классических плагинов Klipper с Python модулями

Для классических плагинов Klipper, которые работают с использованием Python модулей (например, [klipper-led_effect](https://github.com/julianschill/klipper-led_effect)), требуется специальный процесс установки с созданием символической ссылки на модуль Klipper.

### Пример: Установка led_effect

`led_effect` — это плагин для управления WS2812 RGB LED полосками через Klipper.

**Шаг 1: Клонируем репозиторий**

Выполните эти команды в chroot окружении:

```bash
# Для FF5M:
chroot /data/.mod/.zmod/
# Для FF5X:
chroot /usr/data/.mod/.zmod/

# Одинаково для всех моделей:
cd /opt/config/mod_data/plugins/
git clone https://github.com/julianschill/klipper-led_effect.git
```

**Шаг 2: Добавляем запись в Moonraker config**

В файле `mod_data/user.moonraker.conf` добавьте следующую секцию:

```ini
[update_manager led_effect]
type: git_repo
channel: stable
path: /opt/config/mod_data/plugins/klipper-led_effect
origin: https://github.com/julianschill/klipper-led_effect.git
is_system_service: False
primary_branch: master
```

**Шаг 3: Создаём символическую ссылку на модуль Klipper**

Создайте символическую ссылку для подключения модуля к Klipper:

```bash
exit
# Native Klipper
ln -s /opt/config/mod_data/plugins/klipper-led_effect/src/led_effect.py /usr/prog/klipper/klippy/extras/led_effect.py
# Klipper 14
ln -s /opt/config/mod_data/plugins/klipper-led_effect/src/led_effect.py /usr/data/zmod/klipper/klippy/extras/led_effect.py
```

Замените:

- `klipper-led_effect` на папку вашего плагина
- `led_effect.py` на имя модуля (может быть другой в зависимости от плагина)

**Шаг 4: Перезагружаем Klipper**

После создания символической ссылки необходимо перезагрузить Klipper через веб-интерфейс Fluidd/Mainsail, нажав кнопку перезагрузки.

### Важные замечания

> **Модуль должен быть совместим с версией Klipper**
> Убедитесь, что версия плагина совместима с установленной версией Klipper.

---

## Создание собственного плагина

Пример плагина: https://github.com/ghzserg/g28_tenz
(Во всех примерах ниже используется имя `g28_tenz` — замените его на имя вашего плагина.)

---

### Добавление плагина

В файле
```mod_data/user.moonraker.conf```
добавьте секцию:

```ini
[update_manager g28_tenz]
type: git_repo
channel: dev
path: /root/printer_data/config/mod_data/plugins/g28_tenz
origin: https://github.com/ghzserg/g28_tenz.git
is_system_service: False
primary_branch: main
```

- **Путь к плагину**: `/root/printer_data/config/mod_data/plugins/g28_tenz`
- **Источник**: `https://github.com/ghzserg/g28_tenz.git`

> Стабильные плагины могут быть включены в поставку zmod, но обновляются и управляются их авторами.

---

### Скрипт установки

После вызова `ENABLE_PLUGIN`, будет автоматически вызван файл `install.sh`

После вызова `DISABLE_PLUGIN`, будет автоматически вызван файл `uninstall.sh`

### Скрипт обновления

Когда менеджер обновлений обновляет плагин, файл `update.sh` будет автоматически выполнен, если он существует.

### Одноязычный плагин
Должен содержать файл:
```
g28_tenz.cfg
```
В нём — весь функционал.

### Многоязычный плагин
Файлы размещаются в подкаталогах по языкам:
```
en/g28_tenz.cfg
ru/g28_tenz.cfg
de/g28_tenz.cfg
...
```

Все строки вывода должны быть экранированы, например:
```gcode
RESPOND PREFIX="info" MSG="===Cutting the filament==="
```

---

#### Перевод

Переводы хранятся в каталоге `translate/` в файлах вида `de.csv`:

```csv
Cutting the filament;Filament schneiden
```

Формат:
```
Английская фраза;Перевод на нужный язык
```

Чтобы сгенерировать языковые файлы, выполните:
```bash
./Make.sh
```
Скрипт создаст нужные каталоги и `.cfg`-файлы.
