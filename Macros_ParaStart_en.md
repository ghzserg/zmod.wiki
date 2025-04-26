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
  <th colspan="5" style="text-align:center;"><h1>Parameters Used During Print Start and Bed Leveling [START PRINT]</h1></th>
</tr></thead>
<tbody>
 <tr>
  <td width="25%" align="center" valign="center"><a href="Macros_ParaStart_en#midi_start">MIDI_START</a></td>
  <td width="25%" align="center" valign="center"><a href="Macros_ParaStart_en#preclear">PRECLEAR</a></td>
  <td width="25%" align="center" valign="center"><a href="Macros_ParaStart_en#print_leveling">PRINT_LEVELING</a></td>
  <td width="25%" align="center" valign="center"><a href="Macros_ParaStart_en#use_kamp">USE_KAMP</a></td>
  <td width="25%" align="center" valign="center"><a href="Macros_ParaStart_en#mesh_test">MESH_TEST</a></td>
 </tr>
 <tr>
  <td width="25%" align="center" valign="center"><a href="Macros_ParaStart_en#force_md5">FORCE_MD5</a></td>
  <td width="25%" align="center" valign="center"><a href="Macros_ParaStart_en#disable_skew_correct">DISABLE_SKEW_CORRECT</a></td>
  <td width="25%" align="center" valign="center"><a href="Macros_ParaStart_en#load_zoffset">LOAD_ZOFFSET</a></td>
  <td width="25%" align="center" valign="center"><a href="Macros_ParaStart_en#disable_priming">DISABLE_PRIMING</a></td>
  <td width="25%" align="center" valign="center"><a href="Macros_ParaStart_en#clear">CLEAR</a></td>
 </tr>
 </tbody>
</table>

---


### Parameters Used During Print Start and Bed Leveling [START_PRINT]  
#### MIDI_START  
Play MIDI at print start (""). Use `0` to disable.  
**Example:** `SAVE_ZMOD_DATA MIDI_START=Pain-Shut-your-mouth.mid`  

#### PRECLEAR  
Enable nozzle pre-cleaning in [CLEAR_NOZZLE](#clear_nozzle).  
- `0` = Disabled (default)  
- `1` = Enabled  
**Example:** `SAVE_ZMOD_DATA PRECLEAR=0`  

#### PRINT_LEVELING  
Always build a bed mesh before printing (using the native screen if enabled).  
- `0` = Disabled (default)  
- `1` = Enabled  
*To use native screen bed leveling, enable "Local Network Only" in printer settings:  
`Settings` → `WiFi icon` → `Network Mode` → Toggle "Local Network Only`.*  
**Example:** `SAVE_ZMOD_DATA PRINT_LEVELING=1`  

#### USE_KAMP  
Use adaptive bed mesh (KAMP) instead of full mesh where possible.  
- `0` = Disabled (default)  
- `1` = Enabled  
*Recommended to set `SAVE_ZMOD_DATA CLEAR=LINE_PURGE` to use the purge area for mesh calibration.*  
**Example:** `SAVE_ZMOD_DATA USE_KAMP=1`  

#### MESH_TEST  
Test bed mesh before printing.  
- `0` = Disabled  
- `1` = Enabled (default)  
Probes the bed to verify the loaded mesh matches the physical setup. Triggers a warning if deviations exceed ±0.21mm.  
**Example:** `SAVE_ZMOD_DATA MESH_TEST=0`  

#### FORCE_MD5  
Validate file integrity using MD5 checksums. Corrupted files are deleted.  
- `0` = Disabled  
- `1` = Enabled (default)  
*Add [addMD5.bat](https://github.com/ghzserg/zmod_ff5m/blob/1.4/addMD5.bat) (Windows) or [addMD5.sh](https://github.com/ghzserg/zmod_ff5m/blob/1.4/addMD5.sh) (Linux) to post-processing scripts in your slicer.*  
**Example:** `SAVE_ZMOD_DATA FORCE_MD5=1`  

#### DISABLE_SKEW_CORRECT  
Disable skew correction.  
- `0` = Load `skew_profile` (default)  
- `1` = Disabled  
[Learn more](https://www.klipper3d.org/Skew_Correction.html)  
**Example:** `SAVE_ZMOD_DATA DISABLE_SKEW_CORRECT=1`  

#### LOAD_ZOFFSET  
Load saved Z-offset from `SET_GCODE_OFFSET`.  
- `0` = Disabled  
- `1` = Enabled (default)  
[How Z-offset works](https://github.com/ghzserg/zmod/wiki/FAQ_en#how-does-z-offset-work)  
**Example:** `SAVE_ZMOD_DATA LOAD_ZOFFSET=0`  

#### DISABLE_PRIMING  
Disable nozzle priming extrusion.  
- `0` = Enabled (default)  
- `1` = Disabled  
**Example:** `SAVE_ZMOD_DATA DISABLE_PRIMING=0`  

#### CLEAR  
Select nozzle purge method:  
- `_CLEAR1`: Orca-style (may scratch bed with KAMP)  
- `_CLEAR2`: FF group variant 1 (may scratch bed)  
- `_CLEAR3`: FF group variant 2 (may scratch bed)  
- `_CLEAR4`: Top-right to bottom-left wipe  
- `_CLEAR_TRAP`: Brush-assisted wipe (top-right)  
- `LINE_PURGE`: KAMP purge (default)  
*Custom purge macros can be added to `mod_data/user.cfg`.*  
**Example:** `SAVE_ZMOD_DATA CLEAR=LINE_PURGE`  
