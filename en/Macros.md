> [🏠](Home) 🌍 **Languages:** [🇬🇧 English](en/Macros) | [🇷🇺 Русский](ru/Macros)

# Macros

A macro is a small program written in Klipper/Gcode.

It can be called from:

*   A GCODE file
*   The Fluidd/Mainsail console (press the `C` key in Fluidd).

> \[!NOTE\]  
> _Default values are shown in parentheses._

---

**🔷 Here is an overview table of the different areas and their macros 🔷**

---

# [Main](Main)

<table><tbody><tr><td><a href="en/macros/Main#start_print">START_PRINT</a></td><td><a href="en/macros/Main#end_print">END_PRINT</a></td><td><a href="en/macros/Main#close_dialogs">CLOSE_DIALOGS</a></td><td><a href="en/macros/Main#fast_close_dialogs">FAST_CLOSE_DIALOGS</a></td></tr><tr><td><a href="en/macros/Main#led">LED</a></td><td><a href="en/macros/Main#led_off">LED_OFF</a></td><td><a href="en/macros/Main#led_on">LED_ON</a></td><td><a href="en/macros/Main#play_midi">PLAY_MIDI</a></td></tr><tr><td><a href="en/macros/Main#clear_nozzle">CLEAR_NOZZLE</a></td><td><a href="en/macros/Main#new_save_config">NEW_SAVE_CONFIG</a></td><td><a href="en/macros/Main#leveling_print_file">LEVELING_PRINT_FILE</a></td><td><a href="en/macros/Main#cancel">CANCEL</a></td></tr><tr><td><a href="en/macros/Main#pause">PAUSE</a></td><td><a href="en/macros/Main#resume">RESUME</a></td><td><a href="en/macros/Main#reboot">REBOOT</a></td><td><a href="en/macros/Main#shutdown">SHUTDOWN</a></td></tr></tbody></table>

---

# [Calibrations](Calibrations)

<table><tbody><tr><td><a href="en/macros/Calibrations#pid_tune_bed">PID_TUNE_BED</a></td><td><a href="en/macros/Calibrations#pid_tune_extruder">PID_TUNE_EXTRUDER</a></td><td><a href="en/macros/Calibrations#zshaper">ZSHAPER</a></td></tr><tr><td><a href="en/macros/Calibrations#auto_full_bed_level">AUTO_FULL_BED_LEVEL</a></td><td><a href="en/macros/Calibrations#kamp">KAMP</a></td><td><a href="en/macros/Calibrations#load_cell_tare">LOAD_CELL_TARE</a></td></tr><tr><td><a href="en/macros/Calibrations#belts_shaper_calibration">BELTS_SHAPER_CALIBRATION</a></td><td><a href="en/macros/Calibrations#bed_level_screws_tune">BED_LEVEL_SCREWS_TUNE</a></td><td>&nbsp;</td></tr></tbody></table>

---

# [Global parameters](Global)

<table><tbody><tr><td><a href="en/macros/Global#lang">LANG</a></td><td><a href="en/macros/Global#get_zmod_data">GET_ZMOD_DATA</a></td><td><a href="en/macros/Global#save_zmod_data">SAVE_ZMOD_DATA</a></td></tr><tr><td><a href="en/macros/Global#nozzle_control">NOZZLE_CONTROL</a></td><td><a href="en/macros/Global#set_timezone">SET_TIMEZONE</a></td><td>&nbsp;</td></tr></tbody></table>

## [Start Print](Global#start_print)

<table><tbody><tr><td><a href="en/macros/Global#print_leveling">PRINT_LEVELING</a></td><td><a href="en/macros/Global#force_md5">FORCE_MD5</a></td><td><a href="en/macros/Global#clear">CLEAR</a></td><td><a href="en/macros/Global#use_kamp">USE_KAMP</a></td></tr><tr><td><a href="en/macros/Global#midi_start">MIDI_START</a></td><td><a href="en/macros/Global#load_zoffset">LOAD_ZOFFSET</a></td><td><a href="en/macros/Global#mesh_test">MESH_TEST</a></td><td><a href="en/macros/Global#preclear">PRECLEAR</a></td></tr><tr><td><a href="en/macros/Global#disable_skew_correct">DISABLE_SKEW_CORRECT</a></td><td><a href="en/macros/Global#disable_priming">DISABLE_PRIMING</a></td><td>&nbsp;</td><td>&nbsp;</td></tr></tbody></table>

## [End Print](Global#end_print)

<table><tbody><tr><td><a href="en/macros/Global#midi_end">MIDI_END</a></td><td><a href="en/macros/Global#close_dialogs">CLOSE_DIALOGS</a></td><td><a href="en/macros/Global#stop_motor">STOP_MOTOR</a></td><td><a href="en/macros/Global#auto_reboot">AUTO_REBOOT</a></td></tr></tbody></table>

## [System-Wide Parameters](Global#system)

<table><tbody><tr><td><a href="en/macros/Global#motion_sensor">MOTION_SENSOR</a></td><td><a href="en/macros/Global#china_cloud">CHINA_CLOUD</a></td><td><a href="en/macros/Global#save_moonraker">SAVE_MOONRAKER</a></td><td><a href="en/macros/Global#led">LED</a></td><td>&nbsp;</td></tr><tr><td><a href="en/macros/Global#fix_scv">FIX_SCV</a></td><td><a href="en/macros/Global#fix_e0011">FIX_E0011</a></td><td><a href="en/macros/Global#fix_e0017">FIX_E0017</a></td><td><a href="en/macros/Global#midi_on">MIDI_ON</a></td><td>&nbsp;</td></tr><tr><td><a href="en/macros/Global#use_swap">USE_SWAP</a></td><td><a href="en/macros/Global#display_off_timeout">DISPLAY_OFF_TIMEOUT</a></td><td><a href="en/macros/Global#new_save_config">NEW_SAVE_CONFIG</a></td><td><a href="en/macros/Global#nice">NICE</a></td><td>&nbsp;</td></tr><tr><td>&nbsp;</td><td><a href="en/macros/Global#pro_poweroff_timeout">PRO_POWEROFF_TIMEOUT</a></td><td><a href="en/macros/Global#wifi">WIFI</a></td><td>&nbsp;</td><td>&nbsp;</td></tr></tbody></table>

---

# [System](System)

<table><tbody><tr><td><a href="en/macros/System#check_system">CHECK_SYSTEM</a></td><td><a href="en/macros/System#mem">MEM</a></td><td><a href="en/macros/System#check_md5">CHECK_MD5</a></td><td><a href="en/macros/System#web">WEB</a></td></tr><tr><td><a href="en/macros/System#clear_emmc">CLEAR_EMMC</a></td><td><a href="en/macros/System#test_emmc">TEST_EMMC</a></td><td><a href="en/macros/System#display_off">DISPLAY_OFF</a></td><td><a href="en/macros/System#display_on">DISPLAY_ON</a></td></tr><tr><td><a href="en/macros/System#date_get">DATE_GET</a></td><td><a href="en/macros/System#date_set">DATE_SET</a></td><td><a href="en/macros/System#update_mcu">UPDATE_MCU</a></td><td><a href="en/macros/System#reset_passwd">RESET_PASSWD</a></td></tr></tbody></table>

---

# [Zmod](Zmod)

<table><tbody><tr><td><a href="en/macros/Zmod#camera_off">CAMERA_OFF</a></td><td><a href="en/macros/Zmod#camera_on">CAMERA_ON</a></td><td><a href="en/macros/Zmod#camera_restart">CAMERA_RESTART</a></td><td><a href="en/macros/Zmod#zflash">ZFLASH</a></td></tr><tr><td><a href="en/macros/Zmod#tar_config">TAR_CONFIG</a></td><td><a href="en/macros/Zmod#restore_tar_config">RESTORE_TAR_CONFIG</a></td><td><a href="en/macros/Zmod#start_zmod">START_ZMOD</a></td><td><a href="en/macros/Zmod#stop_zmod">STOP_ZMOD</a></td></tr><tr><td><a href="en/macros/Zmod#zssh_off">ZSSH_OFF</a></td><td><a href="en/macros/Zmod#zssh_on">ZSSH_ON</a></td><td><a href="en/macros/Zmod#zssh_reload">ZSSH_RELOAD</a></td><td><a href="en/macros/Zmod#zssh_restart">ZSSH_RESTART</a></td></tr><tr><td><a href="en/macros/Zmod#remove_zmod">REMOVE_ZMOD</a></td><td><a href="en/macros/Zmod#skip_zmod">SKIP_ZMOD</a></td><td><a href="en/macros/Zmod#zrestore">ZRESTORE</a></td><td>&nbsp;</td></tr></tbody></table>

---

# [Filament](Filament)

<table><tbody><tr><td><a href="en/macros/Filament#coldpull">COLDPULL</a></td><td><a href="en/macros/Filament#color) (only AD5X">COLOR</a></td><td><a href="en/macros/Filament#m600">M600</a></td></tr><tr><td><a href="en/macros/Filament#set_pause_at_layer">SET_PAUSE_AT_LAYER</a></td><td><a href="en/macros/Filament#set_pause_next_layer">SET_PAUSE_NEXT_LAYER</a></td><td>&nbsp;</td></tr></tbody></table>

---

# [Telegram Bot](Telegram)

<table><tbody><tr><td>Description</td><td>Registration_of_bot</td><td>Deployment of the server</td></tr><tr><td>Installing bot telegrams with one team on Debian</td><td>Installation of bot telegrams by step</td><td>Adding ssh Keys</td></tr><tr><td>&nbsp;</td><td>ZSSH launch on the printer</td><td>&nbsp;</td></tr></tbody></table>

---

# [Pro](Pro)

<table><tbody><tr><td><a href="en/Pro#air_circulation_external">AIR_CIRCULATION_EXTERNAL</a></td><td><a href="en/Pro#air_circulation_internal">AIR_CIRCULATION_INTERNAL</a></td><td><a href="en/Pro#air_circulation_stop">AIR_CIRCULATION_STOP</a></td></tr></tbody></table>

[![Back](images/Back.svg)](en/FAQ)  
[![Top](images/Top.svg)](#zmod-macro-list)  
[![Forward](images/Forward.svg)](en/Main#main-macro-list)

### AIR\_CIRCULATION\_EXTERNAL

[AIR\_CIRCULATION\_EXTERNAL](en/Pro#air_circulation_external)

### AIR\_CIRCULATION\_INTERNAL

[AIR\_CIRCULATION\_INTERNAL](en/Pro#air_circulation_internal)

### AIR\_CIRCULATION\_STOP

[AIR\_CIRCULATION\_STOP](en/Pro#air_circulation_stop)

### AUTO\_FULL\_BED\_LEVEL

[AUTO\_FULL\_BED\_LEVEL](en/macros/Calibrations#auto_full_bed_level)

### BED\_LEVEL\_SCREWS\_TUNE

[BED\_LEVEL\_SCREWS\_TUNE](en/macros/Calibrations#bed_level_screws_tune)

### BELTS\_SHAPER\_CALIBRATION

[BELTS\_SHAPER\_CALIBRATION](en/macros/Calibrations#belts_shaper_calibration)

### CAMERA\_OFF

[CAMERA\_OFF](en/macros/Zmod#camera_off)

### CAMERA\_ON

[CAMERA\_ON](en/macros/Zmod#camera_on)

### CAMERA\_RESTART

[CAMERA\_RESTART](en/macros/Zmod#camera_restart)

### CANCEL

[CANCEL](en/macros/Main#cancel)

### CHECK\_MD5

[CHECK\_MD5](en/macros/System#check_md5)

### CHECK\_SYSTEM

[CHECK\_SYSTEM](en/macros/System#check_system)

### CLEAR\_EMMC

[CLEAR\_EMMC](en/macros/System#clear_emmc)

### CLEAR\_NOZZLE

[CLEAR\_NOZZLE](en/macros/Main#clear_nozzle)

### CLOSE\_DIALOGS

[CLOSE\_DIALOGS](en/macros/Main#close_dialogs)

### COLDPULL

[COLDPULL](en/macros/Filament#coldpull)

### COLOR

[COLOR](en/macros/Filament#color)

### DATE\_GET

[DATE\_GET](en/macros/System#date_get)

### DATE\_SET

[DATE\_SET](en/macros/System#date_set)

### DISPLAY\_OFF

[DISPLAY\_OFF](en/macros/System#display_off)

### DISPLAY\_ON

[DISPLAY\_ON](en/macros/System#display_on)

### END\_PRINT

[END\_PRINT](en/macros/Main#end_print)

### FAST\_CLOSE\_DIALOGS

[FAST\_CLOSE\_DIALOGS](en/macros/Main#fast_close_dialogs)

### GET\_ZMOD\_DATA

[GET\_ZMOD\_DATA](en/macros/Global#get_zmod_data)

### KAMP

[KAMP](en/macros/Calibrations#kamp)

### LANG

[LANG](en/macros/Global#lang)

### LED

[LED](en/macros/Main#led)

### LED\_OFF

[LED\_OFF](en/macros/Main#led_off)

### LED\_ON

[LED\_ON](en/macros/Main#led_on)

### LEVELING\_PRINT\_FILE

[LEVELING\_PRINT\_FILE](en/macros/Main#leveling_print_file)

### LOAD\_CELL\_TARE

[LOAD\_CELL\_TARE](en/macros/Calibrations#load_cell_tare)

### M600

[M600](en/macros/Filament#m600)

### MEM

[MEM](en/macros/System#mem)

### NEW\_SAVE\_CONFIG

[NEW\_SAVE\_CONFIG](en/macros/Main#new_save_config)

### NOZZLE\_CONTROL

[NOZZLE\_CONTROL](en/macros/Global#nozzle_control)

### PAUSE

[PAUSE](en/macros/Main#pause)

### PID\_TUNE\_BED

[PID\_TUNE\_BED](en/macros/Calibrations#pid_tune_bed)

### PID\_TUNE\_EXTRUDER

[PID\_TUNE\_EXTRUDER](en/macros/Calibrations#pid_tune_extruder)

### PLAY\_MIDI

[PLAY\_MIDI](en/macros/Main#play_midi)

### REBOOT

[REBOOT](en/macros/Main#reboot)

### REMOVE\_ZMOD

[REMOVE\_ZMOD](en/macros/Zmod#remove_zmod)

### RESTORE\_TAR\_CONFIG

[RESTORE\_TAR\_CONFIG](en/macros/Zmod#restore_tar_config)

### RESUME

[RESUME](en/macros/Main#resume)

### SAVE\_ZMOD\_DATA

[SAVE\_ZMOD\_DATA](en/macros/Global#save_zmod_data)

### SET\_PAUSE\_AT\_LAYER

[SET\_PAUSE\_AT\_LAYER](en/macros/Filament#set_pause_at_layer)

### SET\_PAUSE\_NEXT\_LAYER

[SET\_PAUSE\_NEXT\_LAYER](en/macros/Filament#set_pause_next_layer)

### SET\_TIMEZONE

[SET\_TIMEZONE](en/macros/Global#set_timezone)

### SHUTDOWN

[SHUTDOWN](en/macros/Main#shutdown)

### SKIP\_ZMOD

[SKIP\_ZMOD](en/macros/Zmod#skip_zmod)

### START\_PRINT

[START\_PRINT](en/macros/Main#start_print)

### START\_ZMOD

[START\_ZMOD](en/macros/Zmod#start_zmod)

### STOP\_ZMOD

[STOP\_ZMOD](en/macros/Zmod#stop_zmod)

### TAR\_CONFIG

[TAR\_CONFIG](en/macros/Zmod#tar_config)

### TEST\_EMMC

[TEST\_EMMC](en/macros/System#test_emmc)

### UPDATE\_MCU

[UPDATE\_MCU](en/macros/System#update_mcu)

### WEB

[WEB](en/macros/System#web)

### ZFLASH

[ZFLASH](en/macros/Zmod#zflash)

### ZRESTORE

[ZRESTORE](en/macros/Zmod#zrestore)

### ZSHAPER

[ZSHAPER](en/macros/Calibrations#zshaper)

### ZSSH\_OFF

[ZSSH\_OFF](en/macros/Zmod#zssh_off)

### ZSSH\_ON

[ZSSH\_ON](en/macros/Zmod#zssh_on)

### ZSSH\_RELOAD

[ZSSH\_RELOAD](en/macros/Zmod#zssh_reload)

### ZSSH\_RESTART

[ZSSH\_RESTART](en/macros/Zmod#zssh_restart)