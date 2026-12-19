---
title: "Zigbee2MQTT Coordinator Not Found: Diagnose the USB Startup Failure"
description: "Trace the Zigbee2MQTT coordinator not found error from device path to permissions and config, with safe repair, verification, and rollback steps."
seo_title: "Zigbee2MQTT Coordinator Not Found: USB Startup Diagnosis"
seo_description: "Trace the Zigbee2MQTT coordinator not found error from device path to permissions and config, with safe repair, verification, and rollback steps."
keywords:
  - "zigbee2mqtt coordinator not found"
date: "2026-11-14T20:04:28+08:00"
publishDate: "2026-11-14T20:04:28+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Smart Home"
category_slug: "smart-home"
---

When Zigbee2MQTT logs **zigbee2mqtt coordinator not found** at startup, the process has usually failed to open the serial device rather than failed to speak Zigbee. The most common root cause is a stale or wrong `serial.port` value in `configuration.yaml`, often after a USB adapter was moved to a different port or the kernel assigned a new `/dev/ttyUSB*` or `/dev/ttyACM*` name.

## Quick triage by symptom

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| `Error: No such file or directory, cannot open /dev/ttyUSB0` | Adapter path changed or device unplugged | `ls -l /dev/serial/by-id/` |
| `Error: Permission denied, cannot open /dev/ttyACM0` | User lacks access to `dialout` or `tty` group | `groups` and `ls -l /dev/ttyACM0` |
| `SRSP - SYS - ping after 6000ms` or repeated open/close | Adapter busy, wrong firmware, or another process holds the port | `fuser -v /dev/ttyUSB0` and `dmesg | tail` |
| Coordinator appears then disappears after reboot | USB power or port renumbering | Compare `by-id` path before and after reboot |
| Error only inside Docker or a VM | Device not passed through to the container | `docker inspect` device mappings |

## Confirm what the host actually sees

Start at the operating system level. Zigbee2MQTT cannot open a device the kernel has not enumerated, so confirm the adapter exists before touching configuration.

```bash
# List candidate serial devices
ls -l /dev/ttyUSB* /dev/ttyACM* 2>/dev/null

# Preferred: stable paths that survive reboots
ls -l /dev/serial/by-id/

# Identify the adapter and check for enumeration errors
dmesg | tail -n 40

# See which process currently holds the port
sudo fuser -v /dev/ttyUSB0
```

If `/dev/serial/by-id/` is empty, the adapter is not being enumerated. Check the cable (data-capable, not charge-only), try a powered USB hub, and watch `dmesg` while plugging it in. A device that appears and vanishes within seconds points to power or cable trouble, not configuration.

If the `by-id` path exists, copy it exactly. It looks like `/dev/serial/by-id/usb-ITead_Sonoff_Zigbee_3.0_USB_Dongle_Plus_...-if00-port0`. Using this path instead of `/dev/ttyUSB0` removes the most frequent cause of this error.

## Check permissions and port ownership

The Zigbee2MQTT service user must be able to read and write the device node. On most Linux distributions the serial device is owned by `root:dialout` with mode `660`.

```bash
ls -l /dev/ttyACM0
groups zigbee2mqtt
sudo usermod -aG dialout zigbee2mqtt
```

Group changes only apply to new login sessions and restarted services, so restart the service after the change. If another process holds the port, stop it first. Common culprits are a second Zigbee2MQTT instance, an older `zigbee-herdsman` test script, ModemManager probing the adapter, or a serial console service.

```bash
sudo systemctl stop ModemManager
sudo systemctl disable ModemManager
```

Disable ModemManager only if you do not use cellular modems on that host. On systems where it is required, add a udev rule to exclude the adapter instead.

## Correct the configuration and read the logs

The relevant settings live in `configuration.yaml` in the Zigbee2MQTT data directory, typically `/opt/zigbee2mqtt/data/configuration.yaml` for bare-metal installs or the mapped volume for containers.

```yaml
serial:
  port: /dev/serial/by-id/usb-ITead_Sonoff_Zigbee_3.0_USB_Dongle_Plus_...-if00-port0
  adapter: zstack
```

Set `adapter` to match the hardware: `zstack` for CC2531/CC2652/CC1352 boards, `ember` for EZSP/Silicon Labs adapters, `deconz` for ConBee, and `zigate` for ZiGate. A mismatched adapter type can produce open failures that look like a missing coordinator.

Then read the startup log rather than guessing:

```bash
journalctl -u zigbee2mqtt -n 100 --no-pager
# or, for Docker
docker logs --tail 100 zigbee2mqtt
```

Look for the first error line, not the last. A `No such file or directory` message confirms a path problem; `Permission denied` confirms ownership; `Resource temporarily unavailable` confirms a busy port.

## Safe repair sequence

1. Stop Zigbee2MQTT and confirm the port is free with `fuser -v`.
2. Back up the data directory before editing anything: `sudo cp -a /opt/zigbee2mqtt/data /opt/zigbee2mqtt/data.bak.$(date +%F)`.
3. Update `serial.port` to the exact `by-id` path and confirm `serial.adapter`.
4. Fix group membership and disable conflicting services.
5. Start the service and watch the log until the coordinator reports ready.

## Verification pass condition

Treat the repair as complete only when all of these hold: the log shows the coordinator opening the expected `by-id` path with no error lines, the Zigbee2MQTT frontend loads and lists the coordinator, and a known paired device reports state after a restart. If devices still drop after startup, work through [Zigbee2MQTT device unavailable after restart](/guides/zigbee2mqtt-pairing-help-zigbee2mqtt-device-unavailable-after-r-1794661275-5/) before assuming the coordinator is at fault.

![Zigbee2MQTT dashboard showing a paired device and MQTT state](/images/service-detail-960.webp "Zigbee2MQTT device pairing verification")

## Rollback if the change makes things worse

If the service fails to start after editing, stop it, restore the backup directory over the data directory, and restart. Keep the previous `configuration.yaml` open in a second terminal so you can compare the `serial` block line by line. If you changed group membership, remove the user from the group only if it causes a conflict; otherwise leave it in place.

For container deployments, confirm the device mapping matches the host path:

```bash
docker inspect zigbee2mqtt --format '{{json .HostConfig.Devices}}'
```

A container that maps `/dev/ttyUSB0` while the host now exposes `/dev/ttyACM0` will fail with the same not-found error. Update the compose file and recreate the container.

## When the coordinator opens but the network is empty

A successful open does not guarantee a working network. If the coordinator starts but no devices appear, check [Zigbee2MQTT network map empty](/guides/zigbee2mqtt-pairing-help-zigbee2mqtt-network-map-empty-1794661259-1/) and confirm permit join is active before pairing new hardware. If the broker connection is also failing, review [Zigbee2MQTT message not published](/guides/zigbee2mqtt-pairing-help-zigbee2mqtt-message-not-published-1794661271-4/).

For hosts with multiple USB adapters, VMs, or remote serial bridges, the [diagnostic kit](/diagnostic-kit/) provides a structured way to capture enumeration and permission data. If you need hands-on help after these checks, you can [book a consultation](/#consult).

## FAQ

### Why does Zigbee2MQTT say coordinator not found after a reboot?

Because `/dev/ttyUSB0` is assigned in enumeration order and can change when other USB devices are present. Use the stable `/dev/serial/by-id/` path in `configuration.yaml` so the adapter keeps the same name across reboots.

### Can a charge-only USB cable cause this error?

The adapter may power on but never enumerate as a serial device, so Zigbee2MQTT reports the port missing. Swap in a known data cable and check `dmesg` while reconnecting.

### Does running Zigbee2MQTT in Docker change the fix?

The same rules apply, but the device must be passed into the container and the mapped path must match the host. Verify with `docker inspect` and recreate the container after changing the mapping.

### What if the port exists but the log shows permission denied?

Add the service user to the `dialout` group, restart the service, and confirm the device node permissions with `ls -l`. If another process holds the port, stop it before restarting Zigbee2MQTT.
