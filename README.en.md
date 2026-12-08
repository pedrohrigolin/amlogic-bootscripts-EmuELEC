# Amlogic Boot Scripts for EmuELEC (`android-friendly`)

**Language / Idioma:** [🟢 English](README.en.md) | [Português](README.md)

## Table of Contents
- [Overview](#overview)
- [Setup](#setup)
- [Supported Devices](#supported-devices)
- [Troubleshooting — Running `aml_autoscript` Manually](#troubleshooting--running-aml_autoscript-manually)
- [How It Works Internally](#how-it-works-internally)

---

## Overview

This project is a **fusion of the [amlogic-bootscripts-Armbian (`android-friendly`)](https://github.com/pedrohrigolin/amlogic-bootscripts-Armbian/tree/android-friendly) scripts with EmuELEC's boot script**. It boots EmuELEC from a USB drive using the box's factory u-boot, keeps mainline Linux booting via autoscripts, and **preserves Android boot on eMMC**. It should also work with CoreELEC derivatives, but it has **only been tested on EmuELEC**.

The code is derived from devmfc's work, the changes from `amlogic-bootscripts-Armbian`, and EmuELEC's original code.

**Why it exists**

EmuELEC's original boot script starts with `defenv`, which resets all u-boot variables to factory defaults. That wipes `start_autoscript`, `start_mmc_autoscript`, `start_usb_autoscript`, and `start_emmc_autoscript`, exactly the variables a mainline Linux (such as Armbian) relies on to be found by the bootloader.

The result: **even without installing EmuELEC, just booting from the USB drive to try it out**, the box loses the ability to start mainline Linux via autoscripts.

The scripts in this project are a customization of EmuELEC's bootscript that recreates those variables after `defenv` and preserves the vendor's original `bootcmd` in `bootcmd_orig`. That way EmuELEC boots normally, mainline keeps working, and Android still boots from eMMC.

**Differences from the Armbian project (`android-friendly`)**

| | Armbian (`android-friendly`) | EmuELEC (`android-friendly`) |
|---|---|---|
| System that boots | Armbian (mainline) | EmuELEC |
| Environment reset (`defenv`) | Not run | Runs `defenv` + `env default -a` (EmuELEC standard) and saves factory `bootcmd` into `bootcmd_orig` |
| How it works | Writes the boot route and boots Armbian | Runs **only once**; the three scripts are **aliases** (see [How It Works Internally](#how-it-works-internally)) |

> **Prerequisite:** the vendor u-boot must be running on eMMC. If your box was reflashed with a different bootloader, restore the stock Android image using the [Amlogic USB Burning Tool](https://androidmtk.com/download-amlogic-usb-burning-tool) before continuing.

> **`android-friendly` branch:** this version is designed to **keep Android support**, leaving it able to boot normally from eMMC. The script still runs EmuELEC's standard reset (`defenv` and `env default -a`), but does not remove Android variables, saves the factory `bootcmd` into `bootcmd_orig`, and **does not include custom bootlogo support**.
>
> 💡 **Using only EmuELEC and/or mainline Linux on the box?** It is strongly recommended to use the [`main`](https://github.com/pedrohrigolin/amlogic-bootscripts-EmuELEC/tree/main) branch, built for non-Android use (clean U-Boot environment, custom bootlogo support, and HDMI/CVBS display options).

---

## Setup

### Step 1 — Download the EmuELEC image

Download the EmuELEC image for your box from the [releases page](https://github.com/EmuELEC/EmuELEC/releases). The scripts were tested on version 4.8, but most likely work on any version.

---

### Step 2 — Prepare the installation media

Flash the image to the USB drive using **[balenaEtcher](https://etcher.balena.io/)** — the simplest option — or via command line:

```bash
sudo dd if=EmuELEC_*.img of=/dev/sdX bs=4M status=progress conv=fsync
```

> ⚠️ Replace `/dev/sdX` with your USB drive. Use `lsblk` or `fdisk -l` to confirm the correct device. With `dd`, writing to the wrong device will erase its data without any confirmation prompt.

Mount the `EMUELEC` partition of the USB drive (FAT32, usually the first one) and copy the three scripts, overwriting the existing files:

- **[aml_autoscript](https://github.com/pedrohrigolin/amlogic-bootscripts-EmuELEC/blob/android-friendly/aml_autoscript)**
- **[s905_autoscript](https://github.com/pedrohrigolin/amlogic-bootscripts-EmuELEC/blob/android-friendly/s905_autoscript)**
- **[emmc_autoscript](https://github.com/pedrohrigolin/amlogic-bootscripts-EmuELEC/blob/android-friendly/emmc_autoscript)**

> The three files are **identical**, just with different names. You need to copy all three: each name covers a different situation in the box's u-boot (see [How It Works Internally](#how-it-works-internally)).

```bash
git clone -b android-friendly https://github.com/pedrohrigolin/amlogic-bootscripts-EmuELEC.git

# Adjust /dev/sdX1 as needed (use lsblk to find the EMUELEC partition)
sudo mount /dev/sdX1 /mnt/emuelec

sudo cp amlogic-bootscripts-EmuELEC/aml_autoscript /mnt/emuelec/
sudo cp amlogic-bootscripts-EmuELEC/s905_autoscript /mnt/emuelec/
sudo cp amlogic-bootscripts-EmuELEC/emmc_autoscript /mnt/emuelec/

sudo umount /mnt/emuelec
```

> **Preparing multiple USB drives or distributing your own images?** You can modify the `.img` file directly before flashing, using `losetup`:
>
> ```bash
> sudo losetup -fP EmuELEC_*.img
> lsblk | grep loop          # identify the FAT32 partition (usually loop0p1)
> sudo mkdir -p /mnt/emuelec
> sudo mount /dev/loop0p1 /mnt/emuelec
> ```
>
> Copy the three scripts normally to `/mnt/emuelec/` and, only at the end, unmount and flash:
>
> ```bash
> sudo umount /mnt/emuelec
> sudo losetup -d /dev/loop0
> sudo dd if=EmuELEC_*.img of=/dev/sdX bs=4M status=progress conv=fsync
> ```

---

### Step 3 — Boot from USB

1. Power off the box.
2. Insert the USB drive.
3. Power on the box. Depending on the u-boot it has today, the script is found in a different way:
   - **Box with factory u-boot:** press and **hold** the reset button, power on the box and keep holding for approximately **7 seconds**. This runs `aml_autoscript`.
   - **Box that already has mainline Linux with autoscripts:** no reset needed. The u-boot already looks for `s905_autoscript` (on USB or SD) and `emmc_autoscript` (on eMMC), and the script runs on its own.
4. The script saves the variables (`saveenv`) and boots EmuELEC right away.

> If the box does not boot EmuELEC automatically, try again holding the reset button: some firmwares require it to boot from USB. If reset has no effect, see [Troubleshooting](#troubleshooting--running-aml_autoscript-manually).

---

### Step 4 — Later boots

The script **runs only once**: EmuELEC does not use autoscripts to boot. Once the variables are saved, the `bootcmd` stored in u-boot follows this order automatically, without needing the reset button:

- **With the EmuELEC USB drive connected:** the box boots EmuELEC.
- **Without the EmuELEC drive:** the box tries EmuELEC on SD and eMMC; if none is found, it moves on to `start_autoscript`, which looks for a mainline Linux (such as Armbian) on SD, USB, and eMMC; if no mainline system is found either, it runs `bootcmd_orig` and **boots Android normally from eMMC**.
- **Using "Reboot to NAND" in EmuELEC (`bootfromnand = 1`):** skips EmuELEC and `start_autoscript`, going straight to Android (`bootcmd_orig`).

---

## Supported Devices

**✅ Tested & Working:**
- S905X4 (HTV H8), S905X3, with EmuELEC 4.8

**❓ Untested:**
- Other Amlogic SoCs, other EmuELEC versions (likely compatible), and CoreELEC derivatives

**Systems preserved:** Android on eMMC and mainline Linux (Armbian or any version with compatible bootscripts).

All files and source files are available on [Github](https://github.com/pedrohrigolin/amlogic-bootscripts-EmuELEC/tree/android-friendly).

---

## Troubleshooting — Running `aml_autoscript` Manually

> ⚠️ **This section is for when holding the reset button does not run `aml_autoscript`.** If the main method worked, you do not need this.
>
> You no longer need to type U-Boot variables by hand: `aml_autoscript` already does all the configuration. The only thing left is running it manually by interrupting U-Boot over the serial console.

### Prerequisites

- **Serial TTL adapter (3.3V UART):** ⚠️ **Use 3.3V only. 5V will damage the device.** Requires soldering TX/RX/GND pads on the board.
- **Serial terminal software:** PuTTY, Minicom, or picocom.
- **A USB drive formatted as FAT32** with the `aml_autoscript` file in its root.

### 🔒 Back Up eMMC Before Anything Else

Even though this branch preserves Android variables and boot, if you want to play it safe before modifying the box, back up the eMMC first (from an ARM Linux system running from the USB drive):

```bash
# Compressed backup (a 16GB backup becomes 2-4GB)
sudo dd if=/dev/mmcblkX bs=1M status=progress | gzip -c > backup_emmc_full.img.gz

# To restore:
# gunzip -c backup_emmc_full.img.gz | sudo dd of=/dev/mmcblkX bs=1M status=progress
```

### Step 1 — Connect the serial cable

Solder TX, RX, and GND to the device's UART pads and connect to your PC.

### Step 2 — Open the serial console

```bash
ls -la /dev/ttyUSB*

picocom -b 115200 /dev/ttyUSB0
# or:
minicom -D /dev/ttyUSB0 -b 115200
```

> 💡 As a more convenient alternative on Linux, you can also use [picocom-launcher](https://github.com/pedrohrigolin/picocom-launcher), a wrapper for `picocom`.

### Step 3 — Interrupt U-Boot

With the USB drive connected, power on the device and quickly press `Ctrl+C` or `Enter` to interrupt U-Boot before it boots.

### Step 4 — Run `aml_autoscript`

In the U-Boot console, run:

```bash
usb start
fatload usb 0 $loadaddr aml_autoscript
autoscr $loadaddr
```

> ⚠️ **Keep only 1 USB drive connected** during this procedure. The command above reads the first USB device (`0`).

The script writes the variables, runs `saveenv`, and then tries to boot EmuELEC (and then `start_autoscript`). From then on, you will no longer need the serial console or the reset button — and without bootable USB or SD media, the box will automatically boot Android via `bootcmd_orig`.

---

## How It Works Internally

For those who want to understand what happens under the hood.

### The three files are aliases

In the original concept of autoscripts, as in the Armbian project, these three files are **not** the same: `aml_autoscript` installs the new boot route once, `s905_autoscript` loads the system from USB or SD, and `emmc_autoscript` loads the one on eMMC.

**With EmuELEC that changes**, because it does not use autoscripts to boot the system. So `aml_autoscript`, `s905_autoscript`, and `emmc_autoscript` are here **the same file**, just with different names: they are aliases. Each name exists only so the script gets found, since a different u-boot looks for a different name:

- **`aml_autoscript`** — loaded by the factory u-boot when you hold the reset button while powering on the box.
- **`s905_autoscript`** — searched for on USB and SD by a u-boot that has already been customized to boot mainline with autoscripts.
- **`emmc_autoscript`** — searched for on eMMC by that same kind of u-boot.

This way the script runs regardless of the u-boot the box has today. Since the script runs only once and saves the variables, after that `bootcmd` loads EmuELEC before any autoscript. Since they are copies, **every change must be made to all three**.

### What the script does

Runs **only once**. Since the variables are written with `saveenv`, the result persists across later boots. On this branch (`android-friendly`), it keeps the Android variables intact and, in order:

1. **Restores the factory environment** (`defenv`, `env default -a`, and `saveenv`), starting from a clean base (keeping all original Android variables, including the factory `bootcmd`). This is the step that, in EmuELEC's original script, wiped the mainline variables.
2. **Defines the EmuELEC variables**: `cfgloadsd`, `cfgloadusb`, and `cfgloademmc` look for the `cfgload` file on SD, USB, and the eMMC partitions; `bootfromsd`, `bootfromusb`, and `bootfromemmc` load `kernel.img` and `dtb.img` (falling back to the box's own dtb via `store dtb read`) and start with `bootm`.
3. **Recreates the mainline Linux boot route** (`start_autoscript`): SD card → USB → eMMC, looking for Armbian's `s905_autoscript` and `emmc_autoscript`. **This is the fix** that stops EmuELEC from leaving the box unable to boot mainline.
4. **Preserves the vendor's original `bootcmd` in `bootcmd_orig`** and sets the new `bootcmd`: tries EmuELEC (SD → USB → eMMC), then `start_autoscript` (mainline Linux), and if none boots, runs `run bootcmd_orig` (Android). When `bootfromnand = 1`, it resets the flag and goes straight to `bootcmd_orig`.
5. **Sets `bootdelay 1` and `upgrade_step 2`**, saves everything with `saveenv`, and starts booting right away (`bootfromsd`, `bootfromusb`, `bootfromemmc`, `start_autoscript`).

This version does not include custom bootlogo support. To recompile after editing `aml_autoscript.command` (remembering to generate all three aliases):

```bash
sudo apt install u-boot-tools   # provides mkimage (Debian/Ubuntu)
mkimage -C none -A arm -T script -d aml_autoscript.command aml_autoscript
mkimage -C none -A arm -T script -d s905_autoscript.command s905_autoscript
mkimage -C none -A arm -T script -d emmc_autoscript.command emmc_autoscript
```

---

## License

Copyright (C) 2026 Pedro Rigolin

Distributed under the **GNU General Public License v2.0 (GPL-2.0)**. See the [LICENSE](LICENSE) file for details.

---

Feito com 🐧 no IFSP Salto · Tecnologia a serviço da educação pública
