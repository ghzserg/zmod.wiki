<h1 align="center">Pro</h1>
Макрос - это небольшая программа на языке Klipper/Gcode. 

Он может вызываться:
- Из файла GCODE
- Из консоли Fluidd/Mainsaill (нажать английскую букву `C` в fluidd)

> [!NOTE]
> *Значение указанное в скобках - это значение по умолчанию*
---
<p align="center"><strong>🔷 Pro 🔷</strong></p>

***
<table style="width: 100%; table-layout: fixed;" align="center">
<tbody>
 <tr>
  <td align="center"><a href="https://github.com/ghzserg/zmod/wiki/Pro_ru#air_circulation_external">AIR_CIRCULATION_EXTERNAL</a></td>
  <td align="center"><a href="https://github.com/ghzserg/zmod/wiki/Pro_ru#air_circulation_internal">AIR_CIRCULATION_INTERNAL</a></td>
  <td align="center"><a href="https://github.com/ghzserg/zmod/wiki/Pro_ru#air_circulation_stop">AIR_CIRCULATION_STOP</a></td>
 </tr>
</tbody>
</table>

---
<div align="center">

[![Back](https://github.com/ghzserg/zmod/wiki/images/Back.svg)](https://github.com/ghzserg/zmod/wiki/Telegram_ru)
[![Top](https://github.com/ghzserg/zmod/wiki/images/Top.svg)](#pro)
[![Forward](https://github.com/ghzserg/zmod/wiki/images/Forward.svg)](https://github.com/ghzserg/zmod/wiki/Recomendations_en)

</div>
### AIR_CIRCULATION_INTERNAL

Включить внутреннюю циркуляцию

<div align="center">

[![Top](https://github.com/ghzserg/zmod/wiki/images/Top.svg)](#pro)

</div>

---
### AIR_CIRCULATION_EXTERNAL

Включить внешнюю циркуляцию

<div align="center">

[![Top](https://github.com/ghzserg/zmod/wiki/images/Top.svg)](#pro)

</div>

---
### AIR_CIRCULATION_STOP

Выключить циркуляцию

<div align="center">

[![Top](https://github.com/ghzserg/zmod/wiki/images/Top.svg)](#pro)

</div>

---
## Пауза на слое

Чтобы эти функции работали, нужно в стартовый код добавить:
```
SET_PRINT_STATS_INFO TOTAL_LAYER=[total_layer_count]
```

В код смены слоя добавить:
```
SET_PRINT_STATS_INFO CURRENT_LAYER={layer_num + 1}
```

<div align="center">

[![Top](https://github.com/ghzserg/zmod/wiki/images/Top.svg)](#pro)

</div>

---
### SET_PAUSE_NEXT_LAYER

Установить паузу/вызвать макрос на следующем слое
- ENABLE - 0 - выключить, 1 - включить (1)
- MACRO - макрос, для вызова (`PAUSE`)

<div align="center">

[![Top](https://github.com/ghzserg/zmod/wiki/images/Top.svg)](#pro)

</div>

---
### SET_PAUSE_AT_LAYER

Включить/Выключить паузу на конкретном номере слоя

- ENABLE - 0 - выключить, 1 - включить (1)
- MACRO - макрос, для вызова (`PAUSE`)
- LAYER - номер слоя (0)

<div align="center">

[![Top](https://github.com/ghzserg/zmod/wiki/images/Top.svg)](#pro)

</div>

---
<div align="center">

[![Back](https://github.com/ghzserg/zmod/wiki/images/Back.svg)](https://github.com/ghzserg/zmod/wiki/Telegram_ru)
[![Top](https://github.com/ghzserg/zmod/wiki/images/Top.svg)](#pro)
[![Forward](https://github.com/ghzserg/zmod/wiki/images/Forward.svg)](https://github.com/ghzserg/zmod/wiki/Recomendations_en)

</div>
