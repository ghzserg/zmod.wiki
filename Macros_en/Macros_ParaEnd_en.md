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
  <th colspan="4" style="text-align:center;"><h1>Parameters Used During Print Start and Bed Leveling [END_PRINT]</h1></th>
</tr></thead>
<tbody>
 <tr>
  <td width="25%" align="center" valign="center"><a href="Macros_ParaEnd_en#midi_end">MIDI_END</a></td>
  <td width="25%" align="center" valign="center"><a href="Macros_ParaEnd_en#close_dialogs-1">CLOSE_DIALOGS</a></td>
  <td width="25%" align="center" valign="center"><a href="Macros_ParaEnd_en#stop_motor">STOP_MOTOR</a></td>
  <td width="25%" align="center" valign="center"><a href="Macros_ParaEnd_en#auto_reboot">AUTO_REBOOT</a></td>
 </tr>
 </tbody>
</table>

---

### Parameters Used During Print End/Cancel [END_PRINT]  
#### MIDI_END  
Play MIDI at print end (""). Use `0` to disable.  
**Example:** `SAVE_ZMOD_DATA MIDI_END=Pain-Shut-your-mouth.mid`  

#### CLOSE_DIALOGS  
Auto-close print completion dialogs.  
- `0` = Disabled (default)  
- `1` = Slow close  
- `2` = Fast close  
*Enable "Local Network Only" for fast closing.*  
**Example:** `SAVE_ZMOD_DATA CLOSE_DIALOGS=2`  

#### STOP_MOTOR  
Disable motors 25 seconds after print/cancel.  
- `0` = Disabled  
- `1` = Enabled (default)  
**Example:** `SAVE_ZMOD_DATA STOP_MOTOR=1`  

#### AUTO_REBOOT  
Auto-reboot after print:  
- `0` = Disabled (default)  
- `1` = Full reboot (`REBOOT`)  
- `2` = Firmware restart (`FIRMWARE_RESTART` for headless mode)  
**Example:** `SAVE_ZMOD_DATA AUTO_REBOOT=0`  