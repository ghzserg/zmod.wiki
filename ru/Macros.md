> [🏠](Home) 🌍 **Languages:** [🇬🇧 English](en/Macros) | [🇷🇺 Русский](ru/Macros)

# Список макросов ZMOD

Макрос - это небольшая программа на языке Klipper/Gcode. 

Он может вызываться:
- Из файла GCODE
- Из консоли Fluidd/Mainsaill (нажать английскую букву `C` в fluidd)

> [!NOTE]
> *Значение указанное в скобках - это значение по умолчанию*
---
<p align="center"><strong>🔷 Обзорная таблица макросов 🔷</strong></p>

***

<h1 align="center"><a href="Main_ru">Основные</a></h1>
<table style="width: 100%; table-layout: fixed;" align="center">
<tbody>
 <tr>
  <td align="center"><a href="ru/macros/Main#start_print">START_PRINT</a></td>
  <td align="center"><a href="ru/macros/Main#end_print">END_PRINT</a></td>
  <td align="center"><a href="ru/macros/Main#close_dialogs">CLOSE_DIALOGS</a></td>
  <td align="center"><a href="ru/macros/Main#fast_close_dialogs">FAST_CLOSE_DIALOGS</a></td>
 </tr>
 <tr>
  <td align="center"><a href="ru/macros/Main#led">LED</a></td>
  <td align="center"><a href="ru/macros/Main#led_off">LED_OFF</a></td>
  <td align="center"><a href="ru/macros/Main#led_on">LED_ON</a></td>
  <td align="center"><a href="ru/macros/Main#play_midi">PLAY_MIDI</a></td>
 </tr>
 <tr>
  <td align="center"><a href="ru/macros/Main#clear_nozzle">CLEAR_NOZZLE</a></td>
  <td align="center"><a href="ru/macros/Main#new_save_config">NEW_SAVE_CONFIG</a></td>
  <td align="center"><a href="ru/macros/Main#leveling_print_file">LEVELING_PRINT_FILE</a></td>
  <td align="center"><a href="ru/macros/Main#cancel">CANCEL</a></td>
 </tr>
 <tr>
  <td align="center"><a href="ru/macros/Main#pause">PAUSE</a></td>
  <td align="center"><a href="ru/macros/Main#resume">RESUME</a></td>
  <td align="center"><a href="ru/macros/Main#reboot">REBOOT</a></td>
  <td align="center"><a href="ru/macros/Main#shutdown">SHUTDOWN</a></td>
 </tr>
</tbody>
</table>

***
<h1 align="center"><a href="Calibrations_ru">Калибровка</a></h1>
<table style="width: 100%; table-layout: fixed;" align="center">
<tbody>
 <tr>
  <td align="center"><a href="ru/macros/Calibrations#pid_tune_bed">PID_TUNE_BED</a></td>
  <td align="center"><a href="ru/macros/Calibrations#pid_tune_extruder">PID_TUNE_EXTRUDER</a></td>
  <td align="center"><a href="ru/macros/Calibrations#zshaper">ZSHAPER</a></td>
 </tr>
 <tr>
  <td align="center"><a href="ru/macros/Calibrations#auto_full_bed_level">AUTO_FULL_BED_LEVEL</a></td>
  <td align="center"><a href="ru/macros/Calibrations#kamp">KAMP</a></td>
  <td align="center"><a href="ru/macros/Calibrations#load_cell_tare">LOAD_CELL_TARE</a></td>
 </tr>
 <tr>
  <td align="center"><a href="ru/macros/Calibrations#belts_shaper_calibration">BELTS_SHAPER_CALIBRATION</a></td>
  <td align="center"><a href="ru/macros/Calibrations#bed_level_screws_tune">BED_LEVEL_SCREWS_TUNE</a></td>
 </tr>
</tbody>
</table>

***
<h1 align="center"><a href="ru/macros/Global">Глобальные параметры</a></h1>
<table style="width: 100%; table-layout: fixed;" align="center">
<tbody>
 <tr>
  <td align="center"><a href="ru/macros/Global#lang">LANG</a></td>
  <td align="center"><a href="ru/macros/Global#get_zmod_data">GET_ZMOD_DATA</a></td>
  <td align="center"><a href="ru/macros/Global#save_zmod_data">SAVE_ZMOD_DATA</a></td>
 </tr>
 <tr>
  <td align="center"><a href="ru/macros/Global#nozzle_control">NOZZLE_CONTROL</a></td>
  <td align="center"><a href="ru/macros/Global#set_timezone">SET_TIMEZONE</a></td>
 </tr>
</tbody>
</table>

<h2 align="center"><a href="Global_ru#start_print">Параметры начала печати [START_PRINT]</a></h2>
<table style="width: 100%; table-layout: fixed;" align="center">
<tbody>
 <tr>
  <td align="center"><a href="ru/macros/Global#print_leveling">PRINT_LEVELING</a></td>
  <td align="center"><a href="ru/macros/Global#force_md5">FORCE_MD5</a></td>
  <td align="center"><a href="ru/macros/Global#clear">CLEAR</a></td>
  <td align="center"><a href="ru/macros/Global#use_kamp">USE_KAMP</a></td>
 </tr>
 <tr>
  <td align="center"><a href="ru/macros/Global#midi_start">MIDI_START</a></td>
  <td align="center"><a href="ru/macros/Global#load_zoffset">LOAD_ZOFFSET</a></td>
  <td align="center"><a href="ru/macros/Global#mesh_test">MESH_TEST</a></td>
  <td align="center"><a href="ru/macros/Global#preclear">PRECLEAR</a></td>
 </tr>
 <tr>
  <td align="center"><a href="ru/macros/Global#disable_skew_correct">DISABLE_SKEW_CORRECT</a></td>
  <td align="center"><a href="ru/macros/Global#disable_priming">DISABLE_PRIMING</a></td>
 </tr>
</tbody>
</table>

<h2 align="center"><a href="Global_ru#end_print">Параметры окончания печати [END_PRINT]</a></h2>
<table style="width: 100%; table-layout: fixed;" align="center">
<tbody>
 <tr>
  <td align="center"><a href="ru/macros/Global#midi_end">MIDI_END</a></td>
  <td align="center"><a href="ru/macros/Global#close_dialogs">CLOSE_DIALOGS</a></td>
  <td align="center"><a href="ru/macros/Global#stop_motor">STOP_MOTOR</a></td>
  <td align="center"><a href="ru/macros/Global#auto_reboot">AUTO_REBOOT</a></td>
 </tr>
</tbody>
</table>

<h2 align="center"><a href="Global_ru#system">Системные параметры</a></h2>
<table style="width: 100%; table-layout: fixed;" align="center">
<tbody>
 <tr>
  <td align="center"><a href="ru/macros/Global#motion_sensor">MOTION_SENSOR</a></td>
  <td align="center"><a href="ru/macros/Global#china_cloud">CHINA_CLOUD</a></td>
  <td align="center"><a href="ru/macros/Global#save_moonraker">SAVE_MOONRAKER</a></td>
  <td align="center"><a href="ru/macros/Global#led">LED</a></td>
 </tr>
 <tr>
  <td align="center"><a href="ru/macros/Global#fix_scv">FIX_SCV</a></td>
  <td align="center"><a href="ru/macros/Global#fix_e0011">FIX_E0011</a></td>
  <td align="center"><a href="ru/macros/Global#fix_e0017">FIX_E0017</a></td>
  <td align="center"><a href="ru/macros/Global#midi_on">MIDI_ON</a></td>
 </tr>
 <tr>
  <td align="center"><a href="ru/macros/Global#use_swap">USE_SWAP</a></td>
  <td align="center"><a href="ru/macros/Global#display_off_timeout">DISPLAY_OFF_TIMEOUT</a></td>
  <td align="center"><a href="ru/macros/Global#new_save_config">NEW_SAVE_CONFIG</a></td>
  <td align="center"><a href="ru/macros/Global#nice">NICE</a></td>
 </tr>
 <tr>
  <td align="center"></td>
  <td align="center"><a href="ru/macros/Global#pro_poweroff_timeout">PRO_POWEROFF_TIMEOUT</a></td>
  <td align="center"><a href="ru/macros/Global#wifi">WIFI</a></td>
  <td align="center"></td>
 </tr>
</tbody>
</table>

***
<h1 align="center"><a href="System_ru">Системные макросы</a></h1>
<table style="width: 100%; table-layout: fixed;" align="center">
<tbody>
 <tr>
  <td align="center"><a href="ru/macros/System#check_system">CHECK_SYSTEM</a></td>
  <td align="center"><a href="ru/macros/System#mem">MEM</a></td>
  <td align="center"><a href="ru/macros/System#check_md5">CHECK_MD5</a></td>
  <td align="center"><a href="ru/macros/System#web">WEB</a></td>
 </tr>
 <tr>
  <td align="center"><a href="ru/macros/System#clear_emmc">CLEAR_EMMC</a></td>
  <td align="center"><a href="ru/macros/System#test_emmc">TEST_EMMC</a></td>
  <td align="center"><a href="ru/macros/System#display_off">DISPLAY_OFF</a></td>
  <td align="center"><a href="ru/macros/System#display_on">DISPLAY_ON</a></td>
 </tr>
 <tr>
  <td align="center"><a href="ru/macros/System#date_get">DATE_GET</a></td>
  <td align="center"><a href="ru/macros/System#date_set">DATE_SET</a></td>
  <td align="center"><a href="ru/macros/System#update_mcu">UPDATE_MCU</a></td>
  <td align="center"><a href="ru/macros/System#reset_passwd">RESET_PASSWD</a></td>
 </tr>
 </tbody>
</table>

***
<h1 align="center"><a href="Zmod_ru">Zmod</a></h1>
<table style="width: 100%; table-layout: fixed;" align="center">
<tbody>
 <tr>
  <td align="center"><a href="ru/macros/Zmod#camera_off">CAMERA_OFF</a></td>
  <td align="center"><a href="ru/macros/Zmod#camera_on">CAMERA_ON</a></td>
  <td align="center"><a href="ru/macros/Zmod#camera_restart">CAMERA_RESTART</a></td>
  <td align="center"><a href="ru/macros/Zmod#zflash">ZFLASH</a></td>
 </tr>
 <tr>
  <td align="center"><a href="ru/macros/Zmod#tar_config">TAR_CONFIG</a></td>
  <td align="center"><a href="ru/macros/Zmod#restore_tar_config">RESTORE_TAR_CONFIG</a></td>
  <td align="center"><a href="ru/macros/Zmod#start_zmod">START_ZMOD</a></td>
  <td align="center"><a href="ru/macros/Zmod#stop_zmod">STOP_ZMOD</a></td>
 </tr>
 <tr>
  <td align="center"><a href="ru/macros/Zmod#zssh_off">ZSSH_OFF</a></td>
  <td align="center"><a href="ru/macros/Zmod#zssh_on">ZSSH_ON</a></td>
  <td align="center"><a href="ru/macros/Zmod#zssh_reload">ZSSH_RELOAD</a></td>
  <td align="center"><a href="ru/macros/Zmod#zssh_restart">ZSSH_RESTART</a></td>
 </tr>
 <tr>
  <td align="center"><a href="ru/macros/Zmod#remove_zmod">REMOVE_ZMOD</a></td>
  <td align="center"><a href="ru/macros/Zmod#skip_zmod">SKIP_ZMOD</a></td>
  <td align="center"><a href="ru/macros/Zmod#zrestore">ZRESTORE</a></td>
 </tr>
</tbody>
</table>

***
<h1 align="center"><a href="Filament_ru">Филамент и пауза</a></h1>
<table style="width: 100%; table-layout: fixed;" align="center">
<tbody>
 <tr>
  <td align="center"><a href="ru/macros/Filament#coldpull">COLDPULL</a></td>
  <td align="center"><a href="ru/macros/Filament#color) (only AD5X">COLOR</a></td>
  <td align="center"><a href="ru/macros/Filament#m600">M600</a></td>
 <tr>
 </tr>
  <td align="center"><a href="ru/macros/Filament#set_pause_at_layer">SET_PAUSE_AT_LAYER</a></td>
  <td align="center"><a href="ru/macros/Filament#set_pause_next_layer">SET_PAUSE_NEXT_LAYER</a></td>
 </tr>
</tbody>
</table>

***
<h1 align="center"><a href="Telegram_ru">Telegram Bot</a></h1>
<table style="width: 100%; table-layout: fixed;" align="center">
<tbody>
 <tr>
  <td align="center">Описание</td>
  <td align="center">Регистрация бота</td>
  <td align="center">Установка на сервер</td>
 </tr>
 <tr>
  <td align="center">Установка бота телеграмм одной командой на Debian</td>
  <td align="center">Установка бота телеграмм пошагово</td>
  <td align="center">Добавление ключей ssh</td>
 </tr>
 <tr>
  <td align="center"></td>
  <td align="center">Запуск ZSSH на принтере</td>
  <td align="center"></td>
 </tr>
 </tbody>
</table>

***
<h1 align="center"><a href="Pro_ru">Pro</a></h1>
<table style="width: 100%; table-layout: fixed;" align="center">
<tbody>
 <tr>
  <td align="center"><a href="ru/macros/Pro#air_circulation_external">AIR_CIRCULATION_EXTERNAL</a></td>
  <td align="center"><a href="ru/macros/Pro#air_circulation_internal">AIR_CIRCULATION_INTERNAL</a></td>
  <td align="center"><a href="ru/macros/Pro#air_circulation_stop">AIR_CIRCULATION_STOP</a></td>
 </tr>
</tbody>
</table>

<div align="center">

[![Back](images/Back.svg)](ru/FAQ)
[![Top](images/Top.svg)](ru/Macros#%D1%81%D0%BF%D0%B8%D1%81%D0%BE%D0%BA-%D0%BC%D0%B0%D0%BA%D1%80%D0%BE%D1%81%D0%BE%D0%B2-zmod)
[![Forward](images/Forward.svg)](Main_ru#main-macro-list)

</div>

### AIR_CIRCULATION_EXTERNAL
[AIR_CIRCULATION_EXTERNAL](ru/macros/Pro#air_circulation_external)

### AIR_CIRCULATION_INTERNAL
[AIR_CIRCULATION_INTERNAL](ru/macros/Pro#air_circulation_internal)

### AIR_CIRCULATION_STOP
[AIR_CIRCULATION_STOP](ru/macros/Pro#air_circulation_stop)

### AUTO_FULL_BED_LEVEL
[AUTO_FULL_BED_LEVEL](ru/macros/Calibrations#auto_full_bed_level)

### BED_LEVEL_SCREWS_TUNE
[BED_LEVEL_SCREWS_TUNE](ru/macros/Calibrations#bed_level_screws_tune)

### BELTS_SHAPER_CALIBRATION
[BELTS_SHAPER_CALIBRATION](ru/macros/Calibrations#belts_shaper_calibration)

### CAMERA_OFF
[CAMERA_OFF](ru/macros/Zmod#camera_off)

### CAMERA_ON
[CAMERA_ON](ru/macros/Zmod#camera_on)

### CAMERA_RESTART
[CAMERA_RESTART](ru/macros/Zmod#camera_restart)

### CANCEL
[CANCEL](ru/macros/Main#cancel)

### CHECK_MD5
[CHECK_MD5](ru/macros/System#check_md5)

### CHECK_SYSTEM
[CHECK_SYSTEM](ru/macros/System#check_system)

### CLEAR_EMMC
[CLEAR_EMMC](ru/macros/System#clear_emmc)

### CLEAR_NOZZLE
[CLEAR_NOZZLE](ru/macros/Main#clear_nozzle)

### CLOSE_DIALOGS
[CLOSE_DIALOGS](ru/macros/Main#close_dialogs)

### COLDPULL
[COLDPULL](ru/macros/Filament#coldpull)

### COLOR
[COLOR](ru/macros/Filament#color)

### DATE_GET
[DATE_GET](ru/macros/System#date_get)

### DATE_SET
[DATE_SET](ru/macros/System#date_set)

### DISPLAY_OFF
[DISPLAY_OFF](ru/macros/System#display_off)

### DISPLAY_ON
[DISPLAY_ON](ru/macros/System#display_on)

### END_PRINT
[END_PRINT](ru/macros/Main#end_print)

### FAST_CLOSE_DIALOGS
[FAST_CLOSE_DIALOGS](ru/macros/Main#fast_close_dialogs)

### GET_ZMOD_DATA
[GET_ZMOD_DATA](ru/macros/Global#get_zmod_data)

### KAMP
[KAMP](ru/macros/Calibrations#kamp)

### LANG
[LANG](ru/macros/Global#lang)

### LED
[LED](ru/macros/Main#led)

### LED_OFF
[LED_OFF](ru/macros/Main#led_off)

### LED_ON
[LED_ON](ru/macros/Main#led_on)

### LEVELING_PRINT_FILE
[LEVELING_PRINT_FILE](ru/macros/Main#leveling_print_file)

### LOAD_CELL_TARE
[LOAD_CELL_TARE](ru/macros/Calibrations#load_cell_tare)

### M600
[M600](ru/macros/Filament#m600)

### MEM
[MEM](ru/macros/System#mem)

### NEW_SAVE_CONFIG
[NEW_SAVE_CONFIG](ru/macros/Main#new_save_config)

### NOZZLE_CONTROL
[NOZZLE_CONTROL](ru/macros/Global#nozzle_control)

### PAUSE
[PAUSE](ru/macros/Main#pause)

### PID_TUNE_BED
[PID_TUNE_BED](ru/macros/Calibrations#pid_tune_bed)

### PID_TUNE_EXTRUDER
[PID_TUNE_EXTRUDER](ru/macros/Calibrations#pid_tune_extruder)

### PLAY_MIDI
[PLAY_MIDI](ru/macros/Main#play_midi)

### REBOOT
[REBOOT](ru/macros/Main#reboot)

### REMOVE_ZMOD
[REMOVE_ZMOD](ru/macros/Zmod#remove_zmod)

### RESTORE_TAR_CONFIG
[RESTORE_TAR_CONFIG](ru/macros/Zmod#restore_tar_config)

### RESUME
[RESUME](ru/macros/Main#resume)

### SAVE_ZMOD_DATA
[SAVE_ZMOD_DATA](ru/macros/Global#save_zmod_data)

### SET_PAUSE_AT_LAYER
[SET_PAUSE_AT_LAYER](ru/macros/Filament#set_pause_at_layer)

### SET_PAUSE_NEXT_LAYER
[SET_PAUSE_NEXT_LAYER](ru/macros/Filament#set_pause_next_layer)

### SET_TIMEZONE
[SET_TIMEZONE](ru/macros/Global#set_timezone)

### SHUTDOWN
[SHUTDOWN](ru/macros/Main#shutdown)

### SKIP_ZMOD
[SKIP_ZMOD](ru/macros/Zmod#skip_zmod)

### START_PRINT
[START_PRINT](ru/macros/Main#start_print)

### START_ZMOD
[START_ZMOD](ru/macros/Zmod#start_zmod)

### STOP_ZMOD
[STOP_ZMOD](ru/macros/Zmod#stop_zmod)

### TAR_CONFIG
[TAR_CONFIG](ru/macros/Zmod#tar_config)

### TEST_EMMC
[TEST_EMMC](ru/macros/System#test_emmc)

### UPDATE_MCU
[UPDATE_MCU](ru/macros/System#update_mcu)

### WEB
[WEB](ru/macros/System#web)

### ZFLASH
[ZFLASH](ru/macros/Zmod#zflash)

### ZRESTORE
[ZRESTORE](ru/macros/Zmod#zrestore)

### ZSHAPER
[ZSHAPER](ru/macros/Calibrations#zshaper)

### ZSSH_OFF
[ZSSH_OFF](ru/macros/Zmod#zssh_off)

### ZSSH_ON
[ZSSH_ON](ru/macros/Zmod#zssh_on)

### ZSSH_RELOAD
[ZSSH_RELOAD](ru/macros/Zmod#zssh_reload)

### ZSSH_RESTART
[ZSSH_RESTART](ru/macros/Zmod#zssh_restart)
