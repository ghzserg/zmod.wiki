> [🏠](Home) 🌍 **Languages:** [🇬🇧 English](en/macros/Calibrations) | [🇷🇺 Русский](ru/macros/Calibrations)

# Calibrations

A macro is a small program written in Klipper/Gcode language.

It can be called from:

*   A GCODE file
*   The Fluidd/Mainsail console (press the English letter `C` in Fluidd)

> \[!NOTE\]  
> _The value in parentheses is the default value_

---

|  
**🔷 Calibrations 🔷**

|  
| --- |  
| [PID\_TUNE\_BED](en/macros/Calibrations#pid_tune_bed) | [PID\_TUNE\_EXTRUDER](en/macros/Calibrations#pid_tune_extruder) | [ZSHAPER](en/macros/Calibrations#zshaper) |  
| [AUTO\_FULL\_BED\_LEVEL](en/macros/Calibrations#auto_full_bed_level) | [KAMP](en/macros/Calibrations#kamp) | [LOAD\_CELL\_TARE](en/macros/Calibrations#load_cell_tare) |  
| [BELTS\_SHAPER\_CALIBRATION](en/macros/Calibrations#belts_shaper_calibration) | [BED\_LEVEL\_SCREWS\_TUNE](en/macros/Calibrations#bed_level_screws_tune) |   |

[![Top](images/Top.svg)](#Calibrations)

---

### BED\_LEVEL\_SCREWS\_TUNE

Bed screw leveling calibration ([guide](https://www.klipper3d.org/Manual_Level.html#adjusting-bed-leveling-screws-using-the-bed-probe)).  
Parameters:

*   `EXTRUDER_TEMP` — extruder temperature (default: `240`)
*   `BED_TEMP` — bed temperature (default: `80`)

Measures the distance between the nozzle and bed screws, provides adjustment instructions, saves temperatures to avoid reheating, and waits for user confirmation. Users must manually reset temperatures after completion.

[![Top](images/Top.svg)](#Calibrations)

---

### LOAD\_CELL\_TARE

Reset load cell weight. Used during bed calibration.

[![Top](images/Top.svg)](#Calibrations)

---

### PID\_TUNE\_BED

Bed PID calibration.

*   `TEMPERATURE` — bed temperature (default: `80`)

Automatically calls `SAVE_CONFIG` after calibration. See also [NEW\_SAVE\_CONFIG](en/macros/Main#new_save_config).

To disable auto-save, use:

```
PID_CALIBRATE HEATER=heater_bed TARGET={temperature}
```

[![Top](images/Top.svg)](#Calibrations)

---

### PID\_TUNE\_EXTRUDER

Extruder PID calibration.  
Parameters:

*   `TEMPERATURE` — extruder temperature (default: `245`)
*   `COOLER` — fan speed (0-255, default: `255`)

Calibrate PID at your printing temperature and cooling settings.  
Automatically calls `SAVE_CONFIG` after calibration.

To disable auto-save, use:

```
PID_CALIBRATE HEATER=extruder TARGET={temperature}
```

[![Top](images/Top.svg)](#Calibrations)

---

### ZSHAPER

Input shaper calibration.  
Results are stored in:

*   `calibration_data_x.png`
*   `calibration_data_y.png`
*   CSV files

Read [fix\_scv](en/macros/Global#fix_scv)

[Graph visualization tool](https://github.com/theycallmek/Klipper-Input-Shaping-Assistant/releases).

[![Top](images/Top.svg)](#Calibrations)

---

### BELTS\_SHAPER\_CALIBRATION

CoreXY belt frequency analysis using a half-axis test.

*   `SPECTROGRAM` — `0` = disable spectrogram, `1` = enable (default: `1`)

**Requirements:**

*   256 MB RAM
*   Enabled SWAP

[![Top](images/Top.svg)](#Calibrations)

---

### KAMP

Adaptive bed mesh calibration with nozzle cleaning.  
Parameters:

*   `EXTRUDER_TEMP` — extruder temperature (default: `240`)
*   `BED_TEMP` — bed temperature (default: `80`)

**Usage in Orca:**  
Add as the first line:

```
KAMP EXTRUDER_TEMP=[nozzle_temperature_initial_layer] BED_TEMP=[bed_temperature_initial_layer_single]
```

**Recommended:** Use [START\_PRINT](en/macros/Main#start_print) with `SAVE_ZMOD_DATA PRINT_LEVELING=1 USE_KAMP=1` and `SAVE_ZMOD_DATA CLEAR=LINE_PURGE` to utilize purge areas.

[Bed leveling options](en/FAQ#what-options-are-available-for-bed-leveling)

[![Top](images/Top.svg)](#Calibrations)

---

### AUTO\_FULL\_BED\_LEVEL

Full bed leveling with nozzle cleaning.  
Parameters:

*   `EXTRUDER_TEMP` — extruder temperature (default: `230`)
*   `BED_TEMP` — bed temperature (default: `80`)
*   `PROFILE` — mesh profile name (default: `auto`)

**Usage in Orca:**

```
AUTO_FULL_BED_LEVEL EXTRUDER_TEMP=[nozzle_temperature_initial_layer] BED_TEMP=[bed_temperature_initial_layer_single]
M190 S[bed_temperature_initial_layer_single]
M104 S[nozzle_temperature_initial_layer]
```

**Recommended:** Use [START\_PRINT](en/macros/Main#start_print) with `SAVE_ZMOD_DATA PRINT_LEVELING=1`.

[Bed leveling options](en/FAQ#what-options-are-available-for-bed-leveling)

---

[![Back](images/Back.svg)](en/macros/Main)  
[![Top](images/Top.svg)](#Calibrations)  
[![Forward](images/Forward.svg)](en/macros/Global)