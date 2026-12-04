---
title: "Zigbee2MQTT MQTT Connection Failed: When Publishing to the Broker Stops"
description: "Troubleshoot Zigbee2MQTT MQTT connection failures when publishing to the broker stops and entities stay unavailable. Step-by-step checks and verification."
seo_title: "Zigbee2MQTT MQTT Connection Failed: Fix Broker Publishing"
seo_description: "Troubleshoot Zigbee2MQTT MQTT connection failures when publishing to the broker stops and entities stay unavailable. Step-by-step checks and verification."
keywords:
  - "zigbee2mqtt mqtt connection failed"
date: 2026-12-04T11:16:22+08:00
publishDate: 2026-12-04T11:16:22+08:00
draft: false
categories:
  - "Smart Home"
category_slug: "smart-home"
---

You've paired a new Zigbee device, but Zigbee2MQTT can't publish to the broker, so entities remain unavailable.

## Check the Broker Address and Port

Open your Zigbee2MQTT configuration (usually `configuration.yaml`). Under `mqtt`, verify `server` points to the correct broker IP and port (default `1883`). A common mistake is using `localhost` when Zigbee2MQTT runs in Docker; use the host IP or service name instead. If the address is wrong, Zigbee2MQTT will log connection refused or timeout errors.

## Verify Credentials and Access

Check `user` and `password` under `mqtt`. Test them with an MQTT client like `mosquitto_sub -h <broker> -u <user> -P <pass> -t '#'`. If that fails, the broker is rejecting authentication. Also confirm the broker allows connections from the Zigbee2MQTT host (firewall, bind address).

## Inspect Zigbee2MQTT Logs

Restart Zigbee2MQTT and watch the log. Look for lines like `MQTT connection failed` or `Not connected to MQTT server`. If you see `Connection refused`, the broker isn't reachable; if `Not authorized`, credentials are wrong. This is the **zigbee2mqtt mqtt connection failed** symptom in its clearest form.

## Verification Test

After correcting the configuration, restart Zigbee2MQTT. In the log, confirm `Connected to MQTT server`. Then publish a test message to `zigbee2mqtt/bridge/state` and check that entities update. If entities remain unavailable, the connection is still failing.

## Rollback and Recovery

If changes break startup, restore your previous `configuration.yaml` from backup and restart. Keep a known-good copy before editing.

![Zigbee2MQTT dashboard showing a paired device and MQTT state](/images/service-detail-960.webp "Zigbee2MQTT device pairing verification")

If the issue persists after these checks, [ask for help](/#consult) with your log excerpt and configuration.
