# Recommendations  
- [Recommendations to Improve Printer Stability](#recommendations-to-improve-printer-stability)  
  - [Install the Latest Stock Firmware and ZMOD Updates](#install-the-latest-stock-firmware-and-zmod-updates)  
  - [Replace Spiral/Auto Z-Hop](#replace-spiralauto-z-hop)  
  - [Disable "Arc Move" Approximation](#disable-arc-move-approximation)  
  - [Disable the Built-in Camera on the Printer Screen](#disable-the-built-in-camera-on-the-printer-screen)  
  - [Disable Chinese Cloud Services](#disable-chinese-cloud-services)  
  - [Avoid Using Russian Characters in Filenames](#avoid-using-russian-characters-in-filenames)  
  - [Enable [MD5] Checksum Control](#enable-md5-checksum-control)  
  - [Send Files via "Octo/Klipper" for Printing](#send-files-via-octoklipper-for-printing)  
  - [Enable Fix for E0017 Error](#enable-fix-for-e0017-error)  
  - [Enable Fix for E0011 Error](#enable-fix-for-e0011-error)  
  - [Verify Stock OS File Integrity](#verify-stock-os-file-integrity)  
  - [Enable Nozzle Collision Detection](#enable-nozzle-collision-detection)  

---

## Recommendations to Improve Printer Stability  

These recommendations apply to both stock firmware and ZMOD.  

---

### Install the Latest Stock Firmware and ZMOD Updates  

Only the latest version of ZMOD is actively supported.  

The developer lacks resources to maintain older versions, so [install the latest stock firmware and ZMOD updates](https://github.com/ghzserg/zmod/wiki/Setup_en).  

---

### Replace Spiral/Auto Z-Hop  

The printer does not support this feature.  

**In Orca:**  
`Printer Profile` -> `Extruder 1` -> `Z Hop Type` -> Set to `Normal` or `Slanted`.  

---

### Disable "Arc Move" Approximation  

While the printer supports arc moves, they reduce print quality and may cause errors.  

**In Orca:**  
`Process Profile` -> `Quality` -> `Precision` -> Uncheck `Arc Move Approximation`.  

---

### Disable the Built-in Camera on the Printer Screen  

The built-in camera consumes excessive memory and offers poor image quality. Use an alternative camera instead.  

**On the printer screen:**  
`Settings` -> `Camera Tab` -> Disable `Camera` and `Video` toggles.  

Then, run the [ZCAMERA_ON](https://github.com/ghzserg/zmod/wiki/Macros_en#camera_on) macro.  

- [What is an alternative camera?](https://github.com/ghzserg/zmod/wiki/FAQ_en#%D1%87%D1%82%D0%BE-%D1%82%D0%B0%D0%BA%D0%BE%D0%B5-%D0%B0%D0%BB%D1%8C%D1%82%D0%B5%D1%80%D0%BD%D0%B0%D1%82%D0%B8%D0%B2%D0%BD%D0%B0%D1%8F-%D0%BA%D0%B0%D0%BC%D0%B5%D1%80%D0%B0)  
- [I installed ZMOD, and my camera disappeared! It worked in Orca-FF!](https://github.com/ghzserg/zmod/wiki/FAQ_en#%D1%8F-%D1%83%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%B8%D0%BB-%D0%BF%D1%80%D0%B8%D0%BD%D1%82%D0%B5%D1%80-%D0%B0-zmod-%D1%81%D0%BF%D1%80%D1%8F%D1%82%D0%B0%D0%BB-%D0%BC%D0%BE%D1%8E-%D0%BA%D0%B0%D0%BC%D0%B5%D1%80%D1%83-%D0%B2-orca-ff-%D1%8F-%D0%B5%D0%B5-%D0%B2%D0%B8%D0%B4%D0%B5%D0%BB-%D0%B0-%D1%82%D0%B5%D0%BF%D0%B5%D1%80%D1%8C-%D0%BE%D0%BD%D0%B0-%D0%BF%D1%80%D0%BE%D0%BF%D0%B0%D0%BB%D0%B0)  

---

### Disable Chinese Cloud Services  

These services are unstable and may disconnect intermittently. Reconnection attempts can overload the printer with queued requests, causing errors.  

Disabling them also enables faster dialog closure after printing and native bed leveling via the screen.  

**On the printer screen:**  
1. `Settings` -> `WiFi Tab` -> `Network Mode` -> Enable `Local Network Only`.  
2. `Settings` -> `Cloud Tab` -> Disable `FlashCloud` and `Polar3d`.  

Instead, use the [Telegram Bot](https://github.com/ghzserg/zmod/wiki/Macros_en).  

[More about Chinese cloud services](https://github.com/ghzserg/zmod/wiki/Macros_en#china_cloud).  

---

### Avoid Using Russian Characters in Filenames  

If you use object exclusion and filenames contain non-English characters, the printer may fail to resume prints correctly. Rename files using English characters.  

**Filenames should not start with numbers**, as this breaks print recovery.  

---

### Enable [MD5] Checksum Control  

1. Add [CHECK_MD5](https://github.com/ghzserg/zmod/wiki/Macros_en#check_md5) to your workflow.  
2. Modify post-processing scripts to include [addMD5.bat](https://github.com/ghzserg/zmod_ff5m/blob/1.4/addMD5.bat) (Windows) or [addMD5.sh](https://github.com/ghzserg/zmod_ff5m/blob/1.4/addMD5.sh) (Linux).  

**In Orca:**  
`Process Profile` -> `Advanced` -> `Post-Processing Scripts` -> Add:  
```  
C:\path\to\addMD5.bat;  
```  

[Details](https://github.com/ghzserg/zmod/wiki/Macros_en#check_md5)  

*hamster*  

---

### Send Files via "Octo/Klipper" for Printing  

The native FF protocol occasionally transfers corrupted files and lacks metadata support for the Telegram bot.  

**In Orca:**  
1. Click the WiFi icon next to the printer.  
2. Set:  
   - **Protocol**: `Octo/Klipper`  
   - **Hostname**: `Printer_IP:7125`  
   - **Host URL**: `Printer_IP`  

---

### Enable Fix for E0017 Error  

[E0017 Fix](https://github.com/ghzserg/zmod/wiki/Macros_en#fix_e0017)  

Enabled by default.  

---

### Enable Fix for E0011 Error  

Resolves `E0011` and `Communication timeout during homing` errors.  

[E0011 Fix](https://github.com/ghzserg/zmod/wiki/Macros_en#fix_e0011)  

**Experimental feature** — disabled by default.  

---

### Verify Stock OS File Integrity  

Improper printer shutdowns can corrupt the filesystem, leading to minor or major bugs.  

The [CHECK_SYSTEM](https://github.com/ghzserg/zmod/wiki/Macros_en#check_system) macro checks file MD5 hashes and repairs symbolic links if needed.  

---

### Enable Nozzle Collision Detection  

Disabled by default. Enable using the [NOZZLE_CONTROL](https://github.com/ghzserg/zmod/wiki/Macros_en#nozzle_control) macro:  

```  
NOZZLE_CONTROL WEIGHT=0  
```  

This halts Klipper if the nozzle scratches the bed or a part detaches. **Highly recommended for users employing nozzle pre-cleaning routines.**  

