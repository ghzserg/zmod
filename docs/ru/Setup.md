### [Установка](#установка-мода)

## Возврат принтера к заводским установкам (необходимо для установки мода)

0. [Удалить KlipperMod](https://github.com/xblax/flashforge_ad5m_klipper_mod/blob/master/docs/UNINSTALL.md), если он был установлен
1. Сбросить принтер до настроек по умолчанию
2. Отформатировать USB Flash в FAT/FAT16/FAT32(MBR)
3. Поместить файл из [Native firmware](/ru/Native_FW/) в корневую папку USB Flash

    - [Adventurer5M-3.1.9-2.2.3-20250807-Factory.tgz](https://github.com/ghzserg/FF/releases/download/R/Adventurer5M-3.1.9-2.2.3-20250807-Factory.tgz) для FF5M
    - [Adventurer5MPro-3.1.3-2.2.3-20250107-Factory.tgz](https://github.com/ghzserg/FF/releases/download/R/Adventurer5MPro-3.1.3-2.2.3-20250107-Factory.tgz) для FF5M **Pro** 
    - [AD5X-1.1.7-1.1.0-3.0.6-20250912-Factory.tgz](https://github.com/ghzserg/FF/releases/download/R/AD5X-1.1.7-1.1.0-3.0.6-20250912-Factory.tgz) для AD5X
    - [Creator5-1.9.9-1.3.0-20260907.tgz](https://github.com/ghzserg/FF/releases/download/R/Creator5-1.9.9-1.3.0-20260907.tgz) для Creator 5
    - [Creator5Pro-1.9.9-1.3.0-20260907.tgz](https://github.com/ghzserg/FF/releases/download/R/Creator5Pro-1.9.9-1.3.0-20260907.tgz) для Creator 5 Pro

>Важно: **Распаковывать файлы не нужно!**

4. Выключить принтер
5. Вставить флешку в принтер
6. Включить принтер
7. Дождаться установки родной прошивки. _Если ставится долго или не ставится вообще - смените флешку_
8. Настроить Wi-Fi или LAN *новый бобер*
9. Провести первоначальные калибровки
10. Получить последние обновления для принтера. Если вы не хотите, чтобы принтер [измерял стол перед каждой печатью](/ru/FAQ/#перед-каждой-печатью-измеряет-стол-по-центру), то нужно установить прошивку 1.1.7 (если она еще не установлена) для AD5X, или 3.2.3 для [AD5M](https://github.com/ghzserg/FF/releases/download/R/Adventurer5M-3.2.3-2.2.3-20251016-Factory.tgz)/[AD5M Pro](https://github.com/ghzserg/FF/releases/download/R/Adventurer5MPro-3.2.3-2.2.3-20251017-Factory.tgz)

---

## Установка мода

[Video](https://www.youtube.com/watch?v=2sfb2OtY7wM)
<div class="video-embed">
	<iframe width="560" height="315" src="https://www.youtube.com/embed/2sfb2OtY7wM" title="Install zmod to AD5X / AD5M / AD5M Pro @Belovv_ilya" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
</div>

1. **[Вернуть принтер к заводским настройкам](/ru/Setup/#возврат-принтера-к-заводским-установкам-необходимо-для-установки-мода)** [Внимание AD5X](/ru/Setup/#внимание-ad5x)
2. Отформатировать USB Flash в FAT/FAT16/FAT32(MBR)
3. Поместить [файл](https://github.com/ghzserg/zmod/releases/) в корневую папку USB Flash.

   - для FF5M: Adventurer5M-**zmod**-\*.tgz
   - для FF5MPro: Adventurer5MPro-**zmod**-\*.tgz
   - для [AD5X](/ru/AD5X/): AD5X-**zmod**-\*.tgz
   - для Creator 5: Creator5-**zmod**-\*.tgz
   - для Creator 5 Pro: Creator5Pro-**zmod**-\*.tgz

  _А лучше поместить все 5 файлов на флешку, тогда принтер сам запустит нужный файл_

  > Важно: **Распаковывать файлы не нужно!**

4. Выключить принтер
5. Вставить флешку в принтер
6. Включить принтер
7. Дождаться установки мода

   <img width="800" height="480" alt="install" src="../../images/9d6b9ad7-e9ec-4bc2-bd8f-54c945b5add5.png" />
   
   <img width="800" height="480" alt="screenshot" src="../../images/19d66329-72f9-4e92-aba6-35b7820ce9a0.png" />
   
   На AD5X/Creator 5/Creator 5 Pro установка может занимать до 40 минут. _Если ставится долго или не ставится вообще - смените флешку_

   Если пропустили окно с зеленой галочкой и принтер автоматически перезагрузился, то загрузится стандартный экран принтера, в этом случае можно переходить сразу к пункту 12.

9. Вытащить флешку
10. Выключить принтер
11. Включить принтер
12. **Открыть в браузере IP-адрес принтера**
    <img width="800" height="480" alt="main" src="../../images/a0466fa8-03e8-458d-8cc5-c1efb8f565ac.png" />
    <img width="800" height="480" alt="ip" src="../../images/1d7dd5fa-86f4-4b1a-bd42-364619b20229.png" />
    
    Если веб-интерфейс не открывается, значит, родная прошивка деактивировала мод. Чтобы его включить, нужно записать на USB-флешку файл:

    - [AD5X-enable-zmod.tgz](https://github.com/ghzserg/FF/releases/download/R/AD5X-enable-zmod.tgz)
    - [Creator5-enable-zmod.tgz](https://github.com/ghzserg/FF/releases/download/R/Creator5-enable-zmod.tgz)
    - [Creator5Pro-enable-zmod.tgz](https://github.com/ghzserg/FF/releases/download/R/Creator5Pro-enable-zmod.tgz)
     
13. Переведите мод на ваш язык.
    
    <img width="564" height="583" alt="{8E14F84D-E8D1-4129-B192-AA335243A3D9}" src="../../images/e6dd3f8a-3cc3-4a05-b5fb-ad8ba372ede6.png" />
    
    Или в консоли наберите ```LANG LANG=ru```
    
    <img width="881" height="502" alt="image" src="../../images/cf3f797d-80e0-4864-85b4-cd28886590f4.png" />
    
    Установите часовой пояс: ```SET_TIMEZONE ZONE=Europe/Moscow``` (список зон — `SET_TIMEZONE` без параметров). [Подробнее](/ru/System/#set_timezone)

14. Настройте мод
    
    <img width="558" height="219" alt="{B34D2AF2-F2A6-433D-B9F8-86A83389D5A7}" src="../../images/a79ec692-a284-4cb8-a0ad-3be10f33d813.png" />
    
    Тут отображаются параметры, которые используются при старте, окончании печати и глобальные параметры. Рекомендуется просто прочитать настройки, но не менять их. Значение каждой настройки можно [посмотреть тут](/ru/Global/)

    <img width="561" height="443" alt="{623507C1-D3AB-4FEF-9A92-E949A85DCB49}" src="../../images/3a8028bf-b078-4edc-827b-07e9d49c52f9.png" />

    Нужно дойти до последнего экрана и нажать `Ok` или `Reboot`. Если этого не сделать, то это окно будет появляться при каждой загрузке

    <img width="564" height="228" alt="{BCEBDCCC-0703-46F3-8B7B-3BC58E78F27A}" src="../../images/72d386a4-18ba-40a9-8f85-a6109a4e4c57.png" />

    Если хотите снова увидеть это окно, наберите в консоли `GLOBAL`

15. Перейдите в `Настройки` -> `Обновления ПО` 
16. Нажмите `Проверить обновления`, подождите, пока обновления проверяются
17. Нажать **Обновление** и обновить все компоненты.
    <img width="1239" height="535" alt="image" src="../../images/b42c4ce9-1c0a-45c0-a20c-36919a27d648.png" />

    Если показывает много ошибок, то это нормально. Плагины не входят в состав прошивки и скачиваются отдельно. Нужно нажать `Проверить обновления`.
    И по одному восстановить и обновить все модули. Принтер при этом будет перезагружаться.
    
    <img width="671" height="844" alt="image" src="../../images/d6fe3ad0-64be-4c07-8f5e-53647a6bd6ee.png" />

18. Активируйте [плагин с рекомендациями](https://github.com/ghzserg/recommend/blob/main/Readme_ru.md)
    
    <img width="560" height="224" alt="{E27E192D-3FC2-49AC-BEAF-F7B574FFEF45}" src="../../images/dade8a2e-fc67-4df5-aad4-85cc5cd81d66.png" />

    Или введите в консоли ```ENABLE_PLUGIN name=recommend```

    <img width="864" height="87" alt="image" src="../../images/ca96c67f-cc58-4655-8fdf-9554d1a489a3.png" />

19. [Настройте Orca](/ru/Recommendations/#отправляйте-файлы-на-печать-через-octoklipper)

    Также можно использовать [Z-Mod Printer Agent](OrcaSlicer.md) для отправки на печать и управления принтером из OrcaSlicer.

	[Готовые профили](https://github.com/ghzserg/zmod_preprocess/tree/main/profiles/)

    В OrcaSlicer с плагином [Z-Mod Printer Agent](OrcaSlicer.md) можно выполнить [автоматическую настройку G-code](OrcaSlicer.md#автоматическая-настройка-g-code) вместо ручного редактирования.
    
    Весь стартовый код нужно заменить на этот:

    ```
    START_PRINT EXTRUDER_TEMP=[nozzle_temperature_initial_layer] BED_TEMP=[bed_temperature_initial_layer_single]
    {single_extruder_multi_material ? "; T0" : "T" + initial_extruder}
    M190 S[bed_temperature_initial_layer_single]
    M104 S[nozzle_temperature_initial_layer] T{single_extruder_multi_material ? 0 : initial_extruder}
    SET_PRINT_STATS_INFO TOTAL_LAYER=[total_layer_count]
    ```
    
    ```START_PRINT EXTRUDER_TEMP= BED_TEMP=``` **должно писаться в одну строку**

    Конечный код на этот:

    ```END_PRINT```

    <img width="612" height="443" alt="image" src="../../images/0dfd8840-c183-4d33-92aa-46f882b8c32c.png" />

    Код перед сменой слоя на этот:

    ```SET_PRINT_STATS_INFO CURRENT_LAYER={layer_num + 1}```

    <img width="449" height="153" alt="image" src="../../images/705fb49e-2c6b-451b-9b99-9d8d1f0e80f8.png" />

    <a id="orca-file-header-gcode"></a>При печати 3MF, нарезанного в OrcaSlicer 2.6.0 или новее, полные границы первого слоя для KAMP уже содержатся в метаданных ([#17719](https://github.com/OrcaSlicer/OrcaSlicer/pull/17719)). Добавлять `ZMOD_BOUNDS` ради KAMP в этом случае не требуется. Для обычного G-code и совместимости со старыми версиями сохраняйте настройку ниже.

    Для быстрого расчёта области KAMP откройте в OrcaSlicer настройки принтера → **Вставка G-кода** → **G-код заголовка файла**. Замените содержимое поля на эти две строки.

    ```gcode
    ; estimated printing time (normal mode) = {print_time_day}d {print_time_hour}h {print_time_minute}m {print_time_sec}s
    ; ZMOD_BOUNDS {first_layer_print_min[0]} {first_layer_print_min[1]} {first_layer_print_max[0]} {first_layer_print_max[1]}
    ```

    Сохраните профиль принтера и заново нарежьте модель. OrcaSlicer подставит координаты границ первого слоя.

    Включить исключение объектов:
    
    <img width="473" height="395" alt="image" src="../../images/ca4c5330-dc88-4372-a3c8-51527ae76146.png" />

    Необходимо переключиться на протокол `Octo/Klipper`:

      - Протокол: `Octo/Klipper`
      - Сетевой агент: `Moonraker`

    Для Creator 5 / Creator 5 Pro / AD5X:
    
      - Имя хоста: `IP_принтера`

    <img width="612" height="447" alt="{D625ED9D-902D-4412-A99E-20FB0C5ED85F}" src="../../images/1c26beca-9aff-4c7c-846d-273efa8624f8.png" />

    Для FF5M / FF5M Pro:

      - Имя хоста: `IP_принтера:7125`
      - Url-адрес хоста: `IP_принтера` или `IP_принтера:80`

    <img width="678" height="471" alt="{8FB1D8A5-A02F-41A8-8309-CD556007FD1B}" src="../../images/a9c3fc5e-3ec0-41ed-bbd7-779ee210c9a1.png" />

20. [Включите контроль MD5](/ru/Recommendations/#включите-контроль-md5)
   
    >Замечание: Только при отправке G-Code. Для 3mf не требуется.
    
    <img width="476" height="355" alt="image" src="../../images/0b59a617-5613-4def-aa01-7fe038898863.png" />

21. [Прочитайте рекомендации](/ru/Recommendations/)
22. [Прочитайте FAQ](/ru/FAQ/)
23. [Откалибруйте принтер](/ru/SetupCalibrations/)
24. Прочитайте особенности [AD5X](/ru/AD5X/) и [Creator 5 Pro](/ru/C5PRO/)

### Внимание AD5X

[@Khamai](https://t.me/Khamai)

После установки родной прошивки возможна некорректная парковка печатающей головы к приемнику филамента (недожим шторки приемника, выдавливание филамента на стол и т.п.).

[Через инженерное меню на родной прошивке](/ru/AD5X/#настройка-корзины-на-родной-прошивке-ad5x)

Если вы столкнулись с данной ситуацией, необходимо откалибровать парковку по следующему алгоритму:

1. Скачать архив [Set.XY.Offset.zip](https://github.com/ghzserg/FF/releases/download/R/Set.XY.Offset.zip) и распаковать его в корень флешки
2. Вставить флешку в выключенный принтер и включить его.
3. На экране принтера появится интерфейс для калибровки. Необходимо нажать Reset.
4. Стрелками управления припарковать печатающую голову к приемнику таким образом, чтобы печатающая голова достаточно прижимала рычажок шторки, сопло было за подвижной шторкой, а сама шторка была заподлицо с передней поверхностью приемника.
5. Зафиксировать результат калибровки кнопкой Set.
6. Вынуть флешку и перезагрузить принтер.

---

## Обновление мода

Если мод пишет `Обновите Z-Mod с флешки`, то нужно обновить Z-Mod с флешки, даже если вы его недавно обновляли.

**При обновлении с флешки все данные сохраняются.**

**Проще всего обновить мод через флешку макросом [ZFLASH](/ru/Zmod/#zflash)**

В этом случае вам нужно вставить флешку в принтер, перезагрузить принтер и вызвать макрос `ZFLASH`.

- Макрос посмотрит последнюю актуальную версию
- Скачает последний релиз для вашей модели принтера
- Проверит контрольные суммы
- Перезагрузит принтер
- Новая версия установится автоматически после перезагрузки (флешку вытаскивать нет необходимости, ее можно оставить в принтере для следующих обновлений)
- Далее переходите во Fluidd/Mainsail на вкладку `Настройки` -> `Обновление ПО`. Нажмите `Проверить обновления` и установите последние обновления `Z-Mod`

<img width="1239" height="535" alt="image" src="../../images/b42c4ce9-1c0a-45c0-a20c-36919a27d648.png" />

Если показывает много ошибок, то это нормально.

Так как плагины не входят в состав прошивки и скачиваются отдельно.

Нужно нажать `Проверить обновления`. И по одному восстановить и обновить модули. Принтер при этом будет перезагружаться.

<img width="671" height="223" alt="image" src="../../images/5744dc8e-ba58-4359-b78a-652be846ca07.png" />

Посмотреть текущую версию операционной системы мода можно на вкладке "Система" -> "Дистрибутив"

Текущая версия Z-Mod (вкладка "Настройки" -> "Обновление" -> "Z-Mod"), **должна совпадать** первыми двумя цифрами с версией на вкладке «Система».

<u>Если не совпадает, то мод **будет работать некорректно**, в этом случае не надо жаловаться на Z-Mod</u>

Обновление через флешку:

1. Отформатировать USB Flash в FAT/FAT16/FAT32(MBR)
2. Поместить [файл](https://github.com/ghzserg/zmod/releases/) в корневую папку USB Flash.

   - для FF5M: Adventurer5M-**zmod**-\*.tgz
   - для FF5MPro: Adventurer5MPro-**zmod**-\*.tgz
   - для [AD5X](/ru/AD5X/): AD5X-**zmod**-\*.tgz
   - для Creator 5: Creator5-**zmod**-\*.tgz
   - для Creator 5 Pro: Creator5Pro-**zmod**-\*.tgz

3. Выключить принтер
4. Вставить флешку в принтер
5. Включить принтер
6. Дождаться перезагрузки принтера (вытаскивать флешку не надо)
7. Дождаться установки мода
8. Дождаться, когда принтер напишет, что установка прошла
9. Вытащить флешку
10. Выключить принтер
11. Включить принтер
12. Переходите во Fluidd/Mainsail на вкладку `Настройки` -> `Обновление ПО`. Нажмите `Проверить обновления` и установите последние обновления `Z-Mod`

---

## Помочь разработке

[СБП, Банковская карта, T-pay](https://pay.cloudtips.ru/p/3cbf9e9f)

<img width="262" height="262" alt="qrCode" src="../../images/e7c1ebf3-3a54-4b46-b071-06656ac06ae1.png" />

BTC `17wXTd9BqYp1K3zCLTxVyGLEXUDjf7XNLL`

<a href="https://boosty.to/ghzserg">Support via Boosty (international Visa/Mastercard)</a>

<img width="150" height="150" alt="ghzserg-donate" src="../../images/86e7fe3a-327b-4a0e-b8c4-ee74078167c0.png" />

---

## Удаление - временное отключение мода

- [SKIP_ZMOD](/ru/Zmod/#skip_zmod) - макрос перезагрузки без запуска moonraker и fluidd
- [REMOVE_ZMOD](/ru/Zmod/#remove_zmod) - макрос удаления мода

Рекомендуется **удалять мод через макрос `REMOVE_ZMOD`**, удаление через флешку использовать, только если нет возможности запустить макрос (_после удаления через флешку может остаться логотип Z-Mod_).

Внимание!

- Если у вас используется Klipper 14, то надо выполнить ```UPDATE_MCU```. Это позволит избежать ситуации, когда MCU и Klipper разных версий.
- Если у вас включены плагины, то сначала нужно их отключить ```DISABLE_PLUGIN name=g28_tenz```

Полностью удалить мод ```REMOVE_ZMOD FULL=1```

Удаление мода через флешку:

- Отформатируйте флешку в FAT/FAT16/FAT32(MBR)
- Поместите файл [flashforge_init.sh](https://github.com/ghzserg/zmod/blob/main/Native_firmware/rem_zmod/flashforge_init.sh) на эту флешку
- Выключите принтер
- Вставьте флешку в принтер
- Включите принтер
- Принтер 3 раза уйдет на перезагрузку
- Извлеките флешку и пользуйтесь стоковой прошивкой

---

## Как обновлять сток?

1. Отключите все активные плагины, кроме recommend, timelapse, notify, telegram_notify (```DISABLE_PLUGIN name=имя_плагина```)
2. Если у вас используется **Klipper 14**, то перед обновлением родной прошивки надо выполнить ```UPDATE_MCU```. Это позволит избежать ситуации, когда MCU и Klipper разных версий.
3. Включите китайские облака, если хотите обновиться с родного экрана ```SAVE_ZMOD_DATA CHINA_CLOUD=1```

Если родной экран не находит обновления:

- Ваш серийный номер еще не попал под раздачу обновлений
- [Установите обновление родной прошивки с флешки](/ru/Native_FW/)

**Для [AD5X](/ru/AD5X/)/Creator 5/Creator 5 Pro требуется [активация Z-Mod](/ru/Native_FW/) с флешки после обновления стока**:

- [AD5X-enable-zmod.tgz](https://github.com/ghzserg/FF/releases/download/R/AD5X-enable-zmod.tgz)
- [Creator5-enable-zmod.tgz](https://github.com/ghzserg/FF/releases/download/R/Creator5-enable-zmod.tgz)
- [Creator5Pro-enable-zmod.tgz](https://github.com/ghzserg/FF/releases/download/R/Creator5Pro-enable-zmod.tgz)

Если обновление пришло через родной экран, то после сообщения о необходимости перезагрузить устройство выполните макрос ```RESET_PASSWD```: он активирует мод автоматически.

---

## Восстановление загрузки

Авторы инструкции: [@darksimpson](https://t.me/darksimpson), [Александр](https://github.com/DrA1ex), [@Ikaros413](https://t.me/Ikaros413), [@SoloMen88](https://t.me/SoloMen88)

Для тех, у кого принтер при включении зависает на заставке и недоступен по LAN-кабелю.

![resized-image](../../images/f63b16e6-2425-41c8-a166-226fb041f5ad.jpg)

![](../../images/ff.jpg)

Попробуйте восстановить прошивку через установку полной прошивки:

- [FF5M](/ru/Native_FW/#установка-полной-прошивки-на-ff5m)
- [AD5X](/ru/Native_FW/#установка-полной-прошивки-на-ad5x)

Алгоритм восстановления:

1. **Обесточить принтер**
2. Подготовить преобразователь UART/USB (нужен на 3.3V или с джампером 5V/3.3V)

![](../../images/ch340.jpg)

**ВНИМАНИЕ!** Конвертер должен быть на 3.3 вольта: подадите 5 вольт — и процессор сгорит!

3. Открыть заднюю стенку FlashForge
4. Подключиться к выводу UART на плате (подключаем RX, TX, GND, **3.3V не подключать**)

![](../../images/connect.jpg)

ОБЯЗАТЕЛЬНО ПЕРЕКИДЫВАЕМ ДЖАМПЕР (если он у вас есть) С 5V НА 3.3V. Если подадите 5V, то попадёте на замену материнской платы.
Как должно выглядеть подключение в конечном итоге:

- RX/TX подключаются крест-накрест RX-TX TX-RX
- GND преобразователя к GND на плате
- 3.3V никуда не подключается

![](../../images/connect_photo.jpg)

5. В системе должен появиться новый COM-порт.

![](../../images/port.jpg)

6. Запускаем программу [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html), там вписываем ваш COM-порт (в примере выше COM6), скорость `115200`, тип подключения - `Serial`.

7. Подаем штатное питание на принтер.

8. В терминале нужно дождаться строки:
```
Hit any key to stop autoboot
```
затем быстро нажать `Enter`.

9. После этого вы окажетесь в `U-Boot`. Из него самого можно многое сделать (пишите `help`)

Но нам достаточно переопределить стартовую команду для ядра Linux, чтобы получить шелл.

Пишем в U-Boot через терминал:

```
setenv init /bin/sh
boot
```

10. Если все сделали правильно, то получите `sh` после загрузки ядра Linux.

11. Файловая система смонтирована в режиме только для чтения, так что нужно будет её перемонтировать:

```
mount -t proc proc /proc
mount -o remount,rw /
```

12. Исправляем то, что сломалось, например `rm -f /etc/init.d/S01bad_script`, или `rm -f /usr/data/zmod/zmod/.shell/S98camera`, если у вас не проходит запуск из-за камеры.

13. Нужно сохранить изменения: ```sync```

14. И перезагрузиться: ```reboot```

