---
title: "Zigbee2MQTT Message Not Published: Fix Broker Connection Before Diagnosis"
description: "Troubleshoot Zigbee2MQTT message not published errors when the broker connection fails. Learn specific checks, verification tests, and recovery steps."
seo_title: "Zigbee2MQTT Message Not Published: Fix Broker Connection"
seo_description: "Troubleshoot Zigbee2MQTT message not published errors when the broker connection fails. Learn specific checks, verification tests, and recovery steps."
keywords:
  - "zigbee2mqtt message not published"
date: 2026-12-01T09:16:15+08:00
publishDate: 2026-12-01T09:16:15+08:00
draft: false
categories:
  - "Smart Home"
category_slug: "smart-home"
---

You have a new Zigbee device paired, but Zigbee2MQTT cannot publish to the broker and entities stay unavailable, leaving you stuck at the mqtt connection fails step.

## Check the Broker Connection Settings

Open your Zigbee2MQTT configuration file (usually `configuration.yaml`) and verify the `mqtt` section. The `server` value must match your broker's address exactly, including protocol and port. For a local Mosquitto broker, it should look like `mqtt://localhost:1883` or `mqtt://127.0.0.1:1883`. If you use a username and password, confirm they are correct and that the broker allows connections from the Zigbee2MQTT host. A single typo here prevents any message from being published.

## Interpret the Logs

Restart Zigbee2MQTT and watch the log output. If you see `MQTT connect error` or `Connection refused`, the broker is unreachable or rejecting the connection. If you see `Not authorized`, your credentials are wrong. If the log shows `Connected to MQTT server` but entities remain unavailable, the problem is likely device-specific, not the broker. In that case, the **zigbee2mqtt message not published** symptom points to a device that has not completed pairing or is out of range.

## Verification Test

From the Zigbee2MQTT host, run `mosquitto_sub -h localhost -t 'zigbee2mqtt/#' -v` in a terminal. Then trigger a device action (e.g., press a button). If you see messages appear, the broker connection is working and the issue is elsewhere. If nothing appears, the connection is still failing.

## Rollback and Recovery

If you recently changed broker settings, revert to the last working configuration and restart Zigbee2MQTT. If the connection still fails, stop Zigbee2MQTT, verify the broker is running with `systemctl status mosquitto`, and check firewall rules on port 1883. For persistent issues,

![Zigbee2MQTT dashboard showing a paired device and MQTT state](/images/service-detail-960.webp "Zigbee2MQTT device pairing verification")

[Ask for help](/#consult) with your logs and configuration.
