# ZMOD Macros List  
A macro is a small program written in Klipper/Gcode.  

It can be called from:  
- A GCODE file  
- The Fluidd/Mainsail console (press the `C` key in Fluidd).  

*Default values are shown in parentheses.*  

---

## Main  
### START_PRINT  
Replaces the native start G-code (if using the screen, add M140/M190 for bed temp and M109/M104 for extruder temp).  
- **EXTRUDER_TEMP**: Extruder temperature (245).  
- **BED_TEMP**: Bed temperature (80).  
- **MESH**: Name of the bed mesh to load. If empty, no mesh is loaded. If it doesn’t exist, a new mesh will be created ("").  
- **FORCE_LEVELING**: Force bed leveling (False).  
- **SKIP_LEVELING**: Skip bed leveling under any conditions. Overrides FORCE_KAMP and FORCE_LEVELING (False).  
- **FORCE_KAMP**: Build an adaptive bed mesh (False). *Recommended to also set `SAVE_ZMOD_DATA CLEAR=LINE_PURGE` to use the purge area for mesh calibration.*  
- **Z_OFFSET**: Set Z offset (0.0).  
- **SKIP_ZOFFSET**: For native screen printing, do not set Z offset (True for native screen / False for headless mode).  
- **INTERNAL**: For Pro versions in headless mode: 0 = external airflow, 1 = internal recirculation (1).  

**Notes:**  
- Any calibration (FORCE_KAMP or FORCE_LEVELING) triggers [CLEAR_NOZZLE](https://github.com/ghzserg/zmod/wiki/Macros_en#clear_nozzle).  
- During START_PRINT, [ZSSH_RELOAD](https://github.com/ghzserg/zmod/wiki/Macros_en#zssh_reload) restores SSH connections if needed.  

**Example for Orca with native screen:**  
Replace the start G-code with:  
```  
START_PRINT EXTRUDER_TEMP=[nozzle_temperature_initial_layer] BED_TEMP=[bed_temperature_initial_layer_single]  
M190 S[bed_temperature_initial_layer_single]  
M104 S[nozzle_temperature_initial_layer]  
```  

**Example for Orca in headless mode:**  
```  
START_PRINT EXTRUDER_TEMP=[nozzle_temperature_initial_layer] BED_TEMP=[bed_temperature_initial_layer_single]  
```  

To display layer count correctly in Fluidd, add to the start G-code:  
```  
SET_PRINT_STATS_INFO TOTAL_LAYER=[total_layer_count]  
```  
And add to the layer change G-code:  
```  
SET_PRINT_STATS_INFO CURRENT_LAYER={layer_num + 1}  
```  

[Bed leveling options](https://github.com/ghzserg/zmod/wiki/FAQ_en#what-bed-leveling-methods-are-available)  

#### Global Flags (set via [SAVE_ZMOD_DATA](https://github.com/ghzserg/zmod/wiki/Macros_en#save_zmod_data)):  
- **PRECLEAR**: Enable nozzle pre-cleaning in [CLEAR_NOZZLE](https://github.com/ghzserg/zmod/wiki/Macros_en#clear_nozzle) (0 = off, 1 = on).  
- **CLEAR**: Nozzle purge method (LINE_PURGE).  
- **PRINT_LEVELING**: Always build a bed mesh before printing (0 = off, 1 = on).  
- **USE_KAMP**: Use adaptive mesh (KAMP) instead of full mesh (0 = off, 1 = on).  
- **DISABLE_PRIMING**: Disable priming extrusion (0 = off, 1 = on).  
- **FORCE_MD5**: Verify file MD5 checksums (1 = enabled by default).  
- **DISABLE_SKEW_CORRECT**: Disable skew correction (1 = disabled).  
- **AUTO_REBOOT**: Auto-reboot after print (0 = off, 1 = reboot, 2 = firmware restart).  
- **CLOSE_DIALOGS**: Auto-close dialogs post-print (0 = off, 1 = slow, 2 = fast).  
- **STOP_MOTOR**: Disable motors 25 seconds after print (1 = on).  
- **MIDI_START/END**: Play MIDI files at print start/end ("").  

---

### END_PRINT  
Replaces the native end G-code.  

#### Global Flags (set via [SAVE_ZMOD_DATA](https://github.com/ghzserg/zmod/wiki/Macros_en#save_zmod_data)):  
- **AUTO_REBOOT**: Auto-reboot after print (0 = off, 1 = reboot, 2 = firmware restart).  
- **CLOSE_DIALOGS**: Auto-close dialogs post-print (0 = off, 1 = slow, 2 = fast).  
- **STOP_MOTOR**: Disable motors 25 seconds after print (1 = on).  
- **MIDI_END**: Play MIDI at print end ("").  

---

### KAMP  
Adaptive bed leveling with nozzle cleaning.  
- **EXTRUDER_TEMP**: Extruder temperature (240).  
- **BED_TEMP**: Bed temperature (80).  

**Recommended:** Use [START_PRINT](https://github.com/ghzserg/zmod/wiki/Macros_en#start_print) with `SAVE_ZMOD_DATA PRINT_LEVELING=1 USE_KAMP=1`.  

---

### AUTO_FULL_BED_LEVEL  
Full bed calibration with nozzle cleaning.  
- **EXTRUDER_TEMP**: Extruder temperature (230).  
- **BED_TEMP**: Bed temperature (80).  
- **PROFILE**: Mesh profile name (auto).  

---

### LEVELING_PRINT_FILE  
Print a file with native screen bed leveling.  
- **FILENAME**: File to print.  

*Requires enabling "Local Network Only" in printer settings.*  

---

### CANCEL  
Abort the current print.  

---

### CLEAR_NOZZLE  
Nozzle cleaning (native method).  
- **EXTRUDER_TEMP**: Extruder temperature (230).  
- **BED_TEMP**: Bed temperature (80).  

*Enable pre-cleaning via `SAVE_ZMOD_DATA PRECLEAR=1`.*  

---

### LED_ON  
Turn on LED lighting.  

### LED_OFF  
Turn off LED lighting.  

### LED  
Set LED brightness.  
- **S**: Brightness percentage (50).  

---

### PAUSE  
Pause the print.  

### RESUME  
Resume the print.  

---

### PLAY_MIDI  
Play a MIDI file.  
- **FILE**: Filename (e.g., `For_Elise.mid`). Files are stored in `mod_data/midi/`.  

---

### REBOOT  
Reboot the printer.  

---

### CLOSE_DIALOGS  
Slowly close dialogs on the native screen (may cause freezes).  

### FAST_CLOSE_DIALOGS  
Quickly close dialogs on the native screen. *Requires enabling "Local Network Only".*  

---

### NEW_SAVE_CONFIG  
Save Klipper configuration without freezing the screen (experimental).  

---

### ZRESTORE  
Resume print after power loss or errors. *Disabled when using the native screen.*  

---

## Calibrations  
### BED_LEVEL_SCREWS_TUNE  
Bed screw adjustment using probe.  
- **EXTRUDER_TEMP**: Extruder temperature (240).  
- **BED_TEMP**: Bed temperature (80).  

---

### LOAD_CELL_TARE  
Reset strain gauge weight.  

---

### PID_TUNE_BED  
PID calibration for the bed.  
- **TEMPERATURE**: Target temperature (80).  

---

### PID_TUNE_EXTRUDER  
PID calibration for the extruder.  
- **TEMPERATURE**: Target temperature (245).  
- **COOLER**: Fan speed (255).  

---

### ZSHAPER  
Input shaper calibration. Graphs are saved in `mod_data/`.  

### BELTS_SHAPER_CALIBRATION  
Belt resonance analysis.  
- **SPECTROGRAM**: Generate spectrogram (1 = enabled).  

---

### NOZZLE_CONTROL  
Emergency shutdown if nozzle collision or part detachment is detected.  
- **WEIGHT**: Trigger threshold in grams (1500). Set to `0` to disable.  

---

## Layer Pause  
### SET_PAUSE_NEXT_LAYER  
Pause/trigger macro on the next layer.  
- **ENABLE**: 0 = off, 1 = on (1).  
- **MACRO**: Macro to execute (`PAUSE`).  

### SET_PAUSE_AT_LAYER  
Pause/trigger macro at a specific layer.  
- **ENABLE**: 0 = off, 1 = on (1).  
- **MACRO**: Macro to execute (`PAUSE`).  
- **LAYER**: Layer number (0).  

---

## Filament  
### COLDPULL  
Cold pull nozzle cleaning. Follow on-screen instructions.  

### M600  
Filament change.  

### COLOR  
*AD5X only*: Filament type/color management (native screen required).  

---

## System  
### CAMERA_ON  
Enable alternate camera.  
- **WIDTH**: Resolution width (640).  
- **HEIGHT**: Resolution height (480).  
- **FPS**: Framerate (20).  
- **VIDEO**: Camera device (`video0`).  
- **FS**: Fix frame size for unstable cameras (0 = off).  

### CAMERA_OFF  
Disable alternate camera.  

### CAMERA_RESTART  
Restart alternate camera.  

---

### GET_ZMOD_DATA  
View current ZMOD parameters.  

### SAVE_ZMOD_DATA  
Save global ZMOD parameters (persistent after reboots).  

**Usage:**  
```  
SAVE_ZMOD_DATA PARAMETER=value  
```  
Example:  
```  
SAVE_ZMOD_DATA CLOSE_DIALOGS=2  
```  

---

### SHUTDOWN  
Power off the printer.  

### REMOVE_ZMOD  
Uninstall ZMOD.  

### SKIP_ZMOD  
Reboot without starting Moonraker/Fluidd.  

---

### DISPLAY_ON  
Enable native screen.  

### DISPLAY_OFF  
Disable native screen (saves RAM).  

---

### MEM  
Show memory usage.  

### TEST_EMMC  
Test EMMC/USB/SWAP performance.  

### CLEAR_EMMC  
Clear logs/GCODE.  

---

### DATE_GET  
Show current time.  

### DATE_SET  
Set system time.  

---

### WEB  
Switch between Fluidd and Mainsail.  

### SET_TIMEZONE  
Configure timezone.  

---

### TAR_CONFIG  
Backup logs and configs.  

### ZFLASH  
Update ZMOD via USB.  

---

### STOP_ZMOD  
Stop Moonraker/Fluidd.  

### START_ZMOD  
Start Moonraker/Fluidd.  

---

### CHECK_MD5  
Validate file checksums.  

### UPDATE_MCU  
Update MCU firmware.  

### CHECK_SYSTEM  
Verify OS file integrity.  

---

### ZSSH_ON  
Enable SSH server.  
- **SSH_SERVER**: SSH server IP.  
- **SSH_PORT**: SSH port.  
- **SSH_USER**: SSH username.  
- **VIDEO_PORT**: Camera port.  
- **MOON_PORT**: Moonraker port.  

### ZSSH_OFF  
Disable SSH server.  

### ZSSH_RESTART  
Restart SSH server.  

### ZSSH_RELOAD  
Reload SSH configuration.  

---

## Telegram Bot  
### Description  
Remote control via Telegram.  

### Bot Setup  
1. Create a bot using [@BotFather](https://t.me/BotFather).  
2. Note the bot token and chat ID.  

### Server Deployment  
#### One-Command Install (Debian):  
```  
curl -sL https://raw.githubusercontent.com/ghzserg/zmod_ff5m/1.4/telegram/install.sh | sudo bash -s
```  

#### Manual Setup:  
1. Install Docker:  
   ```  
   sudo apt update && sudo apt install docker.io  
   ```  
2. Deploy the bot:  
   ```  
   git clone https://github.com/ghzserg/zmod_ff5m  
   cd zmod_ff5m/telegram  
   docker-compose up -d  
   ```  

#### SSH Keys  
Add your SSH public key to `authorized_keys` on the printer.  

#### Start ZSSH  
Run `ZSSH_ON` on the printer.  

