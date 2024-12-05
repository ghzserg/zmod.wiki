Список макросов Zmod
1. START_PRINT - замена родного начального g-code (если используется с экраном, то добавить M140 Sтемпература_стола и M109 Sтемпература_экструдера)
- EXTRUDER_TEMP - температура  экструдера (245)
- BED_TEMP - температура  стола (80)
- DISABLE_PRIMING - запретить очистку сопла выдавливанием (False)
- DISABLE_SKEW_CORRECT - запретить SKEW коррекцию (True)
- FORCE_LEVELING - запустить построение профиля стола (False)
- FORCE_KAMP - запустить построение адаптивного профиля (False)
- Z_OFFSET - Установить Z офсет (0.0)
- FORCE_MD5 - если true - проверять MD5 сумму файла, при ошибке - удалять файл. Пропишите в крипты постобработки вызов addMD5.bat (true)
Пример для Orca c родным экраном
```
M190 S[bed_temperature_initial_layer_single]
M104 S[nozzle_temperature_initial_layer]
START_PRINT EXTRUDER_TEMP=[nozzle_temperature_initial_layer] BED_TEMP=[bed_temperature_initial_layer_single] FORCE_KAMP=true
```
Пример для Orca без экрана
```
START_PRINT EXTRUDER_TEMP=[nozzle_temperature_initial_layer] BED_TEMP=[bed_temperature_initial_layer_single] FORCE_KAMP=true
```
2. STOP_PRINT - замена родного конечного g-code
3. LOAD_CELL_TARE - сброс веса тензадатчиков. Вызывается при калибровке стола
4. CLEAR_NOIZE - очистка сопла как в родной прошивке
- EXTRUDER_TEMP - температура  экструдера (230)
- BED_TEMP - температура  стола (80)
5. AUTO_FULL_BED_LEVEL - калибровка стола
- EXTRUDER_TEMP - температура  экструдера (230)
- BED_TEMP - температура  стола (80)
- PROFILE - для какого профиля (auto)
6. PID_Tune_BED - Калибровка PID стола
- TEMPERATURE - температура  стола (80)
7. PID_Tune_EXTRUDER - Калибровка PID экструдера
- TEMPERATURE - температура  экструдера (245)
8. SHUTDOWN - Выключить принтер
9. REBOOT - Перезагрузить принтер
10. REMOVE_ZMOD - Удалить zmod
11. SKIP_ZMOD - Перезагрузка в оригинальную систему. Без запуска zmod.
12. SOFT_REMOVE - Удалить zmod. Не удалять root, audio, md5
13. LED_ON - Включить подсветку
14. LED_OFF - Выключить подсветку
15. LED - Включить подсветку на несколько процентов
- S - процент (50)
16. DISPLAY_ON - Включить стандартный экран и перезагрузить принтер
17. DISPLAY_OFF - Выключить стандартный экран. Экономит 20 мегабайт
18. MEM - Посмотреть расход памяти
19. PLAY_MIDI - Проиграть MIDI файл
- FILE - имя файла (For_Elise.mid)
20. CAMERA_ON - Использовать альтернативную реализацию камеры
- WIDTH - ширина изображения (640)
- HEIGHT - высота изображения (480)
- FPS - кадров в секунду (15)
21. CAMERA_OFF - Отключить альтернативную реализацию камеры
- WIDTH - ширина изображения (640)
- HEIGHT - высота изображения (480)
- FPS - кадров в секунду (15)
22. DATE_GET - посмотреть время
23. DATE_SET - Установить дату и время в формате 2024.01.01-00:00:00
24. WEB - Сменить веб интерфейс fluidd/mainsail
25. STOP - Отключить моторы, кулер, и нагрев
26. ZSHAPER - Калибровка шейперов. Шейперы лежат в конфигурации mod_data/. Скачайте оттуда csv файлы. Программа для построения графиков. (https://github.com/theycallmek/Klipper-Input-Shaping-Assistant/releases)
27. SET_TIMEZONE -  Смена часового пояса
- ZONE - часовая зона (Asia/Yekaterinburg)
28. KAMP - Адаптивная кровать
- EXTRUDER_TEMP - температура  экструдера (240)
- BED_TEMP - температура  стола (80)
- PROFILE - для какого профиля (kamp)
Добавлять первой строчкой в Orca
KAMP EXTRUDER_TEMP=[nozzle_temperature_initial_layer] BED_TEMP=
29. BED_LEVEL_SCREWS_TUNE - Калибровка винтов стола
- EXTRUDER_TEMP - температура  экструдера (240)
- BED_TEMP - температура  стола (80)
30. TAR_CONFIG - Сохраняет файлы конфигурации в архив. Скачать архив можно в 'Конфигурация' -> 'mod_data' -> config.tar
31. ZSSH_ON - ZSSH_ON SSH_SERVER SSH_PORT SSH_USER VIDEO_PORT MOON_PORT
32. ZSSH_OFF - выключить SSH клиента
33. ZSSH_RESTART - перезапуск SSH клиента

### Telegram Bot
Суть:
У нас очень медленное  железо и очень мало памяти. Поэтому на железе запустить moonraker-telegram-bot нет смысла. 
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
Если принтер и сервер находятся в одной сети, то использовать SSH не обязательно. Читайте  файл конфигурации telegram.conf

### Регистрация бота

Как зарегистрировать свой бот
1. Идете  к https://t.me/BotFather
2. /newbot
3. Вводите любое имя, которое  вам нравится
4. Вводите имя бота  ff5msuper_bot - обязательно _bot  в конце. 
5. Получаете  длинный ID - его нужно будет прописать в настройках бота

### Развертывание сервера
Очень краткая инструкция
Берете файл docker-compose.yml из mod_data/telegram c принтера

docker-compose up -d

 - Берете конфиг из mod_data/telegram
(https://github.com/nlef/moonraker-telegram-bot/wiki)

Добавляете пользователя 
useradd vasya
su - vasya 
mkdir  .ssh
cat >.ssh/authorized_keys
Вводите  открытый ключ. Потом  Ctrl +d 
