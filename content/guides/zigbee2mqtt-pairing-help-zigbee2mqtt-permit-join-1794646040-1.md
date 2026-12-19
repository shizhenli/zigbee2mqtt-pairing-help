---
title: "Zigbee2MQTT Permit Join Is On but the New Device Never Appears"
description: "Diagnose why Zigbee2MQTT permit join is open yet no device appears: check the coordinator, logs, and MQTT state, then repair and verify safely."
seo_title: "Zigbee2MQTT permit join: why new devices never appear"
seo_description: "Diagnose why Zigbee2MQTT permit join is open yet no device appears: check the coordinator, logs, and MQTT state, then repair and verify safely."
keywords:
  - "zigbee2mqtt permit join"
date: "2026-11-14T20:04:28+08:00"
publishDate: "2026-11-14T20:04:28+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Smart Home"
category_slug: "smart-home"
---

A new sensor or switch never shows up in the Zigbee2MQTT dashboard even though you clicked Permit join and the countdown is running. In most cases the **zigbee2mqtt permit join** window is open on the wrong target, expired before the device was put into pairing mode, or the coordinator is not actually accepting traffic on the expected serial port. The fix is to confirm what the coordinator is doing before touching the device again.

## Quick triage: match the symptom to the first check

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Permit join countdown runs, no `z2m: Device ... joined` line in the log | Device never entered pairing mode, or it is out of range | Watch `log` output while holding the device's reset button |
| Log shows `Failed to permit join` or `SRSP - ZDO - permitJoin` timeout | Coordinator not responding on the serial port | Confirm the adapter path in `configuration.yaml` and that the port exists |
| Device joins but never appears in the dashboard | MQTT publish or frontend refresh problem | Check the broker log and the `zigbee2mqtt/bridge/log` topic |
| Router or repeater will not join while battery devices do | Parent selection or existing network key mismatch | Compare the network map and the coordinator's `pan_id` and `ext_pan_id` |
| Join succeeds, then the device drops within minutes | Weak link to the coordinator or an interview that never finished | Re-run the interview and check the device's `interview` state |

## Confirm the permit join state before blaming the device

Zigbee2MQTT exposes permit join in three places, and they can disagree. The frontend toggle, the MQTT command, and the `configuration.yaml` default are separate inputs. Start by reading the bridge state rather than clicking the button again.

```bash
# Read the current bridge info from the broker
mosquitto_sub -h localhost -t 'zigbee2mqtt/bridge/info' -v -C 1

# Open the join window for 120 seconds through MQTT
mosquitto_pub -h localhost -t 'zigbee2mqtt/bridge/request/permit_join' -m '{"value": true, "time": 120}'

# Watch the log while you trigger pairing on the device
tail -f /var/log/zigbee2mqtt/zigbee2mqtt.log
```

If you run Zigbee2MQTT in Docker, the log usually lands in the container output instead: `docker logs -f zigbee2mqtt`. For a systemd install, use `journalctl -u zigbee2mqtt -f`. The important line to look for is the coordinator's response to the permit join request. A healthy coordinator returns a success status; a silent or timed-out response means the problem is upstream of the device.

Also check `configuration.yaml` for a stale `permit_join: false` or a `permit_join_timeout` that closes the window faster than you expect. The setting lives at the top level of the file, typically `/opt/zigbee2mqtt/data/configuration.yaml` or `./data/configuration.yaml` in a container volume.

```yaml
permit_join: false
permit_join_timeout: 120
advanced:
  log_level: debug
```

Turning on `debug` logging for one join attempt is the fastest way to see whether the coordinator is transmitting at all. Remember to set it back afterward; debug logs grow quickly.

## Reproduce the join in a controlled way

A clean reproduction separates device behavior from network behavior. Put the device within a meter of the coordinator, open the join window for a fixed period, and trigger pairing once. Do not press the reset button repeatedly; many devices only broadcast their join request for a short window after a single reset, and repeated presses can push them into a different mode.

1. Stop the Zigbee2MQTT service so the serial port is free.
2. Start it again with debug logging enabled and watch the log from the first line.
3. Send the permit join request with an explicit time value.
4. Reset the device once, then wait the full window without touching it.
5. Note the exact timestamp when you reset, so you can match it against log lines.

If the log shows the coordinator sending permit join but nothing arrives, the device is not reaching the radio. If the log shows nothing at all after the request, the coordinator or serial link is the fault. That distinction decides which of the next steps applies.

## Repair steps that are safe to run in order

Work from the least invasive change upward, and stop as soon as the device appears.

- **Restart the coordinator cleanly.** Stop Zigbee2MQTT, wait for the serial port to release, then start it. A coordinator that was reset mid-operation can leave the port in a bad state. If startup fails outright, see [Zigbee2MQTT Coordinator Not Found: Fix the USB Adapter Startup Error](/guides/zigbee2mqtt-pairing-help-zigbee2mqtt-coordinator-not-found-1794646048-3/).
- **Move the device close to the coordinator.** Battery devices that are already associated with another network will not join until they are factory reset. Check the manual for the exact reset sequence; a short press is often just a wake-up.
- **Verify the network key and PAN ID.** If you recently restored a backup or changed `advanced.network_key`, devices that were paired before the change will not rejoin. Compare the values in `configuration.yaml` against the coordinator's stored state.
- **Check for a second Zigbee2MQTT instance.** Two processes sharing one adapter, or a leftover container, will produce intermittent permit join failures that look random.
- **Re-run the interview.** A device that joins but stays incomplete usually needs the interview repeated from the dashboard's device page. If it still fails, the device may be dropping off the network; [Zigbee2MQTT Device Offline After Pairing: Diagnose the Drop-Off](/guides/zigbee2mqtt-pairing-help-zigbee2mqtt-device-offline-1794646056-5/) covers that pattern.
- **Check the broker path.** If the device joins according to the log but the dashboard stays empty, the problem is publishing, not pairing. [Zigbee2MQTT Message Not Published: When the Broker Connection Fails](/guides/zigbee2mqtt-pairing-help-zigbee2mqtt-message-not-published-1794661271-4/) walks through the broker checks.

### Verification pass condition

The join is only confirmed when all of these are true at the same time: the log contains a `Device ... joined` line with the device's IEEE address, the device appears in the dashboard with a populated friendly name, and a state message arrives on `zigbee2mqtt/<friendly_name>` within the first minute. If the device appears but never publishes state, treat it as a post-pairing problem rather than a permit join problem.

### Backup and rollback

Before changing `configuration.yaml`, copy it aside with a timestamp. Back up the coordinator's network state as well, since a restore of the wrong database will orphan every paired device.

```bash
cp /opt/zigbee2mqtt/data/configuration.yaml \
   /opt/zigbee2mqtt/data/configuration.yaml.bak.$(date +%F-%H%M)
cp /opt/zigbee2mqtt/data/database.db \
   /opt/zigbee2mqtt/data/database.db.bak.$(date +%F-%H%M)
```

To roll back, stop the service, restore both files, and start it again. Confirm that previously paired devices still report state before attempting the new join. If you changed the network key, roll back that change first; a mismatched key will make every device look offline.

## When the environment itself is the problem

Some setups fail for reasons outside Zigbee2MQTT: a USB hub that drops the adapter under load, a virtual machine passing through the serial device intermittently, or a Wi-Fi access point sitting on the same 2.4 GHz channel as the Zigbee network. These produce join failures that come and go. If the steps above pass and fail unpredictably, the [diagnostic kit](/diagnostic-kit/) is built for that kind of environment, and you can [request a review of your setup](/#consult) if you want a second pair of eyes on the logs.

![Zigbee2MQTT dashboard showing a paired device and MQTT state](/images/service-detail-960.webp "Zigbee2MQTT device pairing verification")

## FAQ

### Why does permit join keep turning itself off before I can pair?

The join window is time-limited. Zigbee2MQTT closes it after `permit_join_timeout` seconds, and the frontend countdown can lag behind the actual state. Send the request with an explicit time value over MQTT and reset the device within the first few seconds of the window.

### Can I pair a device that is already joined to another Zigbee network?

No. A device that still holds another network's key will not complete a join. Factory reset it first, then open permit join and trigger pairing once. Some devices need the reset held for ten seconds or more; check the manual rather than guessing.

### Does permit join need to stay on for routers and repeaters?

It needs to be on while the router joins, then it can be closed. Routers that refuse to join while battery devices succeed usually indicate a parent selection or channel problem rather than a permit join problem; [Zigbee2MQTT Router Not Joining: When the Network Map Stays Empty](/guides/zigbee2mqtt-pairing-help-zigbee2mqtt-router-not-joining-1794661267-3/) covers that case.

### The device joins in the log but the dashboard stays empty. What now?

The join worked; the display did not update. Check that the frontend is connected to the same broker and that `zigbee2mqtt/bridge/devices` is being published. If the topic is empty, the fault is in the MQTT connection, not in permit join.
