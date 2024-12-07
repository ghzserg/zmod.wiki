# Список макросов Zmod
## Основное
### START_PRINT

Замена родного начального g-code (если используется с экраном, то добавить M140 или M190 Sтемпература_стола и M109 или M104 Sтемпература_экструдера)
- EXTRUDER_TEMP - температура  экструдера (245)
- BED_TEMP - температура  стола (80)
- MESH - имя карты стола, которую подгружать, если не задано, то ничего не подгружается, если не существует то будет создана ("")
- DISABLE_PRIMING - запретить очистку сопла выдавливанием (False)
- DISABLE_SKEW_CORRECT - запретить SKEW коррекцию (True)
- FORCE_LEVELING - запустить построение профиля стола (False)
- FORCE_KAMP - запустить построение адаптивного профиля (False)
- FORCE_MD5 - если True - проверять MD5 сумму файла, при ошибке - удалять файл. *Пропишите в скрипты постобработки вызов addMD5.bat* он лежит в mod_data. 
Его надо скачать к себе  на компьютер, а потом в Orca прописать. Профиль процесса -> Прочее -> Скрипты пост обработки. С:\путь_до_файла\addMD5.bat;(True)
- Z_OFFSET - Установить Z офсет (0.0)
- SKIP_ZOFFSET - Для печати с родного экрана не устанавливать Z offset (True - для родного экрана / False - работа без экрана)
- SKIP_LEVELING - Не строить карту ни при каком условии. Сильнее FORCE_KAMP и FORCE_LEVELING (False)
- CLEAR - Выбрать алгоритм очистки сопла (_CLEAR1) _CLEAR1 - как в Orca, _CLEAR2 - c группы FF, _CLEAR3 - c группы FF вариант 2. Можно добавить свой макрос очистки в mod_data/user.cfg и прописать его имя в этом параметре

Пример для Orca c родным экраном. Удаляете  стартовый код и ставите то что ниже
```
M190 S[bed_temperature_initial_layer_single]
M104 S[nozzle_temperature_initial_layer]
START_PRINT EXTRUDER_TEMP=[nozzle_temperature_initial_layer] BED_TEMP=[bed_temperature_initial_layer_single] FORCE_KAMP=True
```
Пример для Orca без экрана
```
START_PRINT EXTRUDER_TEMP=[nozzle_temperature_initial_layer] BED_TEMP=[bed_temperature_initial_layer_single] FORCE_KAMP=True
```

FORCE_KAMP=True, можно поменять на False или вообще  убрать, или добавить любой  другой параметр из перечисленных выше.

#### Алгоритм снятия карты:
- Если MESH не пустой, то загружается карта с именем записанном в параметре  MESH
- Если SKIP_LEVELING = True - то карта стола не будет сниматься ни при каких условиях
- В противном  случае,
- Если стоит FORCE_CAMP = True, то снимается KAMP
- В противном случае
- Если не загружена карта  стола (родная голова всегда грузит карту MESH_DATA) или если FORCE_LEVELING = True
- То запускается построение карты  стола, но она  сама не сохраняется

### END_PRINT

Замена родного конечного g-code
### KAMP

Адаптивная кровать
- EXTRUDER_TEMP - температура  экструдера (240)
- BED_TEMP - температура  стола (80)

Добавлять первой строчкой в Orca
```
KAMP EXTRUDER_TEMP=[nozzle_temperature_initial_layer] BED_TEMP=[bed_temperature_initial_layer_single]
```

### AUTO_FULL_BED_LEVEL

Калибровка стола
- EXTRUDER_TEMP - температура  экструдера (230)
- BED_TEMP - температура  стола (80)
- PROFILE - для какого профиля (auto)

Добавлять первой строчкой в Orca
```
AUTO_FULL_BED_LEVEL EXTRUDER_TEMP=[nozzle_temperature_initial_layer] BED_TEMP=[bed_temperature_initial_layer_single]
```

### CANCEL

Отменить печать

### CLEAR_NOIZE

Очистка сопла как в родной прошивке
- EXTRUDER_TEMP - температура экструдера (230)
- BED_TEMP - температура стола (80)

### LED_ON

Включить подсветку

### LED_OFF

Выключить подсветку

### LED

Включить подсветку на несколько процентов
- S - процент (50)

### PAUSE

Поставить печать на паузу

### RESUME

Восстановить печать после паузы

### PLAY_MIDI

Проиграть MIDI файл
- FILE - имя файла (For_Elise.mid) файлы хранятся в mod_data/midi/

### REBOOT

Перезагрузить принтер

## Калибровки
### BED_LEVEL_SCREWS_TUNE

Калибровка винтов стола
- EXTRUDER_TEMP - температура  экструдера (240)
- BED_TEMP - температура  стола (80)

### LOAD_CELL_TARE

Cброс веса тензадатчиков. Вызывается при калибровке стола

### PID_TUNE_BED

Калибровка PID стола
- TEMPERATURE - температура стола (80)

### PID_TUNE_EXTRUDER

Калибровка PID экструдера

- TEMPERATURE - температура экструдера (245)

### ZSHAPER

Калибровка шейперов. 

Шейперы лежат в конфигурации mod_data/. 

Скачайте оттуда csv файлы. 

[Программа для построения графиков](https://github.com/theycallmek/Klipper-Input-Shaping-Assistant/releases)

## Система
### CAMERA_ON

Использовать альтернативную реализацию камеры
- WIDTH - ширина изображения (640)
- HEIGHT - высота изображения (480)
- FPS - кадров в секунду (15)

### CAMERA_OFF

Отключить альтернативную реализацию камеры
- WIDTH - ширина изображения (640)
- HEIGHT - высота изображения (480)
- FPS - кадров в секунду (15)

### SHUTDOWN

Выключить принтер

### REMOVE_ZMOD

Удалить zmod
### SKIP_ZMOD

Перезагрузка в оригинальную систему. Без запуска zmod.
### SOFT_REMOVE

Удалить zmod. Не удалять root, audio, md5
### DISPLAY_ON

Включить стандартный экран и перезагрузить принтер
### DISPLAY_OFF

Выключить стандартный экран. Экономит 20 мегабайт
### MEM

Посмотреть расход памяти
### DATE_GET

Посмотреть текущее время
### DATE_SET

Установить дату и время в формате 2024.01.01-00:00:00
- DT - дата 2024.01.01-00:00:00

### WEB

Сменить веб интерфейс fluidd/mainsail
### SET_TIMEZONE

Смена часового пояса
- ZONE - часовая зона (Asia/Yekaterinburg)
### TAR_CONFIG

Сохраняет файлы конфигурации в архив. 

Скачать архив можно в 'Конфигурация' -> 'mod_data' -> config.tar
### ZSSH_ON

Включить перенаправление SSH
- SSH_SERVER - IP удаленного SSH сервера
- SSH_PORT - порт удаленного SSH сервера
- SSH_USER - имя  пользователя на удаленном сервере
- VIDEO_PORT - порт на удаленном сервере. который будет использоваться для видео (8080)
- MOON_PORT - порт на удаленном сервере. который будет использоваться для moonraker (7125)
### ZSSH_OFF

Выключить SSH клиента
### ZSSH_RESTART

Перезапуск SSH клиента

### CHECK_MD5

Проверить MD5 сумму. 
Подробнее в START_PRINT
- DELETE - удалять битый файл (yes)

### STOP_ZMOD

Выгрузить из памяти moonraker и fluidd/mainsaill. Телеграм бот тоже  перестанет работать

### START_ZMOD

Включить обратно moonraker и fluidd/mainsaill после STOP_ZMOD.

## Telegram Bot
### Описание
Суть:
У нас очень медленное  железо и очень мало памяти. Поэтому на железе запускать moonraker-telegram-bot нет смысла. 
Но мы его можем запустить на внешнем сервере.
Для этого нужен любой  сервер (реальный/виртуальный), до которого сможет достучаться принтер по SSH

Новая версия автоматом создает SSH ключи (они используются для авторизации без паролей).
Ключи лежат тут:
‎/mod_data/ssh,pub.txt - это открытый ключ. Текст из него необходимо поместить на сервере в файл ~/.ssh/authorized_keys
‎/mod_data/ssh.key - закрытый ключ. Используется принтером для подключения к серверу.

Сами ключи вам по сути не нужны.
Вам достаточно вызвать макрос 
ZSSH_ON передав следующие параметры
SSH_SERVER - ip или имя вашего сервера
SSH_PORT - порт ssh на сервере - обычно 22
SSH_USER - имя  пользователя на ssh сервере
VIDEO_PORT - порт который будет использоваться на сервере для приема видеоданных с камеры (8080)
MOON_PORT- порт который будет использоваться на сервере для приема данных от мунракера.

Запуск ssh съедает около 300 килобайт памяти

**Если принтер и сервер находятся в одной сети, то использовать SSH не обязательно. Читайте  файл конфигурации telegram.conf**
Файл конфигурации можно скачать с принтера mod_data/telegram.

### Регистрация бота

Как зарегистрировать свой бот
1. Идете  к https://t.me/BotFather
2. /newbot
3. Вводите любое имя, которое  вам нравится
4. Вводите имя бота  ff5msuper_bot - обязательно _bot  в конце. 
5. Получаете  длинный ID - его нужно будет прописать в настройках бота

### Развертывание сервера
Очень краткая инструкция

Берете файл [docker-compose.yml](https://github.com/ghzserg/ff5m/blob/main/telegram/docker-compose.yml) из mod_data/telegram c принтера.

Устанавливаете docker, далее инструкция для Debian
```
apt update 
apt upgrade -y
apt install docker.io docker-compose docker -y
```

Создаете  каталог для бота.
```
mkdir bot1
cd bot1
```

Помещаете  туда  docker-compose.yml


Создаете подкаталоги
```
mkdir config log timelapse_finished timelapse
chmod 777 config log timelapse_finished timelapse
```

В каталог config помещаете [telegram.conf](https://github.com/ghzserg/ff5m/blob/main/telegram/telegram.conf) из mod_data/telegram и правите его под себя.

Больше информации о настройке бота можно почитать [тут](https://github.com/nlef/moonraker-telegram-bot/wiki)

Из каталога bot1 запускаете
```
docker-compose up -d
```

Добавляете пользователя 
```
useradd vasya
su - vasya 
mkdir  .ssh
cat >.ssh/authorized_keys
```
Вводите  открытый ключ. Потом  Ctrl +d 

После этого запускаете на принтере ZSSH_ON передав следующие параметры
- SSH_SERVER - ip или имя вашего сервера
- SSH_PORT - порт ssh на сервере - обычно 22
- SSH_USER - имя  пользователя на ssh сервере
- VIDEO_PORT - порт который будет использоваться на сервере для приема видеоданных с камеры (8080)
- MOON_PORT- порт который будет использоваться на сервере для приема данных от мунракера.
