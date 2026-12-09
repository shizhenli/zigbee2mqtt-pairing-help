---
title: "Zigbee2MQTT MQTT Connection Fails: Publish Test and Recovery"
description: "Troubleshoot Zigbee2MQTT MQTT connection failures with a USB coordinator and new device. Check broker credentials, verify publishing, and recover safely."
seo_title: "Zigbee2MQTT MQTT Connection Fails: Publish Test and Recovery"
seo_description: "Troubleshoot Zigbee2MQTT MQTT connection failures with a USB coordinator and new device. Check broker credentials, verify publishing, and recover safely."
keywords:
  - "zigbee2mqtt mqtt connection"
date: 2026-12-09T11:15:58+08:00
publishDate: 2026-12-09T11:15:58+08:00
draft: false
categories:
  - "Smart Home"
category_slug: "smart-home"
---

You have a USB coordinator and a newly paired Zigbee device, but Zigbee2MQTT stops at the mqtt connection fails step and entities remain unavailable.

![Zigbee2MQTT dashboard showing a paired device and MQTT state](/images/service-detail-960.webp "Zigbee2MQTT device pairing verification")

## Check the broker handshake
Open your Zigbee2MQTT configuration and confirm the mqtt server address, port, username, and password exactly match your broker. A single typo in the password or a wrong port will prevent publishing. Restart Zigbee2MQTT, then read the log. If you see connection refused, the broker is not listening on that port. If you see not authorized, the credentials are wrong. If you see timeout, the host or firewall is blocking the path. Do not change device pairing settings yet; this is a broker reachability problem.

## Verify with a publish test
From the broker host, subscribe to zigbee2mqtt/bridge/state. Restart Zigbee2MQTT and watch for an online message. If it arrives, the connection works and your device entities should update. If nothing arrives, publish a test message to zigbee2mqtt/bridge/request/permit_join with an empty payload from your MQTT client. No response confirms the broker is not accepting Zigbee2MQTT traffic. Check that the broker allows anonymous connections or that the configured user has publish and subscribe rights to the zigbee2mqtt topic tree.

## Recover safely
If you changed credentials or ports, revert to the last working configuration and restart. Keep a copy of the working configuration before further edits. If the broker was restarted, wait for it to finish loading before starting Zigbee2MQTT. For persistent **zigbee2mqtt mqtt connection** failures after these checks, [ask for help](/#consult) with your log excerpt and broker settings.
