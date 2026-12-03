---
title: "Zigbee2MQTT MQTT Connection Failed: Diagnose and Restore Publishing"
description: "Troubleshoot Zigbee2MQTT MQTT connection failures with a USB coordinator and new device. Check broker settings, verify publishing, and recover quickly."
seo_title: "Zigbee2MQTT MQTT Connection Failed: Diagnose and Restore Publishing"
seo_description: "Troubleshoot Zigbee2MQTT MQTT connection failures with a USB coordinator and new device. Check broker settings, verify publishing, and recover quickly."
keywords:
  - "zigbee2mqtt mqtt connection failed"
date: 2026-11-29T09:13:20+08:00
publishDate: 2026-11-29T09:13:20+08:00
draft: false
categories:
  - "Smart Home"
category_slug: "smart-home"
---

You've paired a new Zigbee device with your USB coordinator, but Zigbee2MQTT reports that the MQTT connection failed and entities stay unavailable.

## Check Broker Reachability and Credentials

First, confirm the broker is running and reachable from the Zigbee2MQTT host. On the same machine, run `nc -zv <broker-ip> 1883` (or 8883 for TLS). A successful connection prints 'succeeded'; 'refused' means the broker is down or blocked by a firewall. Next, open your Zigbee2MQTT `configuration.yaml` and inspect the `mqtt` section: `server`, `user`, `password`, and `base_topic`. A wrong `base_topic` won't stop the connection, but wrong credentials will. If you use TLS, ensure `ca`, `cert`, and `key` paths are correct and readable by the Zigbee2MQTT user.

## Interpret the Logs

Restart Zigbee2MQTT and watch the log. 'Connection refused' points to the broker or port; 'Not authorized' means bad credentials; 'ECONNREFUSED' often indicates the broker isn't listening on that interface. If you see repeated reconnects, the broker may be rejecting the client ID—set a unique `client_id` under `mqtt`.

## Verification Test

After correcting the setting, restart Zigbee2MQTT. In the log, look for 'Connected to MQTT server'. Then publish a test message from the broker side: `mosquitto_pub -h <broker-ip> -t zigbee2mqtt/bridge/state -m online`. In Zigbee2MQTT's frontend, the bridge state should show online, and your new device's entities should become available within a minute. If they remain unavailable, the **zigbee2mqtt mqtt connection failed** condition is still active—recheck the exact error line.

## Rollback and Recovery

If a recent configuration change caused the failure, restore the previous `configuration.yaml` from backup and restart. Keep a copy of the working file before editing. If the issue persists after these checks, [ask for help](/#consult) with your log excerpt and configuration details.

![Zigbee2MQTT dashboard showing a paired device and MQTT state](/images/service-detail-960.webp "Zigbee2MQTT device pairing verification")
