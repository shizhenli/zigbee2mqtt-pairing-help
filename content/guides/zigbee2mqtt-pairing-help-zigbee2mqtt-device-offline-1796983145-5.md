---
title: "Zigbee2MQTT Device Offline After Restart: Check the Coordinator's USB Path"
description: "All entities unavailable after a Zigbee2MQTT or broker restart? Check the coordinator's USB path, confirm the serial connection, and verify device availability with a controlled test."
seo_title: "Zigbee2MQTT Device Offline After Restart: Fix the USB Path"
seo_description: "All entities unavailable after a Zigbee2MQTT or broker restart? Check the coordinator's USB path, confirm the serial connection, and verify device availability with a controlled test."
keywords:
  - "zigbee2mqtt device offline"
date: 2026-12-16T09:16:58+08:00
publishDate: 2026-12-16T09:16:58+08:00
draft: false
categories:
  - "Smart Home"
category_slug: "smart-home"
---

You restarted Zigbee2MQTT or the broker, and now every entity shows unavailable, leaving you with a **zigbee2mqtt device offline** situation before you have run a proper diagnosis.

## Check the coordinator connection first

Open the Zigbee2MQTT log and look for the serial port line near startup. A healthy start names the adapter and reports the coordinator firmware version. If you see "Error: No such file or directory" or a permission error, the service came back before the USB coordinator was ready, or the port name changed. Run ls -l /dev/serial/by-id/ and compare the path with the serial port in configuration.yaml. A mismatch means the service is pointing at a stale path; correct it and restart.

## Confirm the broker link

In the log, find the MQTT connection message. "Connected to MQTT server" means the broker link is fine and the problem is local to the coordinator. Repeated reconnect attempts point to the broker instead, so check that the broker container or service is running and reachable on its port.

## Verification test

After fixing the path, restart Zigbee2MQTT once and watch the log until the coordinator reports ready. Then power-cycle one known device and confirm its state updates in the UI within a minute. If that device returns, the restart issue is resolved.

## Rollback note

If the log still fails at the serial stage, restore your previous configuration.yaml from backup and restart, so you keep a working baseline while you investigate.

![Zigbee2MQTT dashboard showing a paired device and MQTT state](/images/service-detail-960.webp "Zigbee2MQTT device pairing verification")

If the coordinator never appears, [Ask for help](/#consult) with the startup log attached.
