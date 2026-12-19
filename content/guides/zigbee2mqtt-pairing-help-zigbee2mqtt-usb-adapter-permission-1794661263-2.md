---
title: "Zigbee2MQTT USB Adapter Permission Denied: Fix Serial Access at Boot"
description: "Diagnose and fix Zigbee2MQTT USB adapter permission errors: identify the serial device, correct group and udev rules, and verify the coordinator starts."
seo_title: "Zigbee2MQTT USB Adapter Permission: Serial Access Fix"
seo_description: "Diagnose and fix Zigbee2MQTT USB adapter permission errors: identify the serial device, correct group and udev rules, and verify the coordinator starts."
keywords:
  - "zigbee2mqtt usb adapter permission"
date: "2026-11-15T19:23:48+08:00"
publishDate: "2026-11-15T19:23:48+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Smart Home"
category_slug: "smart-home"
---

Zigbee2MQTT stops at startup with `Error: Permission denied, cannot open /dev/ttyUSB0` or `Failed to open serial port`, and the coordinator never comes online. The usual root cause is not a dead stick: the Zigbee2MQTT process runs as a user that has no read/write access to the serial device node, or a udev rule that granted that access was never applied. This guide covers how to confirm the **zigbee2mqtt usb adapter permission** problem, repair it without breaking other serial devices, and verify the fix survives a reboot.

## Quick triage: match the error to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| `EACCES: permission denied, open '/dev/ttyUSB0'` in the log | Service user not in the `dialout` group | `id zigbee2mqtt` and `ls -l /dev/ttyUSB0` |
| `Error: No such file or directory, cannot open /dev/ttyACM0` | Device node name changed after replug or reboot | `ls -l /dev/serial/by-id/` |
| Works when started manually, fails as a service | Different user or missing `SupplementaryGroups` in the unit file | Compare `whoami` with the unit's `User=` |
| `Device or resource busy` | Another process (ModemManager, another Zigbee2MQTT instance) holds the port | `sudo lsof /dev/ttyUSB0` |
| Permission fixed, but coordinator still missing | Wrong `port` path in `configuration.yaml` | Check the `serial:` block against `by-id` output |

## Confirm the device and the permission failure

Start by identifying the exact device node. USB coordinators appear as `ttyUSB*` (CP210x, CH340) or `ttyACM*` (some CC2652 sticks). Names are not stable across reboots, so always resolve the real path first.

```bash
ls -l /dev/serial/by-id/
ls -l /dev/ttyUSB* /dev/ttyACM* 2>/dev/null
```

The `by-id` listing gives you a persistent path such as `/dev/serial/by-id/usb-ITead_Sonoff_Zigbee_3.0_USB_Dongle_Plus_...-if00-port0`. Use that path in your configuration rather than `/dev/ttyUSB0`.

Next, check ownership and the service user:

```bash
ls -l /dev/ttyUSB0
# crw-rw---- 1 root dialout 188, 0 ... /dev/ttyUSB0
id zigbee2mqtt
systemctl cat zigbee2mqtt | grep -E 'User=|Group=|SupplementaryGroups'
```

If the node is `root:dialout` with mode `660` and the service user is not in `dialout`, that is your fault. Confirm it by reading the journal for the failing start:

```bash
journalctl -u zigbee2mqtt -n 80 --no-pager | grep -iE 'permission|EACCES|serial|tty'
```

On Docker installs, the same error appears inside the container log (`docker logs zigbee2mqtt`), and the cause is usually a missing `--device` mapping or a `group_add` entry that does not match the host's serial group GID.

## Repair the permission safely

### Add the service user to the serial group

On Debian and Ubuntu the serial group is `dialout`; on Arch and Fedora it is often `uucp` or `dialout`. Check with `stat -c '%G' /dev/ttyUSB0` and use whatever it reports.

```bash
sudo usermod -aG dialout zigbee2mqtt
# log out and back in, or restart the service for the group to take effect
sudo systemctl restart zigbee2mqtt
```

Group membership is read at process start, so a restart is mandatory. If you run Zigbee2MQTT under your own login, add your user instead and re-login to the shell.

### Add a udev rule for a stable, accessible node

A udev rule solves two problems at once: it pins the device name and sets group ownership. Create `/etc/udev/rules.d/99-zigbee2mqtt.rules`:

```
SUBSYSTEM=="tty", ATTRS{idVendor}=="10c4", ATTRS{idProduct}=="ea60", MODE="0660", GROUP="dialout", SYMLINK+="zigbee-coordinator"
```

Replace the vendor and product IDs with the values from `lsusb` for your stick. Reload and re-trigger:

```bash
sudo udevadm control --reload-rules
sudo udevadm trigger
ls -l /dev/zigbee-coordinator
```

Then point `configuration.yaml` at the symlink:

```yaml
serial:
  port: /dev/zigbee-coordinator
  adapter: zstack
```

### Docker and container installs

Pass the device through explicitly and match the container group ID:

```yaml
services:
  zigbee2mqtt:
    devices:
      - /dev/serial/by-id/usb-ITead_Sonoff_Zigbee_3.0_USB_Dongle_Plus-if00-port0:/dev/ttyACM0
    group_add:
      - dialout
```

If the container still reports permission denied, compare the host GID (`stat -c '%g' /dev/ttyACM0`) with the container's group list and add the numeric GID instead of the name.

### Clear a busy port

If the error is `Device or resource busy`, find the holder and stop it:

```bash
sudo lsof /dev/ttyUSB0
sudo systemctl stop ModemManager
sudo systemctl disable ModemManager
```

ModemManager probing USB serial adapters is a common cause on desktop distributions. Disable it only if you do not use mobile broadband on that machine.

## Verification pass condition

After the repair, restart the service and confirm all three of these before calling it done:

1. `journalctl -u zigbee2mqtt -n 50` shows the coordinator starting with no `EACCES` or `cannot open` lines.
2. The Zigbee2MQTT frontend loads and the coordinator is listed as connected.
3. A paired device reports state over MQTT, as shown in the dashboard below.

![Zigbee2MQTT dashboard showing a paired device and MQTT state](/images/service-detail-960.webp "Zigbee2MQTT device pairing verification")

If the coordinator connects but devices still fail to join, the problem has moved downstream; see [Zigbee2MQTT Permit Join: Why Your New Device Never Appears](/guides/zigbee2mqtt-pairing-help-zigbee2mqtt-permit-join-1794646040-1/) and [Zigbee2MQTT Coordinator Not Found: Fix the USB Adapter Startup Error](/guides/zigbee2mqtt-pairing-help-zigbee2mqtt-coordinator-not-found-1794646048-3/). If devices pair but then drop, work through [Zigbee2MQTT Device Offline After Pairing: Diagnose the Drop-Off](/guides/zigbee2mqtt-pairing-help-zigbee2mqtt-device-offline-1794646056-5/).

## Backup and rollback

Before editing rules or unit files, capture the current state so you can return to it:

```bash
sudo cp /etc/udev/rules.d/99-zigbee2mqtt.rules /root/99-zigbee2mqtt.rules.bak 2>/dev/null
cp /opt/zigbee2mqtt/data/configuration.yaml /opt/zigbee2mqtt/data/configuration.yaml.bak
sudo cp /etc/systemd/system/zigbee2mqtt.service /root/zigbee2mqtt.service.bak
```

To roll back, restore the files, reload udev, and restart the service:

```bash
sudo cp /root/99-zigbee2mqtt.rules.bak /etc/udev/rules.d/99-zigbee2mqtt.rules
sudo udevadm control --reload-rules && sudo udevadm trigger
sudo systemctl daemon-reload
sudo systemctl restart zigbee2mqtt
```

If you removed the service user from a group, note that `usermod -G` without `-a` replaces all supplementary groups. Always use `-aG` to append, and verify with `id` afterward.

## FAQ

### Why does Zigbee2MQTT work when I run it manually but fail as a service?

Manual runs use your interactive shell user, which is often already in `dialout`. The systemd unit runs as a different user, usually `zigbee2mqtt`, which is not. Check `User=` in the unit file and add that account to the serial group.

### Do I need to re-add my devices after fixing the permission?

No. Permission errors prevent the coordinator from opening at all, so no pairing data is lost. Your `database.db` and paired devices remain intact; only the serial access was blocked.

### The error says `/dev/ttyACM0` does not exist after a reboot. What changed?

USB serial node numbers are assigned in enumeration order and can shift when other USB devices are added. Use the `/dev/serial/by-id/` path or a udev symlink so the configuration does not depend on the number.

### Is `chmod 666` on the device node an acceptable fix?

It works until the next replug or reboot, because udev recreates the node with default permissions. Use group membership or a udev rule instead; both persist.

If your setup spans containers, multiple hosts, or a virtualized USB passthrough, the [diagnostic kit](/diagnostic-kit/) walks through the environment checks in order. For a one-off review of a stubborn configuration, you can [book a session](/#consult).
