---
title: "Zigbee2MQTT Device Not Responding: Fix a Paired Device That Stops Answering"
description: "Trace why a paired Zigbee device stops answering: check interview state, MQTT topics, link quality, and radio logs, then repair or roll back safely."
seo_title: "Zigbee2MQTT Device Not Responding: Fix a Silent Paired Device"
seo_description: "Trace why a paired Zigbee device stops answering: check interview state, MQTT topics, link quality, and radio logs, then repair or roll back safely."
keywords:
  - "zigbee2mqtt device not responding"
date: "2026-11-14T20:04:28+08:00"
publishDate: "2026-11-14T20:04:28+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Smart Home"
category_slug: "smart-home"
---

A device that paired successfully but then stops answering commands is usually a failed or incomplete interview, not a radio fault. Zigbee2MQTT stores the device in `database.db`, but if the interview never finished, the entity exists while its endpoints, model, and command handlers are missing. If you are seeing **zigbee2mqtt device not responding** after a clean pairing, start by confirming whether the device is interviewed, online, and publishing on the expected MQTT topic before touching the radio.

## Quick triage: match the signal to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Device appears in the list but `interview completed` is false | Interrupted interview during pairing | `zigbee2mqtt.log` for `Interview failed` or timeout lines |
| State stays `unknown` and commands do nothing | Wrong endpoint or missing definition | Device page in the frontend, check `definition` and endpoints |
| Device answers once, then goes silent | Weak link or sleeping end device | Link quality value and last-seen timestamp |
| Works in the UI but not from Home Assistant | MQTT topic or retained state mismatch | `mosquitto_sub` on the device topic |
| Device vanished after a restart | Stale entry in `database.db` | Compare `configuration.yaml` and the database contents |

## Confirm the device is actually reachable

Before changing anything, establish whether the problem is the device, the coordinator, or the broker. Open the Zigbee2MQTT frontend (default `http://localhost:8080`) and select the device. Note three values: the interview status, the link quality, and the last-seen time. A link quality of 0 with a last-seen timestamp from hours ago means the radio path is down, not the configuration.

![Zigbee2MQTT dashboard showing a paired device and MQTT state](/images/service-detail-960.webp "Zigbee2MQTT device pairing verification")

Next, watch the log while you send a command. The log location depends on how you run Zigbee2MQTT:

```bash
# Docker
docker logs -f zigbee2mqtt

# systemd
journalctl -u zigbee2mqtt -f

# Native install, default data directory
tail -f /opt/zigbee2mqtt/data/log/zigbee2mqtt.log
```

Send a simple command from the frontend, such as toggling the device, and watch for these lines:

```text
Publish 'set' 'state' to 'lamp_hall' failed: 'Error: Command 0x00158d0001234567/1 genOnOff.on(...) failed (no ack)'
```

A `no ack` error means the coordinator transmitted but the device never answered at the Zigbee layer. A message about an unknown endpoint or missing converter means the interview or definition is the problem. No log line at all usually points at the MQTT side, which is covered in [Zigbee2MQTT message not published: when the broker connection fails](/guides/zigbee2mqtt-pairing-help-zigbee2mqtt-message-not-published-1794661271-4/).

## Check the MQTT topic and retained state

If the log shows a successful publish but the device still does not react, verify what the broker actually holds. Subscribe to the device topic and its state topic:

```bash
mosquitto_sub -h localhost -t 'zigbee2mqtt/lamp_hall/#' -v
```

You should see a retained JSON payload with fields such as `state`, `linkquality`, and `last_seen`. If the topic is silent, the device is not publishing. If the payload is stale, the retained message is misleading the frontend and Home Assistant. Clear it only after you have confirmed the device is genuinely offline:

```bash
mosquitto_pub -h localhost -t 'zigbee2mqtt/lamp_hall' -r -n
```

Then trigger a fresh read from the frontend and watch the topic again. A device that republishes after a read is reachable; one that stays silent is not.

## Repair the pairing without wiping the network

Most non-responding devices fall into two groups: an incomplete interview, or a device that dropped off the mesh. Handle them differently.

For an incomplete interview, open the device page and use the interview/refresh option in the frontend. Keep the device awake during the process; battery devices often sleep within seconds of pairing. If the interview fails again, remove the device from Zigbee2MQTT, reset the physical device, and re-pair it while it is close to a router. Confirm the interview completes before moving it back to its final location. If the device never appears during pairing at all, the problem is earlier in the chain, and [Zigbee2MQTT permit join: why your new device never appears](/guides/zigbee2mqtt-pairing-help-zigbee2mqtt-permit-join-1794646040-1/) covers that path.

For a device that dropped off the mesh, check the network map first. If the map is sparse or the device's parent is missing, the fix is radio placement, not configuration. Add a router between the coordinator and the device, then power-cycle the device so it re-selects a parent. A device that only fails after a restart is a different case, described in [Zigbee2MQTT device unavailable after restart: fix a stale pairing](/guides/zigbee2mqtt-pairing-help-zigbee2mqtt-device-unavailable-after-r-1794661275-5/).

## Verification pass condition

Treat the repair as complete only when all of the following are true:

1. The device page shows the interview as completed and the definition matches the model.
2. A command sent from the frontend produces a log line without `no ack` or endpoint errors.
3. `mosquitto_sub` shows a fresh payload with an updated `last_seen` and a link quality above zero.
4. The state survives a Zigbee2MQTT restart without manual intervention.

If any of these fail, do not keep re-pairing. Return to the log and identify which layer is silent.

## Backup and rollback

Before removing or re-interviewing devices, back up the data directory. It contains `configuration.yaml`, `database.db`, and the coordinator backup:

```bash
cp -a /opt/zigbee2mqtt/data /opt/zigbee2mqtt/data.bak.$(date +%F)
```

If the repair makes things worse, stop Zigbee2MQTT, restore the backup, and start it again:

```bash
sudo systemctl stop zigbee2mqtt
rm -rf /opt/zigbee2mqtt/data
cp -a /opt/zigbee2mqtt/data.bak.2025-01-15 /opt/zigbee2mqtt/data
sudo systemctl start zigbee2mqtt
```

Restoring `database.db` returns the network to its previous state, including devices you removed. Keep the backup until the repaired device has run for at least a day.

## FAQ

### Why does a device pair but never respond to commands?

Because pairing and interviewing are separate steps. The device joins the network, Zigbee2MQTT writes an entry to `database.db`, and then the interview reads endpoints and clusters. If the device sleeps or the signal drops mid-interview, the entry exists but has no usable definition, so commands are sent to an endpoint the device does not expose.

### How do I tell a sleeping device from a dead one?

Check `last_seen` and link quality on the device page. A sleeping sensor reports infrequently by design, so a gap of minutes is normal. A device that has not reported for hours, with link quality at zero and `no ack` errors in the log, is unreachable rather than merely quiet.

### Can a weak link cause a device to stop responding intermittently?

Yes. Commands may succeed when the device is awake and fail when it is asleep or when a router is busy. Move a router closer, re-interview, and compare link quality before and after. If the value stays low, the problem is placement, not the pairing.

### Should I remove and re-pair the device first?

No. Re-pairing destroys the existing entry and can leave orphaned state in Home Assistant. Check the interview status, the log, and the MQTT topic first. Remove and re-pair only when the interview is confirmed incomplete or the device is unreachable after a radio fix.

## When to escalate

If the log is clean, the MQTT topic updates, and the device still ignores commands, the remaining variables are firmware, coordinator channel congestion, and mesh topology. For environments with multiple coordinators, VLANs, or remote brokers, the [diagnostic kit](/diagnostic-kit/) provides a structured capture of logs and broker traffic. If you would rather walk through the capture with someone, you can [book a consultation](/#consult) and bring the log excerpt and the device page screenshot.
