---
title: "Zigbee2MQTT Message Not Published: Trace the Broken Publish Path"
description: "Trace why Zigbee2MQTT stops publishing state to MQTT: check broker auth, topic config, and logs, then repair and verify with a rollback plan."
seo_title: "Zigbee2MQTT Message Not Published: Broker Publish Path Fix"
seo_description: "Trace why Zigbee2MQTT stops publishing state to MQTT: check broker auth, topic config, and logs, then repair and verify with a rollback plan."
keywords:
  - "zigbee2mqtt message not published"
date: "2026-11-16T09:13:01+08:00"
publishDate: "2026-11-16T09:13:01+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Smart Home"
category_slug: "smart-home"
---

When Zigbee2MQTT shows a paired device but the broker never receives its state, the symptom is usually described as **zigbee2mqtt message not published**. In most cases the device and coordinator are fine; the break is between Zigbee2MQTT and the broker — a rejected connection, a wrong `mqtt` block in `configuration.yaml`, or a publish that fails silently after a reconnect. This guide walks the publish path from device report to broker topic so you can find the break and fix it without re-pairing anything.

## Quick triage: match the signal to the likely break

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Web UI shows device state, `mosquitto_sub` shows nothing | Broker auth or topic prefix mismatch | `mqtt` block in `configuration.yaml` vs broker credentials |
| Log shows `MQTT publish` errors or `Connection refused` | Broker down, wrong port, or ACL rejection | `journalctl -u mosquitto` and Zigbee2MQTT log |
| State publishes once after restart, then stops | Reconnect loop or duplicate client ID kicking the session | Broker log for repeated connect/disconnect from same client ID |
| Only some devices stop publishing | Device-specific `friendly_name` or `retain`/`availability` config | Per-device entry in `configuration.yaml` and `database.db` |
| Broker receives messages but Home Assistant does not update | Discovery topic or `homeassistant` prefix mismatch | MQTT integration settings and discovery topic in Zigbee2MQTT |

## Where the publish path actually breaks

Zigbee2MQTT has three stages: the coordinator receives a Zigbee report, the device state is updated in memory, and the MQTT client publishes to a topic. The web UI reads from memory, so a device can look healthy there while nothing reaches the broker. That gap is the diagnostic clue — if the UI updates but `mosquitto_sub` stays silent, the fault is in the MQTT client or broker, not the Zigbee radio.

Start by confirming the broker is reachable and the credentials work independently of Zigbee2MQTT:

```bash
# Confirm broker is listening and accepts the configured user
mosquitto_sub -h 127.0.0.1 -p 1883 -u zigbee2mqtt -P 'yourpassword' -t '#' -v

# Watch Zigbee2MQTT logs for publish errors
journalctl -u zigbee2mqtt -f --no-pager | grep -iE 'mqtt|publish|error|refused'

# If running in Docker
 docker logs -f zigbee2mqtt 2>&1 | grep -iE 'mqtt|publish|error'
```

If `mosquitto_sub` connects and shows other topics but not Zigbee2MQTT's, the client is not publishing. If it refuses the connection, fix broker auth first — that is covered in [Zigbee2MQTT MQTT Connection Fails: Fix Broker Publishing](/guides/zigbee2mqtt-pairing-help-zigbee2mqtt-mqtt-connection-1794646052-4/).

Next, inspect the `mqtt` block in `/opt/zigbee2mqtt/data/configuration.yaml` (or the path your install uses). Common breaks:

- `server` points to `localhost` inside a container where the broker is on the host — use the host IP or service name.
- `user`/`password` mismatch after a broker password change.
- `base_topic` changed, so messages publish under a topic your subscriber is not watching.
- `client_id` duplicated across two Zigbee2MQTT instances, causing the broker to kick one session repeatedly.

Reproduce the failure deliberately: stop Zigbee2MQTT, start `mosquitto_sub -t '#' -v`, then start Zigbee2MQTT and watch the first 30 seconds. A clean start publishes `zigbee2mqtt/bridge/state` and `zigbee2mqtt/bridge/info`. If those never appear, the client never connected. If they appear and then stop, you are looking at a reconnect or duplicate-client problem.

## Safe repair steps and verification

Back up before changing anything:

```bash
cp /opt/zigbee2mqtt/data/configuration.yaml /opt/zigbee2mqtt/data/configuration.yaml.bak
cp /opt/zigbee2mqtt/data/database.db /opt/zigbee2mqtt/data/database.db.bak
```

Then apply one change at a time:

1. Correct the `mqtt.server`, `user`, and `password` values. Use the broker's actual host and port.
2. Set a unique `client_id` per instance, or remove it and let the client generate one.
3. Confirm `base_topic` matches what your subscriber and Home Assistant expect.
4. Restart Zigbee2MQTT and watch the log for a successful `Connected to MQTT server` line.

Verification pass condition: with `mosquitto_sub -t '#' -v` running, toggle a device (press a button or change a sensor) and confirm a message appears under `zigbee2mqtt/<friendly_name>` within a few seconds, and that `zigbee2mqtt/bridge/state` shows `online`. If both hold, the publish path is restored.

If the device still does not report after the broker path is fixed, the problem has moved back to the Zigbee side. Check [Zigbee2MQTT Device Not Responding After Pairing: A Step-by-Step Fix](/guides/zigbee2mqtt-pairing-help-zigbee2mqtt-device-not-responding-1794646044-2/) and [Zigbee2MQTT Device Offline After Pairing: Diagnose the Drop-Off](/guides/zigbee2mqtt-pairing-help-zigbee2mqtt-device-offline-1794646056-5/) before touching the pairing again.

Rollback: stop Zigbee2MQTT, restore the `.bak` files, restart, and confirm the previous behavior returns. Keep the backup until you have seen at least one successful publish cycle.

![Zigbee2MQTT dashboard showing a paired device and MQTT state](/images/service-detail-960.webp "Zigbee2MQTT device pairing verification")

## FAQ

### Why does Zigbee2MQTT show device state in the UI but publish nothing to MQTT?
The UI reads from Zigbee2MQTT's in-memory state, which is updated as soon as the coordinator receives a report. Publishing is a separate step through the MQTT client. If the client is disconnected, misconfigured, or rejected by the broker, the UI still updates while the broker sees nothing. Check the `mqtt` block and the broker log first.

### Can a duplicate client ID stop messages from being published?
Yes. If two clients connect with the same `client_id`, the broker disconnects one of them, often in a loop. The symptom is messages that publish briefly after a restart and then stop. Give each instance a unique client ID or remove the setting so the library generates one.

### Does changing `base_topic` break existing Home Assistant entities?
It can. Home Assistant subscribes to topics derived from the base topic and discovery prefix. If you change `base_topic`, update the MQTT integration or re-run discovery so entities point at the new topics. Verify with `mosquitto_sub` before assuming the device is at fault.

### How do I confirm the broker is rejecting the connection rather than the device failing?
Run `mosquitto_sub` with the same credentials Zigbee2MQTT uses. If the subscriber is refused, the broker is rejecting auth or ACLs and the device is irrelevant. If the subscriber connects but Zigbee2MQTT's topics never appear, the fault is in Zigbee2MQTT's client configuration.

## When the simple checks are not enough

If you have verified broker auth, topic configuration, and client IDs and messages still do not publish, the environment is likely the variable — container networking, TLS, ACLs, or a broker behind a reverse proxy. The [diagnostic kit](/diagnostic-kit/) covers structured capture for those setups. If you would rather walk through it with someone, you can [book a consultation](/#consult) and bring your logs and `configuration.yaml`.

For related pairing and mesh issues, see [Zigbee2MQTT Permit Join: Why Your New Device Never Appears](/guides/zigbee2mqtt-pairing-help-zigbee2mqtt-permit-join-1794646040-1/) and [Zigbee2MQTT Network Map Empty: Why the Coordinator and Routers Don't Appear](/guides/zigbee2mqtt-pairing-help-zigbee2mqtt-network-map-empty-1794661259-1/).
