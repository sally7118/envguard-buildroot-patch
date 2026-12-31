# EnvGuard – Buildroot patch

**Patch file: [envguard-rpi-buildroot-2026.08.patch](envguard-rpi-buildroot-2026.08.patch)**

This repository holds the Buildroot changes of the EnvGuard final project as one patch.
The project itself (source code, external tree, documentation, test results):
**https://github.com/sally7118/Envguard-final-project-**

## Source of the patch
* Made against the Buildroot tree given in the course: **`rpi-buildroot-2026.08` (Buildroot 2026.08)**.
  The patch is relative to the root of that tree (`patch -p1`).
* Generated from the project's external tree (`buildroot/external/` in the project repository) by
  `buildroot/make-patch.sh` – the same files, moved to in-tree paths.

## What the patch adds
| Path in the Buildroot tree | What it is |
|---|---|
| `package/envguard/` (+ one line in `package/Config.in`) | The `envguard` package: builds `envmond` from the project source, depends on `libgpiod2` |
| `configs/envguard_rpi5_defconfig` | Final configuration: `raspberrypi5_defconfig` + internal toolchain GCC 14 / glibc / headers 6.12, libgpiod2, rsyslog, logrotate, chrony, monit, dropbear, i2c-tools, DTB overlays |
| `board/envguard/config_5.txt`, `cmdline_5.txt` | Pi firmware: I2C on, UART console on pins 8/10 (`enable_rp1_uart=1`), `console=ttyAMA0,115200` |
| `board/envguard/linux.fragment`, `busybox.fragment` | Kernel: i2c-dev + RP1 I2C built in. BusyBox: crond |
| `board/envguard/post-build.sh` | Sets `/etc/monitrc` to mode 0600 |
| `board/envguard/rootfs_overlay/` | `/etc/init.d/S90envguard` (start script), `/etc/init.d/S95monit` + `/etc/monitrc`, `rsyslog.conf`, `chrony.conf`, `logrotate.conf` + `logrotate.d/envguard`, `cron/crontabs/root`, `network/interfaces` |

Only build instructions: no `output/`, no `dl/`, no build results.

## Installation
Requirements: a Linux PC with the course tree `~/rpi-buildroot-2026.08` (clean, without this patch), `git`,
internet for the first build, an SD card reader.

1. Get the project (the package builds `envmond` from `~/eg/envguard`) and this patch:
   ```
   git clone https://github.com/sally7118/Envguard-final-project- ~/eg/envguard
   git clone https://github.com/sally7118/envguard-buildroot-patch ~/eg/envguard-buildroot-patch
   ```
   (project cloned elsewhere: add `ENVGUARD_SRC_DIR=/path/to/envguard` to the two `make` commands below)
2. Apply the patch:
   ```
   cd ~/rpi-buildroot-2026.08
   patch -p1 --dry-run < ~/eg/envguard-buildroot-patch/envguard-rpi-buildroot-2026.08.patch   # check: no FAILED
   patch -p1 < ~/eg/envguard-buildroot-patch/envguard-rpi-buildroot-2026.08.patch
   ```
3. Configure and build (first build ~1.5-2 hours, it also builds GCC 14):
   ```
   make O=$HOME/eg/output-intree envguard_rpi5_defconfig
   make -C $HOME/eg/output-intree
   ```
4. Flash the SD card (check the device name with `lsblk` first):
   ```
   sudo dd if=$HOME/eg/output-intree/images/sdcard.img of=/dev/sdX bs=4M status=progress conv=fsync && sync
   ```
5. Set up the PC side (log receiver and NTP server) as in `pc/README.md` of the project, connect the Pi with a
   network cable (Pi 192.168.50.2, PC 192.168.50.1) and power it on. After about 30 s:
   `ssh root@192.168.50.2` (password `envguard`), `monit summary`; the events arrive in
   `/var/log/envguard/events.csv` on the PC.

Remove the patch again: `cd ~/rpi-buildroot-2026.08 && patch -p1 -R < ~/eg/envguard-buildroot-patch/envguard-rpi-buildroot-2026.08.patch`
