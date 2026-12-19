---
title: "Zigbee2MQTT Network Map Empty: Why Coordinator and Routers Are Missing"
description: "Diagnose an empty Zigbee2MQTT network map: check adapter state, MQTT topics, and LQI requests, then repair and verify the map safely."
seo_title: "Zigbee2MQTT Network Map Empty: Fix Missing Coordinator and Routers"
seo_description: "Diagnose an empty Zigbee2MQTT network map: check adapter state, MQTT topics, and LQI requests, then repair and verify the map safely."
keywords:
  - "zigbee2mqtt network map empty"
date: "2026-11-15T19:23:48+08:00"
publishDate: "2026-11-15T19:23:48+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Smart Home"
category_slug: "smart-home"
---

A **zigbee2mqtt network map empty** result usually means the frontend never received a topology response, not that your devices vanished. The most common root cause is a coordinator or adapter that is not answering the map request, often because the serial connection is unhealthy, the frontend is pointed at the wrong MQTT topic, or the map request timed out before routers replied. Treat the empty map as a reporting problem first, then as a radio problem.

## Quick triage for an empty network map

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Map is blank but devices show online in the Devices tab | Frontend MQTT topic mismatch or stale browser cache | Compare `mqtt.base_topic` in `configuration.yaml` with the frontend connection settings |
| Coordinator itself is missing from the map | Adapter not responding to topology requests or serial port lost | Check `zigbee2mqtt` logs for `Coordinator` errors and confirm the USB device path |
| Routers appear as isolated dots with no links | Routers are not responding to LQI requests, or the map was generated too quickly | Trigger a fresh map and watch logs for `requesting LQI` timeouts |
| Map loads once, then goes empty after a restart | State file or database mismatch after an upgrade | Inspect `data/database.db` and the `state` topic retained messages |
| Only battery devices are missing | End devices sleep and do not answer topology requests | Confirm the map is expected to show only coordinator and routers |

## Confirm what the map is actually asking for

Zigbee2MQTT builds the network map by asking the coordinator and routers for their neighbor tables and link quality. End devices are normally excluded because they sleep. If the coordinator and routers do not answer, the map is empty even though the network is working.

Start by checking the service state and the adapter path. On a typical Linux install:

```bash
# Check the service and recent logs
sudo systemctl status zigbee2mqtt
sudo journalctl -u zigbee2mqtt -n 200 --no-pager

# Confirm the adapter is present and note the stable path
ls -l /dev/serial/by-id/

# Watch live logs while you request a map
sudo journalctl -u zigbee2mqtt -f
```

In the logs, look for lines about the coordinator starting, `requesting LQI`, `Failed to request`, or serial errors such as `Error: No such file or directory`. If the coordinator never starts, fix that first using the steps in [Zigbee2MQTT Coordinator Not Found: Fix the USB Adapter Startup Error](/guides/zigbee2mqtt-pairing-help-zigbee2mqtt-coordinator-not-found-1794646048-3/).

Next, confirm the frontend is connected to the same MQTT broker and base topic that Zigbee2MQTT publishes to. Open `configuration.yaml` and check:

```yaml
mqtt:
  base_topic: zigbee2mqtt
  server: mqtt://192.168.1.10:1883
frontend:
  port: 8080
```

If the frontend runs in a separate container or behind a reverse proxy, verify it uses the same `base_topic`. A mismatch produces a blank map while device state still appears in MQTT. If broker connectivity is suspect, see [Zigbee2MQTT MQTT Connection Fails: Fix Broker Publishing](/guides/zigbee2mqtt-pairing-help-zigbee2mqtt-mqtt-connection-1794646052-4/).

Finally, reproduce the failure deliberately. Open the frontend, go to the Network Map tab, and click the map refresh control while watching the live log. A healthy request produces coordinator and router responses within a few seconds. If the log shows repeated timeouts, the radio path or router availability is the problem. If the log shows no request at all, the frontend or MQTT path is the problem.

## Repair steps that keep the network intact

Work from the least disruptive fix upward. Do not re-pair devices to fix a blank map.

1. Restart Zigbee2MQTT and wait for the coordinator to report ready before opening the map.
2. Clear the browser cache or open the frontend in a private window to rule out a stale map view.
3. Confirm the adapter path in `configuration.yaml` uses `/dev/serial/by-id/...` rather than a changing `/dev/ttyUSB0`.
4. Trigger a fresh map request and give routers up to a minute to respond.
5. If routers are missing, check that they are powered and in range. A router that dropped off the network will not answer topology requests; use [Zigbee2MQTT Router Not Joining: When the Network Map Stays Empty](/guides/zigbee2mqtt-pairing-help-zigbee2mqtt-router-not-joining-1794661267-3/) to bring it back.
6. If the coordinator answers but the map still fails, restart the Zigbee2MQTT add-on or container and retry once. Avoid repeated restarts during a map request.

Verification pass condition: the Network Map shows the coordinator and at least one router, with link lines between them, and the log records successful LQI responses without repeated timeout errors. If the coordinator appears but routers do not, the map is partially working and the remaining issue is router reachability, not the frontend.

Before changing configuration, back up the Zigbee2MQTT data directory. A safe procedure is:

```bash
# Stop the service, copy the data directory, then restart
sudo systemctl stop zigbee2mqtt
sudo cp -a /opt/zigbee2mqtt/data /opt/zigbee2mqtt/data.backup-$(date +%F)
sudo systemctl start zigbee2mqtt
```

If a change makes things worse, stop the service, restore the backup directory, and start again. Keep the backup until the map and device states are confirmed stable.

## When the map stays empty after basic repairs

If the coordinator and routers still do not appear, the problem may involve the adapter firmware, USB power, or a complex container and proxy setup. Check the adapter firmware version against the coordinator model, and test the adapter on a powered USB hub or a different port. For environments with multiple containers, reverse proxies, or remote brokers, the [diagnostic kit](/diagnostic-kit/) provides a structured way to capture logs and MQTT traffic. If you need help interpreting the results, you can [request a consultation](/#consult) without committing to a repair.

![Zigbee2MQTT dashboard showing a paired device and MQTT state](/images/service-detail-960.webp "Zigbee2MQTT device pairing verification")

## FAQ

### Why is the coordinator missing from the Zigbee2MQTT network map?
The coordinator is missing when the adapter does not answer topology requests. Check the serial path, service logs, and adapter power first. If the coordinator fails to start at all, the map cannot be built.

### Does an empty network map mean my devices are offline?
No. The map shows coordinator and router topology, not full device health. Devices can be online and publishing state while the map is blank. Check the Devices tab and MQTT state before assuming a radio failure.

### Why do routers show as dots with no links?
Routers that do not respond to LQI requests appear without links. Confirm each router is powered and joined, then request the map again. Sleeping end devices are not expected to appear.

### Can I fix an empty map by re-pairing devices?
Re-pairing is rarely necessary and can disrupt a working network. Fix the coordinator, MQTT topic, and router reachability first. Re-pair only if a specific device is confirmed missing from the network.
