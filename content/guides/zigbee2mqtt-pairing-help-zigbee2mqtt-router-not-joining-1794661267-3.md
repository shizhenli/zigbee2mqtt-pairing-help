---
title: "Zigbee2MQTT Router Not Joining: Router Stays Out of the Mesh"
description: "Diagnose why a Zigbee router never joins Zigbee2MQTT: check permit join, interview logs, channel and LQI, then repair and roll back safely."
seo_title: "Zigbee2MQTT Router Not Joining: Fix a Router That Never Joins"
seo_description: "Diagnose why a Zigbee router never joins Zigbee2MQTT: check permit join, interview logs, channel and LQI, then repair and roll back safely."
keywords:
  - "zigbee2mqtt router not joining"
date: "2026-11-16T08:13:01+08:00"
publishDate: "2026-11-16T08:13:01+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Smart Home"
category_slug: "smart-home"
---

A router that never joins shows up as a device that is absent from the network map, never completes its interview, or appears briefly and then disappears. In most cases the cause is not the router hardware: it is permit join closing before the interview finishes, an interview that stalls on a sleepy or misbehaving device, or a coordinator that is on a channel or firmware the router cannot use.

If you are working through **zigbee2mqtt router not joining**, treat it as a join-and-interview problem first and a radio problem second. The sections below separate the two so you do not reflash hardware that was never the issue.

## Quick triage: match the signal to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Router never appears in the map at all | Permit join was closed, or the router was never put into pairing mode | `permit_join` state in `configuration.yaml` and the frontend Permit join button |
| Device appears in the list but interview never finishes | Interview stalled on a sleepy endpoint, or the device dropped out of range mid-interview | `zigbee2mqtt.log` for `interview` and `Failed to interview` lines |
| Router joins, then vanishes within minutes | Weak link to the coordinator, or a second network on the same channel | Network map LQI values and a channel scan of 2.4 GHz |
| Join works only when the router sits next to the coordinator | Insufficient router density or a metal enclosure blocking the antenna | Physical placement and RSSI/LQI of neighbouring routers |
| `Coordinator` errors or timeouts during join | Serial adapter instability or USB power issue | `dmesg` output and the coordinator firmware version |

## Reproduce the join with logging visible

Before changing anything, reproduce the failure once with logs you can read. This gives you a baseline to compare against after any fix.

1. Confirm the coordinator is healthy. If the adapter is not detected at all, work through [Zigbee2MQTT Coordinator Not Found: Fix the USB Adapter Startup Error](/guides/zigbee2mqtt-pairing-help-zigbee2mqtt-coordinator-not-found-1794646048-3/) before continuing.
2. Open the Zigbee2MQTT frontend, go to **Settings → Permit join**, and set it to allow joining for at least 254 seconds. A short window is the most common reason a router's interview is cut off.
3. Start a log tail. On a typical Docker or systemd install the log lives at `/opt/zigbee2mqtt/data/log/zigbee2mqtt.log`:

```bash
tail -f /opt/zigbee2mqtt/data/log/zigbee2mqtt.log | grep -Ei 'permit|interview|join|error|failed'
```

4. Put the router into pairing mode. Most routers pair by holding the reset or pairing button for 5–10 seconds until an LED blinks; check the device manual, because some require a specific sequence.
5. Watch the log for the sequence `Permit join enabled`, a `Device ... joined` line, then `Interview` messages. If you see the join line but no interview completion, the problem is the interview, not the radio.

If the log shows nothing at all when you trigger pairing, the router is not transmitting or is out of range. Move it within a metre of the coordinator and repeat once.

## Read the interview log correctly

A stalled interview usually leaves a specific trace. Look for these patterns:

- `Failed to interview ... device has not responded in 9000ms` — the router stopped answering mid-interview. Retry the interview from the frontend (**device → Interview**) with the device powered and close to the coordinator.
- `Interview failed` followed by a device entry with missing endpoints — the device joined but its clusters were never read. Re-interviewing often completes it.
- Repeated `Device ... left` lines — the router is dropping off the network. That points to link quality or interference, not pairing.
- `Coordinator ... timeout` or serial errors — the adapter is the problem. Check `dmesg | grep -i usb` and confirm the adapter is on a powered hub, not a passive one.

If the device joins and then goes quiet, compare against [Zigbee2MQTT Device Offline After Pairing: Diagnose the Drop-Off](/guides/zigbee2mqtt-pairing-help-zigbee2mqtt-device-offline-1794646056-5/) before assuming the router is faulty.

## Check channel, interference, and link quality

Routers are more sensitive to a crowded 2.4 GHz band than the coordinator, because they usually sit further away and behind furniture.

- Confirm the channel in `configuration.yaml` under `advanced: channel:`. Channels 11, 15, 20, and 25 are common choices; avoid overlapping with your Wi-Fi access points.
- Run a Wi-Fi scan on a laptop or phone near the router's intended location and note which channels are busiest.
- In the frontend, open **Network map** and check the LQI of the nearest router. Values below roughly 50 indicate a weak link; move the router or add an intermediate router.
- If the map itself is empty, that is a separate fault — see [Zigbee2MQTT Network Map Empty: Why the Coordinator and Routers Don't Appear](/guides/zigbee2mqtt-pairing-help-zigbee2mqtt-network-map-empty-1794661259-1/).

## Safe repair steps

Work through these in order and stop as soon as the router joins and interviews cleanly.

1. **Back up first.** Copy the data directory so you can restore state:

```bash
sudo cp -a /opt/zigbee2mqtt/data /opt/zigbee2mqtt/data.backup.$(date +%F)
```

2. **Extend permit join.** Set it to 254 seconds and keep the frontend open while pairing.
3. **Reset the router properly.** Hold the pairing button for the full duration specified in its manual, then release and wait. A short press often only reboots the device.
4. **Pair close, then move.** Join the router within a metre of the coordinator, let the interview finish, then relocate it to its final position and re-check the network map.
5. **Re-interview if needed.** From the device page, trigger **Interview** and watch the log until it reports success.
6. **Change channel only if interference is confirmed.** Changing the channel forces every device to rejoin, so do it as a last resort and with a backup in place.

### Verification pass condition

The repair is complete when all of the following are true:

- The router appears in the device list with a populated model and endpoints.
- The log shows the interview completing without `Failed to interview` lines.
- The network map shows the router with a stable LQI and at least one parent link.
- The device remains present after a Zigbee2MQTT restart.

### Rollback

If the router still will not join, or if a channel change breaks other devices, stop Zigbee2MQTT, restore the backup, and restart:

```bash
sudo systemctl stop zigbee2mqtt
sudo rm -rf /opt/zigbee2mqtt/data
sudo cp -a /opt/zigbee2mqtt/data.backup.YYYY-MM-DD /opt/zigbee2mqtt/data
sudo systemctl start zigbee2mqtt
```

Confirm the coordinator and existing devices return before attempting another join.

## FAQ

### Why does my router join but never finish the interview?

The interview reads clusters from the device and can time out if the router is sleepy, out of range, or busy. Keep permit join open, move the router close to the coordinator, and re-trigger the interview from the device page. Check the log for `Failed to interview` lines to confirm the timeout.

### Do I need to remove the router before pairing it again?

If the device already exists in Zigbee2MQTT with a stale entry, remove it first, then reset the router and pair again. A stale entry can block a clean join and leave the network map showing an old link.

### Can a router join on a different channel than the coordinator?

No. All devices must use the coordinator's channel. If you change the channel in `configuration.yaml`, every device must rejoin, so plan the change and back up the data directory first.

### Why does the router only join when it is next to the coordinator?

The join itself is marginal at distance, and the router's antenna may be blocked by metal or a wall. Join close, then move it and verify the LQI in the network map. If the link stays weak, add an intermediate router.

## When to escalate

If you have confirmed permit join, a clean interview log, a clear channel, and good LQI, and the router still will not join, the remaining variables are firmware and adapter behaviour. For multi-adapter or unusual environments, the [diagnostic kit](/diagnostic-kit/) covers log capture and radio checks. If you would rather walk through it with someone, you can [book a consultation](/#consult).

![Zigbee2MQTT dashboard showing a paired device and MQTT state](/images/service-detail-960.webp "Zigbee2MQTT device pairing verification")

For related faults, see [Zigbee2MQTT Permit Join: Why Your New Device Never Appears](/guides/zigbee2mqtt-pairing-help-zigbee2mqtt-permit-join-1794646040-1/) and [Zigbee2MQTT Device Not Responding After Pairing: A Step-by-Step Fix](/guides/zigbee2mqtt-pairing-help-zigbee2mqtt-device-not-responding-1794646044-2/).
