<h1 align="center">Calibrations</h1>

*[Read in English](https://wiki.zmod.link/Calibrations/)*

Макрос - это небольшая программа на языке Klipper/Gcode.

Он может вызываться:
- Из файла GCODE
- Из консоли Fluidd/Mainsail (нажать английскую букву `C` в fluidd)

> [!NOTE]
> *Значение указанное в скобках - это значение по умолчанию*

[@zmod_help_bot](http://t.me/zmod_help_bot)

---

<table style="width: 100%; table-layout: fixed;" align="center">
<thead><tr>
  <th colspan="3"><p align="center"><strong>🔷 Калибровка 🔷</strong></p></th>
</tr></thead>
<tbody>
 <tr>
  <td align="center"><a href="https://wiki.zmod.link/ru/Calibrations/#pid_tune_bed">PID_TUNE_BED</a></td>
  <td align="center"><a href="https://wiki.zmod.link/ru/Calibrations/#pid_tune_extruder">PID_TUNE_EXTRUDER</a></td>
  <td align="center"><a href="https://wiki.zmod.link/ru/Calibrations/#zshaper">ZSHAPER</a></td>
 </tr>
 <tr>
  <td align="center"><a href="https://wiki.zmod.link/ru/Calibrations/#auto_full_bed_level">AUTO_FULL_BED_LEVEL</a></td>
  <td align="center"><a href="https://wiki.zmod.link/ru/Calibrations/#kamp">KAMP</a></td>
  <td align="center"><a href="https://wiki.zmod.link/ru/Calibrations/#load_cell_tare">LOAD_CELL_TARE</a></td>
 </tr>
 <tr>
  <td align="center"><a href="https://wiki.zmod.link/ru/Calibrations/#belts_shaper_calibration">BELTS_SHAPER_CALIBRATION</a></td>
  <td align="center"><a href="https://wiki.zmod.link/ru/Calibrations/#bed_level_screws_tune">BED_LEVEL_SCREWS_TUNE</a></td>
  <td align="center"><a href="https://wiki.zmod.link/ru/Calibrations/#load_zoffset_native">LOAD_ZOFFSET_NATIVE</a></td>
 </tr>
</tbody>
</table>

<div align="center">

[![Top](https://github.com/ghzserg/zmod/wiki/images/Top.svg)](#Calibrations)

</div>

---

> [!TIP]
> [Калибровка принтера для новичков](https://wiki.zmod.link/ru/Setup/#калибровка-принтера-для-новичков)

---

### BED_LEVEL_SCREWS_TUNE

Эта документация устарела. [Актуальная версия доступна по ссылке](https://wiki.zmod.link/ru/Calibrations/#bed-level-screws-tune)

Калибровка винтов стола ([инструкция](https://www.klipper3d.org/Manual_Level.html#adjusting-bed-leveling-screws-using-the-bed-probe))
- EXTRUDER_TEMP - температура  экструдера (240)
- BED_TEMP - температура  стола (80)

Измеряет расстояние от сопла до винтов и выдает советы как крутить винты. Потом сохраняет температуры, чтобы не разогревать заново, ждёт пока пользователь отрегулирует винты и заново нажмет кнопку калибровки. Если калибровка закончена, то надо пользователю сбросить температуру самостоятельно.

<div align="center">

[![Top](https://github.com/ghzserg/zmod/wiki/images/Top.svg)](#Calibrations)

</div>

---

### LOAD_CELL_TARE

Эта документация устарела. [Актуальная версия доступна по ссылке](https://wiki.zmod.link/ru/Calibrations/#load-cell-tare)

Cброс веса тензодатчиков. Вызывается при калибровке стола

<div align="center">

[![Top](https://github.com/ghzserg/zmod/wiki/images/Top.svg)](#Calibrations)

</div>

---

### PID_TUNE_BED

Эта документация устарела. [Актуальная версия доступна по ссылке](https://wiki.zmod.link/ru/Calibrations/#pid-tune-bed)

Калибровка PID стола
- TEMPERATURE - температура стола (80)

После калибровки вызывает `SAVE_CONFIG`, см также [NEW_SAVE_CONFIG](https://wiki.zmod.link/ru/Main/#new_save_config)

Если не хотите использовать автоматическое сохранение, используйте:
```
PID_CALIBRATE HEATER=heater_bed TARGET={temperature}
```

<div align="center">

[![Top](https://github.com/ghzserg/zmod/wiki/images/Top.svg)](#Calibrations)

</div>

---

### PID_TUNE_EXTRUDER

Эта документация устарела. [Актуальная версия доступна по ссылке](https://wiki.zmod.link/ru/Calibrations/#pid-tune-extruder)

Калибровка PID экструдера

- TEMPERATURE - температура экструдера (245)
- COOLER - скорость вентилятора 0-100 (100)

Калибровать PID надо на ту температуру, на которой печатаете и с тем уровнем обдува, который используете.

После калибровки вызывает `SAVE_CONFIG`, см также [NEW_SAVE_CONFIG](https://wiki.zmod.link/ru/Main/#new_save_config)

Если не хотите использовать автоматическое сохранение, используйте:
```
PID_CALIBRATE HEATER=extruder TARGET={temperature}
```

<div align="center">

[![Top](https://github.com/ghzserg/zmod/wiki/images/Top.svg)](#Calibrations)

</div>

---

### ZSHAPER

Эта документация устарела. [Актуальная версия доступна по ссылке](https://wiki.zmod.link/ru/Calibrations/#zshaper)

Калибровка шейперов. 

Изображения шейперов лежат на вкладке "Конфигурация" -> mod_data
- calibration_data_x.png
- calibration_data_y.png

Csv файлы находятся там же. 

Прочитайте про [fix_scv](https://wiki.zmod.link/ru/Global/#fix_scv)

[Программа для построения графиков](https://github.com/theycallmek/Klipper-Input-Shaping-Assistant/releases)

<div align="center">

[![Top](https://github.com/ghzserg/zmod/wiki/images/Top.svg)](#Calibrations)

</div>

---

### BELTS_SHAPER_CALIBRATION

Эта документация устарела. [Актуальная версия доступна по ссылке](https://wiki.zmod.link/ru/Calibrations/#belts-shaper-calibration)

Выполнение специального теста полуоси для анализа и сравнения профилей частот отдельных ремней на принтерах CoreXY

SPECTROGRAM - 0 - не строить спектрограмму, 1 - строить спектрограмму (1)

Требует 256 мегабайт оперативной памяти и включенный SWAP

<div align="center">

[![Top](https://github.com/ghzserg/zmod/wiki/images/Top.svg)](#Calibrations)

</div>

---

### KAMP

Эта документация устарела. [Актуальная версия доступна по ссылке](https://wiki.zmod.link/ru/Calibrations/#kamp)

Адаптивная калибровка стола с очисткой сопла
- EXTRUDER_TEMP - температура  экструдера (240)
- BED_TEMP - температура  стола (80)

Добавлять первой строчкой в Orca
```
KAMP EXTRUDER_TEMP=[nozzle_temperature_initial_layer] BED_TEMP=[bed_temperature_initial_layer_single]
```

Но лучше использовать [START_PRINT](https://wiki.zmod.link/ru/Main/#start_print) и [SAVE_ZMOD_DATA](https://wiki.zmod.link/ru/Global/#start_print) PRINT_LEVELING=1 USE_KAMP=1

Рекомендуется также поставить `SAVE_ZMOD_DATA CLEAR=LINE_PURGE`, что позволит использовать место для очистки, там где снята карта стола.

[Какие есть варианты снятия карты стола?](https://wiki.zmod.link/ru/FAQ/#какие-есть-варианты-снятия-карты-стола)

<div align="center">

[![Top](https://github.com/ghzserg/zmod/wiki/images/Top.svg)](#Calibrations)

</div>

---

### AUTO_FULL_BED_LEVEL

Эта документация устарела. [Актуальная версия доступна по ссылке](https://wiki.zmod.link/ru/Calibrations/#auto-full-bed-level)

Калибровка стола с очисткой сопла
- EXTRUDER_TEMP - температура  экструдера (230)
- BED_TEMP - температура  стола (80)
- PROFILE - для какого профиля (auto)

Добавлять первой строчкой в Orca
```
AUTO_FULL_BED_LEVEL EXTRUDER_TEMP=[nozzle_temperature_initial_layer] BED_TEMP=[bed_temperature_initial_layer_single]
M190 S[bed_temperature_initial_layer_single]
M104 S[nozzle_temperature_initial_layer]
```

Но лучше  использовать [START_PRINT](https://wiki.zmod.link/ru/Main/#start_print) и [SAVE_ZMOD_DATA](https://wiki.zmod.link/ru/Global/#start_print) PRINT_LEVELING=1

[Какие есть варианты снятия карты стола?](https://wiki.zmod.link/ru/FAQ/#какие-есть-варианты-снятия-карты-стола)

<div align="center">

[![Back](https://github.com/ghzserg/zmod/wiki/images/Back.svg)](https://wiki.zmod.link/ru/Main/_ru)
[![Top](https://github.com/ghzserg/zmod/wiki/images/Top.svg)](#Calibrations)
[![Forward](https://github.com/ghzserg/zmod/wiki/images/Forward.svg)](https://wiki.zmod.link/ru/Global/)

</div>

---

### LOAD_ZOFFSET_NATIVE

Эта документация устарела. [Актуальная версия доступна по ссылке](https://wiki.zmod.link/ru/Calibrations/#load-zoffset-native)

Перенести настройки z-offset с родного экрана в режим без экрана

[Как работает Z-Offset на вашем принтере](https://wiki.zmod.link/ru/Setup/#как-работает-z-offset-на-вашем-принтере)

<div align="center">

[![Back](https://github.com/ghzserg/zmod/wiki/images/Back.svg)](https://wiki.zmod.link/ru/Main/_ru)
[![Top](https://github.com/ghzserg/zmod/wiki/images/Top.svg)](#Calibrations)
[![Forward](https://github.com/ghzserg/zmod/wiki/images/Forward.svg)](https://wiki.zmod.link/ru/Global/)

</div>

---