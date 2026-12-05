---
title: "Why Your Zigbee2MQTT Network Map Is Empty and How to Fix It"
description: "Troubleshoot an empty Zigbee2MQTT network map when the coordinator and routers are missing. Follow step-by-step checks to restore the map."
seo_title: "Why Your Zigbee2MQTT Network Map Is Empty and How to Fix It"
seo_description: "Troubleshoot an empty Zigbee2MQTT network map when the coordinator and routers are missing. Follow step-by-step checks to restore the map."
keywords:
  - "zigbee2mqtt network map empty"
date: 2026-12-05T09:16:14+08:00
publishDate: 2026-12-05T09:16:14+08:00
draft: false
categories:
  - "Smart Home"
category_slug: "smart-home"
---

You have a USB coordinator and a new Zigbee device, but when you open the network map, it shows nothing—no coordinator, no routers—leaving you stuck before you can diagnose further.

## Check the Coordinator Connection

First, confirm the coordinator is recognized. In Zigbee2MQTT logs, look for a line like `Coordinator firmware version: ...` and `Zigbee2MQTT started`. If you see `Error: Failed to connect to the adapter`, the USB device is not detected. Unplug and replug the coordinator, try a different USB port (avoid hubs), and verify the port in `configuration.yaml` matches your system (e.g., `/dev/ttyACM0`). Restart Zigbee2MQTT and check the logs again.

## Verify Network Map Settings

Open the frontend and go to Settings > Network Map. Ensure the map is not filtered to hide the coordinator. If the map loads but remains blank, the issue is likely that no devices have reported recently. Trigger a device by pressing its pairing button once (without permit join) to generate traffic, then refresh the map.

## Test with a Known Router

If you have a mains-powered Zigbee router (e.g., a smart plug), pair it and place it near the coordinator. After pairing, wait two minutes, then open the network map. A working map should show the coordinator in the center and the router connected. If the router appears but the coordinator does not, the coordinator's network address may be misconfigured—check `pan_id` and `ext_pan_id` in `configuration.yaml` for conflicts.

## Rollback and Recovery

If you recently changed `configuration.yaml`, restore the previous version and restart. As a last resort, stop Zigbee2MQTT, back up `database.db`, and remove it to force a fresh network scan; you will need to re-pair devices.

If the map stays blank after these steps, the issue may be deeper.

![Zigbee2MQTT dashboard showing a paired device and MQTT state](/images/service-detail-960.webp "Zigbee2MQTT device pairing verification")

[Ask for help](/#consult) with your logs and configuration.

A **zigbee2mqtt network map empty** result often means the coordinator is not communicating; verifying the USB connection and logs is the fastest path to recovery.
