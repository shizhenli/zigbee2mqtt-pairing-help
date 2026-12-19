---
title: "Zigbee2MQTT Connects to Broker but Never Publishes State"
description: "Trace why Zigbee2MQTT connects to MQTT yet publishes nothing: check broker auth, base topic, retained flags, and logs, then verify and roll back safely."
seo_title: "Zigbee2MQTT MQTT Connection: Broker Auth and Publish Fixes"
seo_description: "Trace why Zigbee2MQTT connects to MQTT yet publishes nothing: check broker auth, base topic, retained flags, and logs, then verify and roll back safely."
keywords:
  - "zigbee2mqtt mqtt connection"
date: "2026-11-14T20:04:28+08:00"
publishDate: "2026-11-14T20:04:28+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Smart Home"
category_slug: "smart-home"
---

Zigbee2MQTT starts, the log shows a connection to the broker, and yet no device state appears in your MQTT client or dashboard. The most common root cause is a mismatch between the broker settings Zigbee2MQTT is actually using and the ones you believe it is using, usually a wrong `mqtt.server`, a rejected username or password, or a `base_topic` that does not match what your subscriber listens on. This guide walks through confirming the **zigbee2mqtt mqtt connection** before changing anything else.

## Quick triage: match the symptom to the layer

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Log shows `Connection refused` or `ECONNREFUSED` | Broker not listening on that host/port, or wrong port | `ss -ltnp \| grep 1883` on the broker host; confirm `mqtt.server` in `configuration.yaml` |
| Log shows `Not authorized` or `Bad username or password` | Credentials rejected by the broker | Compare `mqtt.user` and `mqtt.password` with the broker's password file or ACL |
| Connection succeeds, but no topics appear | Wrong `base_topic`, or subscriber on a different topic | Subscribe with `mosquitto_sub -t '#' -v` and watch for `zigbee2mqtt/bridge/state` |
| State appears once, then stops after a restart | Retained messages disabled or cleared, or duplicate instance | Check `mqtt.retain`, and confirm only one Zigbee2MQTT process is running |
| Devices pair but nothing publishes | Coordinator fine, publish path broken | Review the log for `MQTT publish` lines and check broker ACL write permissions |

## Confirm what Zigbee2MQTT is actually configured to use

Before touching the broker, read the effective configuration. Zigbee2MQTT reads `configuration.yaml` from its data directory, which depends on how you installed it:

- Docker: the mounted volume, commonly `/opt/zigbee2mqtt/data/configuration.yaml`
- Home Assistant add-on: the add-on configuration panel, stored under `/addon_configs/` or `/config/zigbee2mqtt/`
- Bare-metal or npm install: the `data` folder inside the install path, for example `/opt/zigbee2mqtt/data/configuration.yaml`

Open the file and check the `mqtt` block:

```yaml
mqtt:
  base_topic: zigbee2mqtt
  server: mqtt://192.168.1.10:1883
  user: z2m
  password: your-password
  retain: true
```

Three fields cause most failures: `server` (protocol, host, port), `user`/`password`, and `base_topic`. If you use TLS, the scheme must be `mqtts://` and the port usually `8883`. If you use a WebSocket bridge, it is `ws://` or `wss://` on the broker's WebSocket port, not `1883`.

Next, check the log. Zigbee2MQTT logs to stdout in Docker (`docker logs -f zigbee2mqtt`) and to `log/` inside the data directory for file logging. Look for lines containing `MQTT`, `Connecting`, `Connected`, or `publish`. A successful connection line followed by silence usually means the publish path or topic is wrong, not the transport.

## Reproduce the failure outside Zigbee2MQTT

Isolating the broker removes guesswork. From the machine running Zigbee2MQTT, subscribe to everything and watch:

```bash
mosquitto_sub -h 192.168.1.10 -p 1883 -u z2m -P 'your-password' -t '#' -v
```

Restart Zigbee2MQTT and watch the output. You should see at least `zigbee2mqtt/bridge/state` with a payload of `online`. If you see nothing, the broker is not receiving publishes from Zigbee2MQTT, or the credentials lack write access. If you see `online` but no device topics, the issue is device-side, not MQTT; see [Zigbee2MQTT Device Not Responding After Pairing: A Step-by-Step Fix](/guides/zigbee2mqtt-pairing-help-zigbee2mqtt-device-not-responding-1794646044-2/) for that path.

If the subscribe command itself fails with `Connection Refused`, the broker is not reachable on that host and port. Confirm it is listening:

```bash
ss -ltnp | grep -E '1883|8883'
```

If the broker is in Docker, check that the port is published (`-p 1883:1883`) and that the container is running. If the broker is on another host, confirm no firewall rule blocks the port.

## Safe repair steps

1. Back up the current configuration before editing:

```bash
cp /opt/zigbee2mqtt/data/configuration.yaml /opt/zigbee2mqtt/data/configuration.yaml.bak
```

2. Correct the `mqtt` block. Use the exact host, port, and credentials the broker expects. If the broker uses an ACL, confirm the user has both read and write permission on `zigbee2mqtt/#`.

3. Restart Zigbee2MQTT and watch the log for the connection and first publish lines.

4. If the connection succeeds but topics are missing, confirm `base_topic` matches your subscriber. A subscriber listening on `homeassistant/#` will not see `zigbee2mqtt/#`.

5. If state appears once and then stops, check for a second Zigbee2MQTT instance using the same `base_topic`. Two instances will overwrite each other and produce confusing, intermittent results.

## Verification pass condition

You are done when all of the following are true:

- The log shows a successful MQTT connection with no auth errors.
- `mosquitto_sub -t 'zigbee2mqtt/#' -v` shows `zigbee2mqtt/bridge/state` as `online`.
- At least one paired device publishes a state topic, for example `zigbee2mqtt/living_room_sensor`.
- After a full restart, the same topics reappear without manual intervention.

If the bridge state is `online` but device topics are absent, the MQTT layer is healthy and the problem is elsewhere. Check [Zigbee2MQTT Device Offline After Pairing: Diagnose the Drop-Off](/guides/zigbee2mqtt-pairing-help-zigbee2mqtt-device-offline-1794646056-5/) and [Zigbee2MQTT Message Not Published: When the Broker Connection Fails](/guides/zigbee2mqtt-pairing-help-zigbee2mqtt-message-not-published-1794661271-4/) for the next layer.

## Rollback procedure

If the change makes things worse, restore the backup and restart:

```bash
cp /opt/zigbee2mqtt/data/configuration.yaml.bak /opt/zigbee2mqtt/data/configuration.yaml
docker restart zigbee2mqtt
```

For the Home Assistant add-on, restore the previous add-on configuration from the add-on's configuration panel and restart the add-on. Keep the backup until you have confirmed the verification pass condition.

## FAQ

### Why does Zigbee2MQTT connect but publish nothing?

A successful connection only proves the transport works. Publishing requires a valid `base_topic`, broker write permission for that user, and at least one paired device. Check the log for `MQTT publish` lines; if none appear, the publish path or ACL is the problem.

### What is the correct `mqtt.server` format?

Use the full URL with scheme and port, for example `mqtt://192.168.1.10:1883`. For TLS use `mqtts://host:8883`. A bare hostname without a scheme is a common cause of connection failures.

### Why do topics disappear after a restart?

If `mqtt.retain` is false, the broker drops retained state when the client disconnects. Set `retain: true` if you rely on retained topics, and confirm only one Zigbee2MQTT instance is running against the same `base_topic`.

### Can a wrong `base_topic` look like a connection failure?

The connection succeeds, but your subscriber sees nothing because it listens on a different prefix. Subscribe to `#` to see all topics, then align `base_topic` with your subscriber.

![Zigbee2MQTT dashboard showing a paired device and MQTT state](/images/service-detail-960.webp "Zigbee2MQTT device pairing verification")

If the broker, coordinator, and device layers all check out but the problem persists, the [diagnostic kit](/diagnostic-kit/) covers multi-host and containerized setups. For hands-on help, you can [book a consultation](/#consult).
