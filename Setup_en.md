# Setup

[На русском](https://github.com/ghzserg/zmod/wiki/Setup)

- [Restoring Printer to Factory Settings (Required for Mod Installation)](#restoring-printer-to-factory-settings-required-for-mod-installation)
- [Installing the Mod](#installing-the-mod)
- [Updating the Mod](#updating-the-mod)
- [Removing or Temporarily Disabling the Mod](#removing-or-temporarily-disabling-the-mod)
- [Updating Stock Firmware](#updating-stock-firmware)
- [Using a Stable Release Branch](#using-a-stable-release-branch)
- [Boot Recovery](#boot-recovery)

[@zmod_help_bot](http://t.me/zmod_help_bot)

---

## Restoring Printer to Factory Settings (Required for Mod Installation)

0. [Uninstall KlipperMod](https://github.com/xblax/flashforge_ad5m_klipper_mod/blob/master/docs/UNINSTALL.md) if previously installed.
1. Reset the printer to default settings.
2. Format a USB drive to FAT/FAT16/FAT32.
3. Copy the appropriate file from the [Native firmware](https://github.com/ghzserg/zmod/releases/tag/R) to the USB root directory:
   - [Adventurer5M-3.1.9-2.2.3-20250807-Factory.tgz](https://github.com/ghzserg/zmod/releases/download/R/Adventurer5M-3.1.9-2.2.3-20250807-Factory.tgz) for FF5M
   - [Adventurer5MPro-3.1.3-2.2.3-20250107-Factory.tgz](https://github.com/ghzserg/zmod/releases/download/R/Adventurer5MPro-3.1.3-2.2.3-20250107-Factory.tgz) for FF5m**Pro** версии 
   - [AD5X-1.1.6-1.1.0-3.0.6-20250722.tgz](https://github.com/ghzserg/zmod/releases/download/R/AD5X-1.1.6-1.1.0-3.0.6-20250722.tgz) for AD5X
4. Power off the printer.
5. Insert the usb drive into printer usb port.
6. Power on the printer.
7. Wait for the stock firmware installation to complete.
8. Configure Wi-Fi or Lan *new beaver*
9. Install the latest printer updates.

---

## Installing the Mod

1. **[Restore the printer to factory settings](https://github.com/ghzserg/zmod/wiki/Setup_en#restoring-printer-to-factory-settings-required-for-mod-installation).**  [AD5X Warning](https://github.com/ghzserg/zmod/wiki/Setup_en#ad5x-warning)
2. Format a USB drive to FAT/FAT16/FAT32.
3. Copy the [mod file](https://github.com/ghzserg/zmod/releases/) to the USB root directory:
   - For FF5M: Adventurer5M-**zmod**-*.tgz
   - For FF5M Pro: Adventurer5MPro-**zmod**-\*.tgz
   - For [AD5X](https://github.com/ghzserg/zmod/wiki/AD5X_en): AD5X-**zmod**-*.tgz
4. Power off the printer.
5. Insert the USB drive.
6. Power on the printer.
7. Wait for the mod installation to complete.

   <img width="800" height="480" alt="install" src="https://github.com/user-attachments/assets/9d6b9ad7-e9ec-4bc2-bd8f-54c945b5add5" />
   
   <img width="800" height="480" alt="screenshot" src="https://github.com/user-attachments/assets/19d66329-72f9-4e92-aba6-35b7820ce9a0" />
8. Remove the USB drive.
9. Power the printer.
10. **Open the printer's IP address in the browser**
    <img width="800" height="480" alt="main" src="https://github.com/user-attachments/assets/a0466fa8-03e8-458d-8cc5-c1efb8f565ac" />
    <img width="800" height="480" alt="ip" src="https://github.com/user-attachments/assets/1d7dd5fa-86f4-4b1a-bd42-364619b20229" />
11. Go to Fluidd/Mainsail → Settings → Software Update. Click Check Updates and install the latest ZMOD updates.
    <img width="1239" height="535" alt="image" src="https://github.com/user-attachments/assets/b42c4ce9-1c0a-45c0-a20c-36919a27d648" />
12. Translate the mod into your language. In the console, type ```LANG LANG=es``` 
    <img width="881" height="502" alt="image" src="https://github.com/user-attachments/assets/cf3f797d-80e0-4864-85b4-cd28886590f4" />
13. Activate [plugin with recommendations](https://github.com/ghzserg/recommend/blob/main/Readme.md) ```ENABLE_PLUGIN name=recommend``` 
    <img width="864" height="87" alt="image" src="https://github.com/user-attachments/assets/ca96c67f-cc58-4655-8fdf-9554d1a489a3" />
12. [Send Files via "Octo/Klipper" for Printing](https://github.com/ghzserg/zmod/wiki/Recomendations_en#send-files-via-octoklipper-for-printing)
    <img width="673" height="467" alt="image" src="https://github.com/user-attachments/assets/70d5da64-0604-44e5-9102-887b758b5cf0" />
    <img width="473" height="395" alt="image" src="https://github.com/user-attachments/assets/ca4c5330-dc88-4372-a3c8-51527ae76146" />
13. The entire start code should be replaced with this:
    ```
    START_PRINT EXTRUDER_TEMP=[nozzle_temperature_initial_layer] BED_TEMP=[bed_temperature_initial_layer_single]
    M190 S[bed_temperature_initial_layer_single]
    M104 S[nozzle_temperature_initial_layer]
    SET_PRINT_STATS_INFO TOTAL_LAYER=[total_layer_count]
    ```
    
    The end code should be this:
    ```END_PRINT```
    
    <img width="612" height="443" alt="image" src="https://github.com/user-attachments/assets/0dfd8840-c183-4d33-92aa-46f882b8c32c" /> 
    
    Code for changing the layer to this one: 
    ```SET_PRINT_STATS_INFO CURRENT_LAYER={layer_num + 1}``` 
    
    <img width="449" height="153" alt="image" src="https://github.com/user-attachments/assets/705fb49e-2c6b-451b-9b99-9d8d1f0e80f8" />
14. [Enable MD5 verification](https://github.com/ghzserg/zmod/wiki/Recomendations_en#enable-md5-checksum-control)

    <img width="307" height="131" alt="image" src="https://github.com/user-attachments/assets/c90c096e-ff42-4479-b094-9d57261e7f36" />
15. [Read the recommendations](https://github.com/ghzserg/zmod/wiki/Recomendations_en)
16. [Read the FAQ](https://github.com/ghzserg/zmod/wiki/FAQ_en)

### AD5X Warning

[@Khamai](https://t.me/Khamai)

After installing the Native Firmware, the print head may not be correctly positioned against the filament receiver (the receiver shutter may not be fully closed, filament may be pushed onto the table, etc.).
If you encounter this issue, you need to calibrate the print head position using the following algorithm:
1. Download the [Set.XY.Offset.zip](https://github.com/ghzserg/zmod/releases/download/R/Set.XY.Offset.zip) archive and unzip it to the root of a flash drive.
2. Insert the flash drive into the turned-off printer and turn it on.
3. The calibration interface will appear on the printer screen. Press Reset.
4. Use the control arrows to position the print head against the receiver so that the print head presses the shutter lever firmly, the nozzle is behind the movable shutter, and the shutter itself is flush with the front surface of the receiver.
5. Press the Set button to confirm the calibration result.
6. Remove the flash drive and reboot the printer.

---

## Updating the Mod

If the mod displays `Обновите ZMOD с флешки` ("Update ZMOD via USB"), you must update via USB, even if recently updated.

**Updating via USB preserves all data.**

**Simplest method:** Use the [ZFLASH](https://github.com/ghzserg/zmod/wiki/Zmod_en#zflash) macro. Insert the USB drive, reboot the printer, and run `ZFLASH`. The macro will:
- Check for the latest version.
- Download the latest release for your printer model.
- Verify checksums.
- Reboot the printer.
- Automatically install the update (keep the USB drive inserted for future updates).

After installation:
1. Go to Fluidd/Mainsail → `Settings` → `Software Update`.
2. Click `Check Updates` and install the latest ZMOD updates.
<img width="1239" height="535" alt="image" src="https://github.com/user-attachments/assets/b42c4ce9-1c0a-45c0-a20c-36919a27d648" />


**Version Compatibility:**
- The OS version (under `System` → `Distribution`) must match the first two digits of the ZMOD version (`Settings` → `Updates` → `ffm5/zmod`).
- **Mismatched versions cause instability.**

**Update Rules:**
- **USB required** if the first or second version digit changes (e.g., 1.2.x → 1.3.x).
- **Online update** suffices for third/fourth digit changes (e.g., 1.2.6 → 1.2.7).

**Manual USB Update:**
1. Format a USB drive to FAT/FAT16/FAT32.
2. Copy the [mod file](https://github.com/ghzserg/zmod/releases/) to the USB root.
3. Power off the printer.
4. Insert the USB drive.
5. Power on the printer.
6. Wait for the reboot and installation.
7. Remove the USB drive.
8. Power cycle the printer.

---

## Removing or Temporarily Disabling the Mod

- **[SKIP_ZMOD](https://github.com/ghzserg/zmod/wiki/Zmod_en#skip_zmod)**: Reboots without starting Moonraker/Fluidd.
- **[REMOVE_ZMOD](https://github.com/ghzserg/zmod/wiki/Zmod_en#remove_zmod)**: Fully uninstalls the mod.

**Recommended method:** Use the `REMOVE_ZMOD` macro. Use USB removal only if macros are unavailable.

Important! If you're using Klipper 13, you need to calibrate ```UPDATE_MCU```. This will prevent the MCU and Klipper from being different versions.

**USB Removal:**
1. Format a USB drive to FAT/FAT16/FAT32.
2. Copy [flashforge_init.sh](https://github.com/ghzserg/zmod/blob/main/Native_firmware/rem_zmod/flashforge_init.sh) to the USB root.
3. Power off the printer.
4. Insert the USB drive.
5. Power on the printer.
6. Wait for three reboots.
7. Remove the USB drive.

---

## Updating Stock Firmware

If you have the latest ZMOD version:
1. Update the stock firmware normally.
2. Reboot the printer.

If ZMOD is outdated:
1. Update ZMOD via USB first.
2. Install online updates via Fluidd.
3. Update the stock firmware.

Attention! If you're using Klipper 13, you must run ```UPDATE_MCU``` before updating the stock firmware. This will prevent situations where the MCU and Klipper are different versions.

[AD5X](https://github.com/ghzserg/zmod/wiki/AD5X_en) requires [zMod activation](https://github.com/ghzserg/zmod/releases/tag/R) via `AD5X-ENABLE-zmod.tgz` from flash drive, after stock update.

---

## Using a Stable Release Branch

To switch to a stable branch:
1. Add to `mod_data/user.moonraker.conf`:
   ```
   [update_manager zmod]
   channel: stable
   ```
2. Stable updates are released weekly.
3. For bug reports or new features, switch back to the latest release by removing the above lines.

---

## Support Mod Development

BTC `17wXTd9BqYp1K3zCLTxVyGLEXUDjf7XNLL`

---

## Boot Recovery

*Guide by [@darksimpson](https://t.me/darksimpson), [Alexander](https://github.com/DrA1ex), [@Ikaros413](https://t.me/Ikaros413), [@SoloMen88](https://t.me/SoloMen88)*

**Symptoms:** Printer freezes on boot screen and is unreachable via LAN.

[[/images/ff.jpg]]

**Steps:**
1. **Unplug the printer.**
2. Prepare a **3.3V UART/USB converter** (ensure jumper is set to 3.3V).

[[/images/ch340.jpg]]

3. Open the printer’s rear panel.
4. Connect to the UART pins (RX, TX, GND — **do NOT connect 3.3V**).

[[/images/connect.jpg]]

**WARNING:** 5V input will damage the motherboard!

5. Connect the converter crosswise:
   - Converter RX → Printer TX
   - Converter TX → Printer RX
   - Converter GND → Printer GND

[[/images/connect_photo.jpg]]

6. Identify the new COM port in your OS.

[[/images/port.jpg]]

7. Open PuTTY:
   - **Connection type**: Serial
   - **Speed**: 115200
   - **COM port**: (e.g., COM6)

8. Power on the printer.
9. When `Hit any key to stop autoboot` appears, press **Enter**.

10. In U-Boot, run:
    ```
    setenv init /bin/sh
    boot
    ```

11. After Linux boots, remount the filesystem as writable:
    ```
    mount -t proc proc /proc
    mount -o remount,rw /
    ```

12. Fix corrupted files (e.g., delete faulty scripts):
    ```
    rm -f /etc/init.d/S01bad_script
    rm -f /opt/config/mod/.shell/S98camera
    ```

13. Save changes and reboot:
    ```
    sync
    reboot
    ```

