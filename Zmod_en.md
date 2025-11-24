<h1 align="center">Zmod</h1>

*[Прочитать на русском языке](https://github.com/ghzserg/zmod/wiki/Zmod_ru)*

A macro is a small program written in Klipper/Gcode language.

It can be called from:
- A GCODE file
- The Fluidd/Mainsail console (press the English letter `C` in Fluidd)

> [!NOTE]
> *The value in parentheses is the default value*

[@zmod_help_bot](http://t.me/zmod_help_bot)

---

<table style="width: 100%; table-layout: fixed;" align="center">
<thead><tr>
  <th colspan="4"><p align="center"><strong>🔷 Zmod 🔷</strong></p></th>
</tr></thead>
<tbody>
 <tr>
  <td align="center"><a href="https://github.com/ghzserg/zmod/wiki/Zmod_en#camera_off">CAMERA_OFF</a></td>
  <td align="center"><a href="https://github.com/ghzserg/zmod/wiki/Zmod_en#camera_on">CAMERA_ON</a></td>
  <td align="center"><a href="https://github.com/ghzserg/zmod/wiki/Zmod_en#camera_restart">CAMERA_RESTART</a></td>
  <td align="center"><a href="https://github.com/ghzserg/zmod/wiki/Zmod_en#zflash">ZFLASH</a></td>
 </tr>
 <tr>
  <td align="center"><a href="https://github.com/ghzserg/zmod/wiki/Zmod_en#tar_config">TAR_CONFIG</a></td>
  <td align="center"><a href="https://github.com/ghzserg/zmod/wiki/Zmod_en#restore_tar_config">RESTORE_TAR_CONFIG</a></td>
  <td align="center"><a href="https://github.com/ghzserg/zmod/wiki/Zmod_en#start_zmod">START_ZMOD</a></td>
  <td align="center"><a href="https://github.com/ghzserg/zmod/wiki/Zmod_en#stop_zmod">STOP_ZMOD</a></td>
 </tr>
 <tr>
  <td align="center"><a href="https://github.com/ghzserg/zmod/wiki/Zmod_en#zssh_off">ZSSH_OFF</a></td>
  <td align="center"><a href="https://github.com/ghzserg/zmod/wiki/Zmod_en#zssh_on">ZSSH_ON</a></td>
  <td align="center"><a href="https://github.com/ghzserg/zmod/wiki/Zmod_en#zssh_reload">ZSSH_RELOAD</a></td>
  <td align="center"><a href="https://github.com/ghzserg/zmod/wiki/Zmod_en#zssh_restart">ZSSH_RESTART</a></td>
 </tr>
 <tr>
  <td align="center"><a href="https://github.com/ghzserg/zmod/wiki/Zmod_en#remove_zmod">REMOVE_ZMOD</a></td>
  <td align="center"><a href="https://github.com/ghzserg/zmod/wiki/Zmod_en#skip_zmod">SKIP_ZMOD</a></td>
  <td align="center"><a href="https://github.com/ghzserg/zmod/wiki/Zmod_en#zrestore">ZRESTORE</a></td>
 </tr>
</tbody>
</table>

### CAMERA_ON

Enable alternative camera implementation.
Parameters:
- `WIDTH` — image width (default: `640`)
- `HEIGHT` — image height (default: `480`)
- `FPS` — frames per second (default: `20`)
- `VIDEO` — video device (default: `video0`)
- `FS` — `1` = enable frame size limiter for unstable cameras, `0` = disable (default: `0`)

*Disable the camera on the printer's screen before calling this macro.*

To enable the camera, use ```CAMERA_ON VIDEO=video0``` or ```CAMERA_ON VIDEO=video3``` or ```CAMERA_ON VIDEO=video99```.

<img width="734" height="221" alt="{D2A001DD-7C89-4AB9-9CB9-741B7007B0B4}" src="https://github.com/user-attachments/assets/e8ddbbd3-ebbf-4b4e-86cc-2a62365a4a88" />

If the camera does not work, then look at the logs `mod_data/cam.log` and `mod_data/camera.log`

RAM usage for stock cameras:
- 640x480: 2.9 MiB
- 1280x720: 7.8 MiB
- 1920x1080: 18.1 MiB

*Many AliExpress/Ozon/Wildberries cameras always consume 18 MiB.*

> [!NOTE]
> - [What is an Alternative Camera?](https://github.com/ghzserg/zmod/wiki/FAQ_en#what-is-an-alternative-camera)
> - [I installed the printer, and ZMOD hid my camera! I saw her in Orca-FF, and now she's gone!](https://github.com/ghzserg/zmod/wiki/FAQ_en#i-installed-the-printer-but-zmod-hid-my-camera-in-orca-ff-i-could-see-it-but-now-its-gone)

<div align="center">

[![Top](https://github.com/ghzserg/zmod/wiki/images/Top.svg)](#zmod)

</div>

---
### CAMERA_OFF

Disable alternative camera implementation.
Parameters:
- `WIDTH` — image width (default: `640`)
- `HEIGHT` — image height (default: `480`)
- `FPS` — frames per second (default: `20`)
- `VIDEO` — video device (default: `video0`)

<div align="center">

[![Top](https://github.com/ghzserg/zmod/wiki/images/Top.svg)](#zmod)

</div>

---
### CAMERA_RESTART

Restart the alternative camera implementation.

<div align="center">

[![Top](https://github.com/ghzserg/zmod/wiki/images/Top.svg)](#zmod)

</div>

---
### REMOVE_ZMOD

Uninstall Zmod.
- `FULL`: `0` = keep `/opt/config/mod_data`, `1` = delete `/opt/config/mod_data` (default: `0`)

The `/opt/config/mod_data` directory stores configurations for `zmod`, `fluidd`, `moonraker`, and `mainsail`.
It is not deleted by default to prevent accidental data loss.

<div align="center">

[![Top](https://github.com/ghzserg/zmod/wiki/images/Top.svg)](#zmod)

</div>

---
### SKIP_ZMOD

Reboot into the original system without Zmod.
Disables Zmod, Moonraker, and Fluidd configurations.
Remaining active:
- Alternative camera
- SSH

<div align="center">

[![Top](https://github.com/ghzserg/zmod/wiki/images/Top.svg)](#zmod)

</div>

---
### TAR_CONFIG

Backup configuration files into an archive.
Download the archive via: **Configuration → mod_data → config.tar**

<div align="center">

[![Top](https://github.com/ghzserg/zmod/wiki/images/Top.svg)](#zmod)

</div>

---
### RESTORE_TAR_CONFIG

Restore configurations from the `config.tar` archive.
Upload the archive to: **Configuration → mod_data → config.tar**

<div align="center">

[![Top](https://github.com/ghzserg/zmod/wiki/images/Top.svg)](#zmod)

</div>

---
### ZFLASH

Update firmware via network using a USB drive.

1. Insert the USB drive into the printer and power it on.
2. If using without the native screen, ensure the USB is inserted **before** powering on.
3. This macro checks for the latest release, downloads it to the USB, verifies the MD5 hash, and installs it after reboot.

<div align="center">

[![Top](https://github.com/ghzserg/zmod/wiki/images/Top.svg)](#zmod)

</div>

---
### STOP_ZMOD

Unload Moonraker, Fluidd/Mainsail, and Telegram Bot from memory.

<div align="center">

[![Top](https://github.com/ghzserg/zmod/wiki/images/Top.svg)](#zmod)

</div>

---
### START_ZMOD

Reload Moonraker and Fluidd/Mainsail after using `STOP_ZMOD`.

<div align="center">

[![Top](https://github.com/ghzserg/zmod/wiki/images/Top.svg)](#zmod)

</div>

---
### ZSSH_ON

Enable SSH tunneling.
Parameters:
- `SSH_SERVER` — remote SSH server IP/hostname
- `SSH_PORT` — SSH port (default: `22`)
- `SSH_USER` — remote server username
- `VIDEO_PORT` — remote server port for video streaming (default: `8080`)
- `MOON_PORT` — remote server port for Moonraker (default: `7125`)
- `REMOTE_enN` — command to execute on the remote server (default: `"NONE"`).
  Example: Use `./ff5m.sh bot1` (located in `mod/telegram/`) to restart the Telegram bot.

**Setup script (if not installed via one-command):**
```bash
su - tbot  # Switch to the bot service user
wget --cache=off -q -O ff5m.sh https://raw.githubusercontent.com/ghzserg/zmod_ff5m/main/telegram/ff5m.sh
chmod +x ff5m.sh
```

**Example usage in Fluidd/Mainsail console:**
```
ZSSH_ON SSH_SERVER=remote.server.ru SSH_PORT=22 SSH_USER=tbot VIDEO_PORT=8080 MOON_PORT=7125 REMOTE_enN="./ff5m.sh bot1"
```

SSH starts 3 minutes after Klipper boots and automatically restarts at the beginning of prints (via `START_PRINT` macro).

[Telegram Bot details](https://github.com/ghzserg/zmod/wiki/Telegram_en)

<div align="center">

[![Top](https://github.com/ghzserg/zmod/wiki/images/Top.svg)](#zmod)

</div>

---
### ZSSH_OFF

Disable SSH client.

<div align="center">

[![Top](https://github.com/ghzserg/zmod/wiki/images/Top.svg)](#zmod)

</div>

---
### ZSSH_RESTART

Restart the SSH client.

<div align="center">

[![Top](https://github.com/ghzserg/zmod/wiki/images/Top.svg)](#zmod)

</div>

---
### ZSSH_RELOAD

Reload SSH client if not running.
This macro is triggered at the start of prints (via `START_PRINT`).

<div align="center">

[![Top](https://github.com/ghzserg/zmod/wiki/images/Top.svg)](#zmod)

</div>

---
### ZRESTORE

Resume printing after power loss or printer errors.

**Requirements:**
- Native screen must be disabled (native recovery conflicts with ZRESTORE).
- Printed filename **must not start with a number**.

---
<div align="center">

[![Back](https://github.com/ghzserg/zmod/wiki/images/Back.svg)](https://github.com/ghzserg/zmod/wiki/System_en)
[![Top](https://github.com/ghzserg/zmod/wiki/images/Top.svg)](#zmod)
[![Forward](https://github.com/ghzserg/zmod/wiki/images/Forward.svg)](https://github.com/ghzserg/zmod/wiki/Filament_en)

</div>

