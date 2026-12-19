---
title: "Zigbee2MQTT Device Offline After Pairing: Diagnose the Drop-Off"
description: "Trace why a Zigbee2MQTT device goes offline shortly after pairing: triage table, log checks, safe repair steps, verification pass condition, and rollback."
seo_title: "Zigbee2MQTT Device Offline: Why It Drops After Pairing"
seo_description: "Trace why a Zigbee2MQTT device goes offline shortly after pairing: triage table, log checks, safe repair steps, verification pass condition, and rollback."
keywords:
  - "zigbee2mqtt device offline"
date: "2026-11-15T19:23:48+08:00"
publishDate: "2026-11-15T19:23:48+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Smart Home"
category_slug: "smart-home"
---

A device that pairs cleanly and then shows `offline` minutes or hours later is usually not a pairing problem at all. The most common root cause is a weak or unstable link to the nearest router, followed by a device that never completed its interview or a coordinator that lost its serial connection. The pairing succeeded; the network path did not hold.

If you are still seeing the device as **zigbee2mqtt device offline** in the dashboard, treat it as a link-quality and interview-completion problem before you touch the pairing button again.

## Quick triage: match the signal to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Device pairs, then goes offline within minutes | Weak link or no router nearby | `linkquality` value and distance to nearest router |
| Offline immediately after pairing, never reports | Interview did not finish | `zigbee2mqtt.log` for interview errors |
| Offline after a host reboot or Zigbee2MQTT restart | Stale pairing or coordinator re-enumeration | `configuration.yaml` serial port and `dmesg` |
| Offline only for one device, others fine | Device-specific battery, firmware, or channel issue | Battery voltage and device model notes |
| All devices offline at once | Coordinator or MQTT broker problem | Broker connection state and adapter logs |

## Confirm what "offline" actually means here

Zigbee2MQTT marks a device offline when it stops receiving reports within the configured timeout. That timeout is not a fault by itself; it is a symptom. Before changing anything, establish whether the device is silent, unreachable, or simply not being polled.

Open the Zigbee2MQTT frontend, select the device, and look at the **State** tab. Note the `linkquality` value, the `last_seen` timestamp, and whether the device ever reported after pairing. A device that paired but has no `last_seen` entry never completed its interview.

Then check the log. The default location depends on how you run Zigbee2MQTT:

```bash
# Docker
docker logs -f zigbee2mqtt 2>&1 | grep -iE "interview|offline|error|failed"

# systemd / bare metal
journalctl -u zigbee2mqtt -f

# File-based log (if enabled in configuration.yaml)
tail -f /opt/zigbee2mqtt/data/log/zigbee2mqtt.log
```

Look for lines such as `Failed to interview`, `Device ... is offline`, or repeated `Publish` errors. Interview failures point to a device-side problem; publish errors point to the broker or coordinator.

## Reproduce the drop-off deliberately

You cannot fix what you cannot reproduce. Force the failure in a controlled way:

1. Note the device's current `linkquality` and `last_seen`.
2. Power-cycle the device (pull the battery for 30 seconds, or switch mains power off and on).
3. Watch the log for 5 minutes and record whether the device reports again.
4. Move the device a metre closer to the nearest router and repeat.

If the device recovers when closer and drops when moved back, the problem is link quality, not pairing. If it never recovers in either position, the interview or the device itself is the issue.

For a device that pairs but never responds at all, the steps in [Zigbee2MQTT Device Not Responding After Pairing: A Step-by-Step Fix](/guides/zigbee2mqtt-pairing-help-zigbee2mqtt-device-not-responding-1794646044-2/) cover the interview and re-pair path in more detail.

## Safe repair steps

Work through these in order and stop as soon as the device reports reliably.

### 1. Improve the link before re-pairing

Add or move a mains-powered router between the coordinator and the device. Re-pair the device only after the router is joined and visible in the network map. If the map is empty, see [Zigbee2MQTT Network Map Empty: Why the Coordinator and Routers Don't Appear](/guides/zigbee2mqtt-pairing-help-zigbee2mqtt-network-map-empty-1794661259-1/).

### 2. Re-run the interview

In the frontend, open the device and use **Reconfigure** (or **Interview** depending on version). Watch the log for completion. A successful interview ends with the device reporting its model and endpoints without errors.

### 3. Check the coordinator connection

If all devices dropped at once, the coordinator is the suspect. Confirm the serial port in `configuration.yaml`:

```yaml
serial:
  port: /dev/ttyUSB0
  adapter: zstack
```

Verify the port exists with `ls -l /dev/ttyUSB*` and check `dmesg | tail -30` for disconnect messages. A coordinator that re-enumerates under a new path will leave every device offline. The guide [Zigbee2MQTT Coordinator Not Found: Fix the USB Adapter Startup Error](/guides/zigbee2mqtt-pairing-help-zigbee2mqtt-coordinator-not-found-1794646048-3/) covers the udev and permission fixes.

### 4. Rule out the broker

If the device reports in the log but the dashboard stays offline, the state is not reaching MQTT. Check the broker connection state and the `mqtt` block in `configuration.yaml`. [Zigbee2MQTT Message Not Published: When the Broker Connection Fails](/guides/zigbee2mqtt-pairing-help-zigbee2mqtt-message-not-published-1794661271-4/) walks through that path.

### 5. Reset the device only as a last resort

Factory-reset the device, remove it from Zigbee2MQTT, and pair it again with permit join enabled. Do this only after the link and interview checks above have failed.

## Verification pass condition

Consider the repair complete only when all of the following hold for at least 30 minutes:

- The device shows `online` in the dashboard.
- `last_seen` updates at least once per reporting interval.
- `linkquality` stays above roughly 30 and does not drop to zero.
- The log shows no `Failed to interview` or `offline` lines for that device.

If any condition fails, return to the triage table rather than re-pairing blindly.

## Backup and rollback

Before editing configuration, copy the data directory:

```bash
cp -a /opt/zigbee2mqtt/data /opt/zigbee2mqtt/data.bak.$(date +%F)
```

If a change makes things worse, stop Zigbee2MQTT, restore the backup, and restart:

```bash
systemctl stop zigbee2mqtt
rm -rf /opt/zigbee2mqtt/data
cp -a /opt/zigbee2mqtt/data.bak.$(date +%F) /opt/zigbee2mqtt/data
systemctl start zigbee2mqtt
```

Keep the backup until the device has stayed online through at least one full reporting cycle.

![Zigbee2MQTT dashboard showing a paired device and MQTT state](/images/service-detail-960.webp "Zigbee2MQTT device pairing verification")

## FAQ

### Why does my Zigbee2MQTT device go offline right after pairing?

Usually because the interview did not finish or the link to the nearest router is too weak. Check `last_seen` and `linkquality` first; a device with no `last_seen` never completed pairing properly.

### Does a low linkquality always mean the device is offline?

No. Low `linkquality` is a warning sign, not a fault. A device can report fine at a low value and still drop later. Treat values near zero as a prompt to add a router, not as proof of failure.

### Can a coordinator restart make every device show offline?

Yes. If the coordinator re-enumerates under a different serial path or the adapter resets, all devices can appear offline until the connection is restored. Check `dmesg` and the configured serial port.

### Should I re-pair a device that keeps dropping?

Only after you have ruled out link quality, interview completion, and broker publishing. Re-pairing a device with a weak link will produce the same drop-off again.

If the environment has multiple coordinators, VLANs, or a broker on a separate host, the checks above may not isolate the fault. The [diagnostic kit](/diagnostic-kit/) is built for those setups, and you can [request a review](/#consult) if you want a second pair of eyes on the logs.
