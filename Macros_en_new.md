<h1 align="center">ZMOD Macro List</h1>
A macro is a small program written in Klipper/Gcode.  

It can be called from:  
- A GCODE file  
- The Fluidd/Mainsail console (press the `C` key in Fluidd).  

> [!NOTE]
> *Default values are shown in parentheses.*
---
<p align="center"><strong>🔷 𝐇𝐞𝐫𝐞 𝐢𝐬 𝐚𝐧 𝐨𝐯𝐞𝐫𝐯𝐢𝐞𝐰 𝐭𝐚𝐛𝐥𝐞 𝐨𝐟 𝐭𝐡𝐞 𝐝𝐢𝐟𝐟𝐞𝐫𝐞𝐧𝐭 𝐚𝐫𝐞𝐚𝐬 𝐚𝐧𝐝 𝐭𝐡𝐞𝐢𝐫 𝐦𝐚𝐜𝐫𝐨𝐬 🔷</strong></p>

***

<h1 align="center"><a href="Main_en">Main</a></h1>
<table style="width: 100%; table-layout: fixed;" align="center">
<tbody>
 <tr>
  <td align="center">[START_PRINT](https://github.com/ghzserg/zmod/wiki/Main_en#start_print)</td>
  <td align="center">[END_PRINT](https://github.com/ghzserg/zmod/wiki/Main_en#end_print)</td>
  <td align="center">[LED](https://github.com/ghzserg/zmod/wiki/Main_en#led)</td>
  <td align="center">[LED_OFF](https://github.com/ghzserg/zmod/wiki/Main_en#led_off)</td>
  <td align="center">[LED_ON](https://github.com/ghzserg/zmod/wiki/Main_en#led_on)</td>
 </tr>
 <tr>
  <td align="center">[CLOSE_DIALOGS](https://github.com/ghzserg/zmod/wiki/Main_en#close_dialogs)</td>
  <td align="center">[FAST_CLOSE_DIALOGS](https://github.com/ghzserg/zmod/wiki/Main_en#fast_close_dialogs)</td>
  <td align="center">[CLEAR_NOZZLE](https://github.com/ghzserg/zmod/wiki/Main_en#clear_nozzle)</td>
  <td align="center">[NEW_SAVE_CONFIG](https://github.com/ghzserg/zmod/wiki/Main_en#new_save_config)</td>
  <td align="center">[PLAY_MIDI](https://github.com/ghzserg/zmod/wiki/Main_en#play_midi)</td>
 </tr>
 <tr>
  <td align="center">[CANCEL](https://github.com/ghzserg/zmod/wiki/Main_en#cancel)</td>
  <td align="center">[PAUSE](https://github.com/ghzserg/zmod/wiki/Main_en#pause)</td>
  <td align="center">[RESUME](https://github.com/ghzserg/zmod/wiki/Main_en#resume)</td>
  <td align="center">[REBOOT](https://github.com/ghzserg/zmod/wiki/Main_en#reboot)</td>
  <td align="center">[SHUTDOWN](https://github.com/ghzserg/zmod/wiki/Main_en#shutdown)</td>
 </tr>
 <tr>
  <td align="center">[LEVELING_PRINT_FILE](https://github.com/ghzserg/zmod/wiki/Main_en#leveling_print_file)</td>
 </tr>
</tbody>
</table>

***
<h1 align="center"><a href="Calibrations_en">Calibrations</a></h1>
<table style="width: 100%; table-layout: fixed;" align="center">
<tbody>
 <tr>
  <td align="center">[PID_TUNE_BED](https://github.com/ghzserg/zmod/wiki/Calibrations_en#pid_tune_bed)</td>
  <td align="center">[PID_TUNE_EXTRUDER](https://github.com/ghzserg/zmod/wiki/Calibrations_en#pid_tune_extruder)</td>
  <td align="center">[ZSHAPER](https://github.com/ghzserg/zmod/wiki/Calibrations_en#zshaper)</td>
  <td align="center">[BELTS_SHAPER_CALIBRATION](https://github.com/ghzserg/zmod/wiki/Calibrations_en#belts_shaper_calibration)</td>
 </tr>
 <tr>
  <td align="center">[AUTO_FULL_BED_LEVEL](https://github.com/ghzserg/zmod/wiki/Calibrations_en#auto_full_bed_level)</td>
  <td align="center">[KAMP](https://github.com/ghzserg/zmod/wiki/Calibrations_en#kamp)</td>
  <td align="center">[BED_LEVEL_SCREWS_TUNE](https://github.com/ghzserg/zmod/wiki/Calibrations_en#bed_level_screws_tune)</td>
  <td align="center">[LOAD_CELL_TARE](https://github.com/ghzserg/zmod/wiki/Calibrations_en#load_cell_tare)</td>
 </tr>
</tbody>
</table>

***
<h1 align="center"><a href="Global_en">Global parameters</a></h1>
<table style="width: 100%; table-layout: fixed;" align="center">
<tbody>
 <tr>
  <td align="center">[LANG](https://github.com/ghzserg/zmod/wiki/Gloabal_en#lang)</td>
  <td align="center">[GET_ZMOD_DATA](https://github.com/ghzserg/zmod/wiki/Global_en#get_zmod_data)</td>
  <td align="center">[SAVE_ZMOD_DATA](https://github.com/ghzserg/zmod/wiki/Gloabal_en#save_zmod_data)</td>
  <td align="center">[NOZZLE_CONTROL](https://github.com/ghzserg/zmod/wiki/Global_en#nozzle_control)</td>
  <td align="center">[SET_TIMEZONE](https://github.com/ghzserg/zmod/wiki/Gloabal_en#set_timezone)</td>
 </tr>
</tbody>
</table>

<h2 align="center"><a href="Global_en#start_print">Parameters Used During Print Start [START_PRINT]</a></h2>
<table style="width: 100%; table-layout: fixed;" align="center">
<tbody>
 <tr>
  <td align="center">[PRINT_LEVELING](https://github.com/ghzserg/zmod/wiki/Global_en#print_leveling)</td>
  <td align="center">[FORCE_MD5](https://github.com/ghzserg/zmod/wiki/Global_en#force_md5)</td>
  <td align="center">[CLEAR](https://github.com/ghzserg/zmod/wiki/Global_en#clear)</td>
  <td align="center">[USE_KAMP](https://github.com/ghzserg/zmod/wiki/Global_en#use_kamp)</td>
  <td align="center">[MIDI_START](https://github.com/ghzserg/zmod/wiki/Global_en#midi_start)</td>
 </tr>
 <tr>
  <td align="center">[LOAD_ZOFFSET](https://github.com/ghzserg/zmod/wiki/Global_en#load_zoffset)</td>
  <td align="center">[MESH_TEST](https://github.com/ghzserg/zmod/wiki/Global_en#mesh_test)</td>
  <td align="center">[PRECLEAR](https://github.com/ghzserg/zmod/wiki/Global_en#preclear)</td>
  <td align="center">[DISABLE_SKEW_CORRECT](https://github.com/ghzserg/zmod/wiki/Global_en#disable_skew_correct)</td>
  <td align="center">[DISABLE_PRIMING](https://github.com/ghzserg/zmod/wiki/Global_en#disable_priming)</td>
 </tr>
</tbody>
</table>

<h2 align="center"><a href="Global_en#start_print">Parameters Used During Print End/Cancel [END_PRINT]</a></h2>
<table style="width: 100%; table-layout: fixed;" align="center">
<tbody>
 <tr>
  <td align="center">[MIDI_END](https://github.com/ghzserg/zmod/wiki/Global_en#midi_end)</td>
  <td align="center">[CLOSE_DIALOGS](https://github.com/ghzserg/zmod/wiki/Global_en#close_dialogs)</td>
  <td align="center">[STOP_MOTOR](https://github.com/ghzserg/zmod/wiki/Global_en#stop_motor)</td>
  <td align="center">[AUTO_REBOOT](https://github.com/ghzserg/zmod/wiki/Global_en#auto_reboot)</td>
 </tr>
</tbody>
</table>

<h2 align="center"><a href="Global_en#start_print">System-Wide Parameters</a></h2>
<table style="width: 100%; table-layout: fixed;" align="center">
<tbody>
 <tr>
  <td align="center">[MOTION_SENSOR](https://github.com/ghzserg/zmod/wiki/Global_en#motion_sensor)</td>
  <td align="center">[CHINA_CLOUD](https://github.com/ghzserg/zmod/wiki/Global_en#china_cloud)</td>
  <td align="center">[SAVE_MOONRAKER](https://github.com/ghzserg/zmod/wiki/Global_en#save_moonraker)</td>
  <td align="center">[LED](https://github.com/ghzserg/zmod/wiki/Global_en#led)</td>
  <td align="center">[DISPLAY_OFF_TIMEOUT](https://github.com/ghzserg/zmod/wiki/Global_en#display_off_timeout)</td>
 </tr>
 <tr>
  <td align="center">[FIX_SCV](https://github.com/ghzserg/zmod/wiki/Global_en#fix_scv)</td>
  <td align="center">[FIX_E0011](https://github.com/ghzserg/zmod/wiki/Global_en#fix_e0011)</td>
  <td align="center">[FIX_E0017](https://github.com/ghzserg/zmod/wiki/Global_en#fix_e0017)</td>
  <td align="center">[MIDI_ON](https://github.com/ghzserg/zmod/wiki/Global_en#midi_on)</td>
  <td align="center">[USE_SWAP](https://github.com/ghzserg/zmod/wiki/Global_en#use_swap)</td>
 </tr>
 <tr>
  <td align="center"></td>
  <td align="center">[NEW_SAVE_CONFIG](https://github.com/ghzserg/zmod/wiki/Global_en#new_save_config)</td>
  <td align="center">[NICE](https://github.com/ghzserg/zmod/wiki/Global_en#nice)</td>
  <td align="center">[PRO_POWEROFF_TIMEOUT](https://github.com/ghzserg/zmod/wiki/Global_en#pro_poweroff_timeout)</td>
  <td align="center"></td>
 </tr>
</tbody>
</table>

<h2 align="center"><a href="Global_en#start_print">Parameters Used During Print Start [START_PRINT]</a></h1>
<table style="width: 100%; table-layout: fixed;" align="center">
<tbody>
 <tr>
  <td align="center"></td>
  <td align="center"></td>
  <td align="center"></td>
  <td align="center"></td>
  <td align="center"></td>
 </tr>
 <tr>
  <td align="center"></td>
  <td align="center"></td>
  <td align="center"></td>
  <td align="center"></td>
  <td align="center"></td>
 </tr>
</tbody>
</table>



***
<h1 align="center"><a href="System_en">System</a></h1>
<table style="width: 100%; table-layout: fixed;" align="center">
<tbody>
 <tr>
  <td align="center">[CHECK_SYSTEM](https://github.com/ghzserg/zmod/wiki/System_en#check_system)</td>
  <td align="center">[MEM](https://github.com/ghzserg/zmod/wiki/System_en#mem)</td>
  <td align="center">[CHECK_MD5](https://github.com/ghzserg/zmod/wiki/System_en#check_md5)</td>
  <td align="center">[CLEAR_EMMC](https://github.com/ghzserg/zmod/wiki/System_en#clear_emmc)</td>
  <td align="center">[TEST_EMMC](https://github.com/ghzserg/zmod/wiki/System_en#test_emmc)</td>
 </tr>
 <tr>
  <td align="center">[WEB](https://github.com/ghzserg/zmod/wiki/System_en#web)</td>
  <td align="center">[DISPLAY_OFF](https://github.com/ghzserg/zmod/wiki/System_en#display_off)</td>
  <td align="center">[DISPLAY_ON](https://github.com/ghzserg/zmod/wiki/System_en#display_on)</td>
  <td align="center">[DATE_GET](https://github.com/ghzserg/zmod/wiki/System_en#date_get)</td>
  <td align="center">[DATE_SET](https://github.com/ghzserg/zmod/wiki/System_en#date_set)</td>
 </tr>
 <tr>
  <td align="center"></td>
  <td align="center"></td>
  <td align="center">[UPDATE_MCU](https://github.com/ghzserg/zmod/wiki/System_en#update_mcu)</td>
  <td align="center"></td>
  <td align="center"></td>
 </tr>
 </tbody>
</table>

***
<h1 align="center"><a href="Zmod_en">Zmod</a></h1>
<table style="width: 100%; table-layout: fixed;" align="center">
<tbody>
 <tr>
  <td align="center">[CAMERA_OFF](https://github.com/ghzserg/zmod/wiki/Zmod_en#camera_off)</td>
  <td align="center">[CAMERA_ON](https://github.com/ghzserg/zmod/wiki/Zmod_en#camera_on)</td>
  <td align="center">[CAMERA_RESTART](https://github.com/ghzserg/zmod/wiki/Zmod_en#camera_restart)</td>
  <td align="center">[TAR_CONFIG](https://github.com/ghzserg/zmod/wiki/Zmod_en#tar_config)</td>
  <td align="center">[RESTORE_TAR_CONFIG](https://github.com/ghzserg/zmod/wiki/Zmod_en#restore_tar_config)</td>
 </tr>
 <tr>
  <td align="center">[ZFLASH](https://github.com/ghzserg/zmod/wiki/Zmod_en#zflash)</td>
  <td align="center">[START_ZMOD](https://github.com/ghzserg/zmod/wiki/Zmod_en#start_zmod)</td>
  <td align="center">[STOP_ZMOD](https://github.com/ghzserg/zmod/wiki/Zmod_en#stop_zmod)</td>
  <td align="center">[REMOVE_ZMOD](https://github.com/ghzserg/zmod/wiki/Zmod_en#remove_zmod)</td>
  <td align="center">[SKIP_ZMOD](https://github.com/ghzserg/zmod/wiki/Zmod_en#skip_zmod)</td>
 </tr>
 <tr>
  <td align="center">[ZRESTORE](https://github.com/ghzserg/zmod/wiki/Zmod_en#zrestore)</td>
  <td align="center">[ZSSH_OFF](https://github.com/ghzserg/zmod/wiki/Zmod_en#zssh_off)</td>
  <td align="center">[ZSSH_ON](https://github.com/ghzserg/zmod/wiki/Zmod_en#zssh_on)</td>
  <td align="center">[ZSSH_RELOAD](https://github.com/ghzserg/zmod/wiki/Zmod_en#zssh_reload)</td>
  <td align="center">[ZSSH_RESTART](https://github.com/ghzserg/zmod/wiki/Zmod_en#zssh_restart)</td>
 </tr>
</tbody>
</table>

***
<h1 align="center"><a href="Filament_en">Filament</a></h1>
<table style="width: 100%; table-layout: fixed;" align="center">
<tbody>
 <tr>
  <td align="center">[COLDPULL](https://github.com/ghzserg/zmod/wiki/Filament_en#coldpull)</td>
  <td align="center">[COLOR](https://github.com/ghzserg/zmod/wiki/Filament_en#color) (only AD5X)</td>
  <td align="center">[M600](https://github.com/ghzserg/zmod/wiki/Filament_en#m600)</td>
  <td align="center">[SET_PAUSE_AT_LAYER](https://github.com/ghzserg/zmod/wiki/Filament_en#set_pause_at_layer)</td>
  <td align="center">[SET_PAUSE_NEXT_LAYER](https://github.com/ghzserg/zmod/wiki/Filament_en#set_pause_next_layer)</td>
 </tr>
</tbody>
</table>

***
<h1 align="center"><a href="Telegram_en">Telegram Bot</a></h1>
<table style="width: 100%; table-layout: fixed;" align="center">
<tbody>
 <tr>
  <td align="center">Description</td>
  <td align="center">Registration_of_bot</td>
  <td align="center">Deployment of the server</td>
 </tr>
 <tr>
  <td align="center">Installing bot telegrams with one team on Debian</td>
  <td align="center">Installation of bot telegrams by step</td>
  <td align="center">Adding ssh Keys</td>
 </tr>
 <tr>
  <td align="center"></td>
  <td align="center">ZSSH launch on the printer</td>
  <td align="center"></td>
 </tr>
 </tbody>
</table>

***
<h1 align="center"><a href="Pro_en">Pro</a></h1>
<table style="width: 100%; table-layout: fixed;" align="center">
<tbody>
 <tr>
  <td align="center">[AIR_CIRCULATION_EXTERNAL](https://github.com/ghzserg/zmod/wiki/Pro_en#air_circulation_external)</td>
  <td align="center">[AIR_CIRCULATION_INTERNAL](https://github.com/ghzserg/zmod/wiki/Pro_en#air_circulation_internal)</td>
  <td align="center">[AIR_CIRCULATION_STOP](https://github.com/ghzserg/zmod/wiki/Pro_en#air_circulation_stop)</td>
 </tr>
</tbody>
</table>


<div align="center">

[![⬅️ Back](https://img.shields.io/badge/⬅️-Back-lightgrey)](https://github.com/ghzserg/zmod/wiki/FAQ_en)
[![⬆️ Top](https://img.shields.io/badge/⬆️-Back_to_Top-blue)](#zmod-macro-list)
[![➡️ Forward](https://img.shields.io/badge/➡️-Forward-lightgrey)](Main_en#main-macro-list)

</div>
### AIR_CIRCULATION_EXTERNAL
[AIR_CIRCULATION_EXTERNAL](https://github.com/ghzserg/zmod/wiki/Pro_en#air_circulation_external)

### AIR_CIRCULATION_INTERNAL
[AIR_CIRCULATION_INTERNAL](https://github.com/ghzserg/zmod/wiki/Pro_en#air_circulation_internal)

### AIR_CIRCULATION_STOP
[AIR_CIRCULATION_STOP](https://github.com/ghzserg/zmod/wiki/Pro_en#air_circulation_stop)

### AUTO_FULL_BED_LEVEL
[AUTO_FULL_BED_LEVEL](https://github.com/ghzserg/zmod/wiki/Calibrations_en#auto_full_bed_level)

### BED_LEVEL_SCREWS_TUNE
[BED_LEVEL_SCREWS_TUNE](https://github.com/ghzserg/zmod/wiki/Calibrations_en#bed_level_screws_tune)

### BELTS_SHAPER_CALIBRATION
[BELTS_SHAPER_CALIBRATION](https://github.com/ghzserg/zmod/wiki/Calibrations_en#belts_shaper_calibration)

### CAMERA_OFF
[CAMERA_OFF](https://github.com/ghzserg/zmod/wiki/Zmod_en#camera_off)

### CAMERA_ON
[CAMERA_ON](https://github.com/ghzserg/zmod/wiki/Zmod_en#camera_on)

### CAMERA_RESTART
[CAMERA_RESTART](https://github.com/ghzserg/zmod/wiki/Zmod_en#camera_restart)

### CANCEL
[CANCEL](https://github.com/ghzserg/zmod/wiki/Main_en#cancel)

### CHECK_MD5
[CHECK_MD5](https://github.com/ghzserg/zmod/wiki/System_en#check_md5)

### CHECK_SYSTEM
[CHECK_SYSTEM](https://github.com/ghzserg/zmod/wiki/System_en#check_system)

### CLEAR_EMMC
[CLEAR_EMMC](https://github.com/ghzserg/zmod/wiki/System_en#clear_emmc)

### CLEAR_NOZZLE
[CLEAR_NOZZLE](https://github.com/ghzserg/zmod/wiki/Main_en#clear_nozzle)

### CLOSE_DIALOGS
[CLOSE_DIALOGS](https://github.com/ghzserg/zmod/wiki/Main_en#close_dialogs)

### COLDPULL
[COLDPULL](https://github.com/ghzserg/zmod/wiki/Filament_en#coldpull)

### COLOR
[COLOR](https://github.com/ghzserg/zmod/wiki/Filament_en#color)

### DATE_GET
[DATE_GET](https://github.com/ghzserg/zmod/wiki/System_en#date_get)

### DATE_SET
[DATE_SET](https://github.com/ghzserg/zmod/wiki/System_en#date_set)

### DISPLAY_OFF
[DISPLAY_OFF](https://github.com/ghzserg/zmod/wiki/System_en#display_off)

### DISPLAY_ON
[DISPLAY_ON](https://github.com/ghzserg/zmod/wiki/System_en#display_on)

### END_PRINT
[END_PRINT](https://github.com/ghzserg/zmod/wiki/Main_en#end_print)

### FAST_CLOSE_DIALOGS
[FAST_CLOSE_DIALOGS](https://github.com/ghzserg/zmod/wiki/Main_en#fast_close_dialogs)

### GET_ZMOD_DATA
[GET_ZMOD_DATA](https://github.com/ghzserg/zmod/wiki/Global_en#get_zmod_data)

### KAMP
[KAMP](https://github.com/ghzserg/zmod/wiki/Calibrations_en#kamp)

### LANG
[LANG](https://github.com/ghzserg/zmod/wiki/Gloabal_en#lang)

### LED
[LED](https://github.com/ghzserg/zmod/wiki/Main_en#led)

### LED_OFF
[LED_OFF](https://github.com/ghzserg/zmod/wiki/Main_en#led_off)

### LED_ON
[LED_ON](https://github.com/ghzserg/zmod/wiki/Main_en#led_on)

### LEVELING_PRINT_FILE
[LEVELING_PRINT_FILE](https://github.com/ghzserg/zmod/wiki/Main_en#leveling_print_file)

### LOAD_CELL_TARE
[LOAD_CELL_TARE](https://github.com/ghzserg/zmod/wiki/Calibrations_en#load_cell_tare)

### M600
[M600](https://github.com/ghzserg/zmod/wiki/Filament_en#m600)

### MEM
[MEM](https://github.com/ghzserg/zmod/wiki/System_en#mem)

### NEW_SAVE_CONFIG
[NEW_SAVE_CONFIG](https://github.com/ghzserg/zmod/wiki/Main_en#new_save_config)

### NOZZLE_CONTROL
[NOZZLE_CONTROL](https://github.com/ghzserg/zmod/wiki/Global_en#nozzle_control)

### PAUSE
[PAUSE](https://github.com/ghzserg/zmod/wiki/Main_en#pause)

### PID_TUNE_BED
[PID_TUNE_BED](https://github.com/ghzserg/zmod/wiki/Calibrations_en#pid_tune_bed)

### PID_TUNE_EXTRUDER
[PID_TUNE_EXTRUDER](https://github.com/ghzserg/zmod/wiki/Calibrations_en#pid_tune_extruder)

### PLAY_MIDI
[PLAY_MIDI](https://github.com/ghzserg/zmod/wiki/Main_en#play_midi)

### REBOOT
[REBOOT](https://github.com/ghzserg/zmod/wiki/Main_en#reboot)

### REMOVE_ZMOD
[REMOVE_ZMOD](https://github.com/ghzserg/zmod/wiki/Zmod_en#remove_zmod)

### RESTORE_TAR_CONFIG
[RESTORE_TAR_CONFIG](https://github.com/ghzserg/zmod/wiki/Zmod_en#restore_tar_config)

### RESUME
[RESUME](https://github.com/ghzserg/zmod/wiki/Main_en#resume)

### SAVE_ZMOD_DATA
[SAVE_ZMOD_DATA](https://github.com/ghzserg/zmod/wiki/Gloabal_en#save_zmod_data)

### SET_PAUSE_AT_LAYER
[SET_PAUSE_AT_LAYER](https://github.com/ghzserg/zmod/wiki/Filament_en#set_pause_at_layer)

### SET_PAUSE_NEXT_LAYER
[SET_PAUSE_NEXT_LAYER](https://github.com/ghzserg/zmod/wiki/Filament_en#set_pause_next_layer)

### SET_TIMEZONE
[SET_TIMEZONE](https://github.com/ghzserg/zmod/wiki/Gloabal_en#set_timezone)

### SHUTDOWN
[SHUTDOWN](https://github.com/ghzserg/zmod/wiki/Main_en#shutdown)

### SKIP_ZMOD
[SKIP_ZMOD](https://github.com/ghzserg/zmod/wiki/Zmod_en#skip_zmod)

### START_PRINT
[START_PRINT](https://github.com/ghzserg/zmod/wiki/Main_en#start_print)

### START_ZMOD
[START_ZMOD](https://github.com/ghzserg/zmod/wiki/Zmod_en#start_zmod)

### STOP_ZMOD
[STOP_ZMOD](https://github.com/ghzserg/zmod/wiki/Zmod_en#stop_zmod)

### TAR_CONFIG
[TAR_CONFIG](https://github.com/ghzserg/zmod/wiki/Zmod_en#tar_config)

### TEST_EMMC
[TEST_EMMC](https://github.com/ghzserg/zmod/wiki/System_en#test_emmc)

### UPDATE_MCU
[UPDATE_MCU](https://github.com/ghzserg/zmod/wiki/System_en#update_mcu)

### WEB
[WEB](https://github.com/ghzserg/zmod/wiki/System_en#web)

### ZFLASH
[ZFLASH](https://github.com/ghzserg/zmod/wiki/Zmod_en#zflash)

### ZRESTORE
[ZRESTORE](https://github.com/ghzserg/zmod/wiki/Zmod_en#zrestore)

### ZSHAPER
[ZSHAPER](https://github.com/ghzserg/zmod/wiki/Calibrations_en#zshaper)

### ZSSH_OFF
[ZSSH_OFF](https://github.com/ghzserg/zmod/wiki/Zmod_en#zssh_off)

### ZSSH_ON
[ZSSH_ON](https://github.com/ghzserg/zmod/wiki/Zmod_en#zssh_on)

### ZSSH_RELOAD
[ZSSH_RELOAD](https://github.com/ghzserg/zmod/wiki/Zmod_en#zssh_reload)

### ZSSH_RESTART
[ZSSH_RESTART](https://github.com/ghzserg/zmod/wiki/Zmod_en#zssh_restart)
