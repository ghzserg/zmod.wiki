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
    <th colspan="6" style="text-align:center;"><h1>Calibrations</h1></th>
  </tr></thead>
<tbody>
  <tr>
    <td width="25%" align="center" valign="center"><a href="Macros_Calibrations_en#bed_level_screws_tune">BED_LEVEL_SCREWS_TUNE</a></td>
    <td width="25%" align="center" valign="center"><a href="Macros_Calibrations_en#load_cell_tare">LOAD_CELL_TARE</a></td>
    <td width="25%" align="center" valign="center"><a href="Macros_Calibrations_en#pid_tune_bed">PID_TUNE_BED</a></td>
    <td width="25%" align="center" valign="center"><a href="Macros_Calibrations_en#pid_tune_extruder">PID_TUNE_EXTRUDER</a></td>
    <td width="25%" align="center" valign="center"><a href="Macros_Calibrations_en##zshaper">ZSHAPER</a></td>
    <td width="25%" align="center" valign="center"><a href="Macros_Calibrations_en#nozzle_control">NOZZLE_CONTROL</a></td>
  </tr>
 </tbody>
</table>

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

Detects part detachment or nozzle collision with the bed.  

Emergency printer shutdown if weight limit is exceeded.  

WEIGHT - weight in grams (1500)  

Settings persist after reboot.  

Set `NOZZLE_CONTROL WEIGHT=0` to disable this feature.  

*Control is disabled until the first macro call.*

When using the stock screen, executing the macro reboots the printer.  

When operating without the stock screen, it restarts Klipper since configuration files are modified.  

Everything works automatically, but the following macros are also available for use in Gcode:  

- `ZCONTROL_ON` - activate monitoring  
- `ZCONTROL_OFF` - deactivate monitoring  
- `ZCONTROL_STATUS` - check function status  
- `ZCONTROL_PAUSE` - trigger pause on detection (pause executes only after command queue clears; avoid enabling on first layers)  
- `ZCONTROL_ABORT` - trigger KLIPPER shutdown on detection  

To enable nozzle monitoring on first layers, add `ZCONTROL_PAUSE` via the slicer at the layer where pause should replace abort.  