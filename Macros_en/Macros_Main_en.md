<style>/* Enable smooth scrolling */
@media screen and (prefers-reduced-motion: no-preference) {
  html {
    scroll-behavior: smooth;
  }
}

/* Style the button */
.top-link {
  transition:       all .25s ease-in-out;
  position:         fixed;
  bottom:           0;
  right:            0;
  display:          inline-flex;
  color:            #000000;

  cursor:           pointer;
  align-items:      center;
  justify-content:  center;
  margin:           0 2em 2em 0;
  border-radius:    50%;
  padding:          .25em;
  width:            1em;
  height:           1em;
  background-color: #F8F8F8;
 }
</style>

<a class="top-link hide" href="#top">↑</a>
<a name="top"></a>


<h1><p style="text-align:center;">ZMOD End Print Parameters List</p></h1>

A macro is a small program written in Klipper/Gcode.  

It can be called from:  
- A GCODE file  
- The Fluidd/Mainsail console (press the `C` key in Fluidd).  

> [!NOTE]
> *Default values are shown in parentheses.*
---

<table><thead>
  <tr>
    <th colspan="4" style="text-align:center;"><h1>Main</h1></th>
  </tr></thead>
<tbody>
  <tr>
    <td width="25%" align="center" valign="center"><a href="Macros_Main_en#lang">LANG</a></td>
    <td width="25%" align="center" valign="center"><a href="Macros_Main_en#start_print">START PRINT</a></td>
    <td width="25%" align="center" valign="center"><a href="Macros_Main_en#map_removal_algorithm">MAP REMOVAL ALGORITHM</a></td>
    <td width="25%" align="center" valign="center"><a href="Macros_Main_en#end_print">END PRINT</a></td>
  </tr>
 <tr>
    <td width="25%" align="center" valign="center"><a href="Macros_Main_en#kamp">KAMP</a></td>
    <td width="25%" align="center" valign="center"><a href="Macros_Main_en#auto_full_bed_level">AUTO FULL BED_LEVEL</a></td>
    <td width="25%" align="center" valign="center"><a href="Macros_Main_en#leveling_print_file">LEVELING PRINT FILE</a></td>
    <td width="25%" align="center" valign="center"><a href="Macros_Main_en#cancel">CANCEL</a></td>
  </tr>
  <tr>
    <td width="25%" align="center" valign="center"><a href="Macros_Main_en#clear_nozzle">CLEAR NOZZLE</a></td>
    <td width="25%" align="center" valign="center"><a href="Macros_Main_en#led_on">LED ON</a></td>
    <td width="25%" align="center" valign="center"><a href="Macros_Main_en#led_off">LED OFF</a></td>
    <td width="25%" align="center" valign="center"><a href="Macros_Main_en#led">LED</a></td>
  </tr>
  <tr>
    <td width="25%" align="center" valign="center"><a href="Macros_Main_en#resume">RESUME</a></td>
    <td width="25%" align="center" valign="center"><a href="Macros_Main_en#pause">PAUSE</a></td>
    <td width="25%" align="center" valign="center"><a href="Macros_Main_en#play_midi">PLAY MIDI</a></td>
    <td width="25%" align="center" valign="center"><a href="Macros_Main_en#reboot">REBOOT</a></td>
  </tr>
  <tr>
    <td width="25%" align="center" valign="center"><a href="Macros_Main_en#close_dialogs">CLOSE DIALOGS</a></td>
    <td width="25%" align="center" valign="center"><a href="Macros_Main_en#fast_close_dialogs">FAST CLOSE DIALOGS</a></td>
    <td width="25%" align="center" valign="center"><a href="Macros_Main_en#new_save_config">NEW SAVE CONFIG</a></td>
    <td width="25%" align="center" valign="center"><a href="Macros_Main_en#zrestore">ZRESTORE</a></td>
  </tr>
</tbody>
</table>

### LANG

Set the language for zmod to work in.

- LANG - language, en - English, ru - Russian, de - German, fr - French, it - Italian, es - Spanish, zh - Chinese, ja - Japanese, ko - Korean (en)

Example:
```
LANG LANG=en
```
---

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

### MAP_REMOVAL_ALGORITHM

- If MESH is not empty, then the map with the name written in the MESH parameter is loaded
- If SKIP_LEVELING = True - then the table map will not be removed under any circumstances
- Otherwise,
- If FORCE_CAMP = True, then KAMP is removed
- Otherwise
- If the table map is not loaded (the native head always loads the MESH_DATA map) or if FORCE_LEVELING = True
- Then the table map is started, but it is not saved.
	
---

### END_PRINT  
Replaces the native end G-code.  

> Global Flags (set via [SAVE_ZMOD_DATA](https://github.com/ghzserg/zmod/wiki/Macros_en#save_zmod_data)):  
- **AUTO_REBOOT**: Auto-reboot after print (0 = off, 1 = reboot, 2 = firmware restart).  
- **CLOSE_DIALOGS**: Auto-close dialogs post-print (0 = off, 1 = slow, 2 = fast).  
- **STOP_MOTOR**: Disable motors 25 seconds after print (1 = on).  
- **MIDI_END**: Play MIDI at print end ("").  

---

### KAMP  
> Adaptive bed leveling with nozzle cleaning.  
- **EXTRUDER_TEMP**: Extruder temperature (240).  
- **BED_TEMP**: Bed temperature (80).  

**Recommended:** Use [START_PRINT](https://github.com/ghzserg/zmod/wiki/Macros_en#start_print) with `SAVE_ZMOD_DATA PRINT_LEVELING=1 USE_KAMP=1`.  

---

### AUTO_FULL_BED_LEVEL
> Full bed calibration with nozzle cleaning.  
- **EXTRUDER_TEMP**: Extruder temperature (230).  
- **BED_TEMP**: Bed temperature (80).  
- **PROFILE**: Mesh profile name (auto).  

---

### LEVELING_PRINT_FILE  
> Print a file with native screen bed leveling.  
- **FILENAME**: File to print.  

*Requires enabling "Local Network Only" in printer settings.*  

---

### CANCEL  
Abort the current print.  

---

### CLEAR_NOZZLE  
> Nozzle cleaning (native method).  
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
> Play a MIDI file.  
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