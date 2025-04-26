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
    <th colspan="5" style="text-align:center;"><h1>Pause and Filament</h1></th>
  </tr></thead>
<tbody>
  <tr>
    <td width="25%" align="center" valign="center"><a href="Macros_Pause_Fila_en#set_pause_next_layer">Layer Pause</a></td>
    <td width="25%" align="center" valign="center"><a href="Macros_Pause_Fila_en#set_pause_at_layer">Pause at Layer</a></td>
    <td width="25%" align="center" valign="center"><a href="Macros_Pause_Fila_en#coldpull">COLDPULL</a></td>
    <td width="25%" align="center" valign="center"><a href="Macros_Pause_Fila_en#m600">M600</a></td>
    <td width="25%" align="center" valign="center"><a href="Macros_Pause_Fila_en#color">COLOR (AD5X)</a></td>
   </tr>
 </tbody>
</table>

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