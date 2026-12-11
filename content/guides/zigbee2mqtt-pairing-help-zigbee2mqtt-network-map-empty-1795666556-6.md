---
title: "Zigbee2MQTT Network Map Empty: Fix Missing Coordinator and Routers"
description: "Troubleshoot an empty Zigbee2MQTT network map when the coordinator and routers are missing, with checks, result interpretation, and a verification test."
seo_title: "Zigbee2MQTT Network Map Empty: Fix Missing Coordinator and Routers"
seo_description: "Troubleshoot an empty Zigbee2MQTT network map when the coordinator and routers are missing, with checks, result interpretation, and a verification test."
keywords:
  - "zigbee2mqtt network map empty"
date: 2026-12-11T11:15:03+08:00
publishDate: 2026-12-11T11:15:03+08:00
draft: false
categories:
  - "Smart Home"
category_slug: "smart-home"
---

You have Zigbee2MQTT running with a USB coordinator and a newly paired device, but when you open the network map it shows nothing at all.

## Check the coordinator connection first

Open the Zigbee2MQTT frontend and look at the top status bar. Confirm the coordinator is listed as online. If it shows offline or disconnected, the map cannot render because there is no root node. Check the USB cable and port, then restart Zigbee2MQTT. If the coordinator still does not appear, the map will stay blank regardless of your device.

## Confirm the map is actually enabled

In the frontend, open Settings and check that the network map feature is turned on. Some builds hide the map until it is enabled. After enabling it, reload the page. If the map panel appears but remains empty, continue below.

## Interpret what you see

An empty map with a green coordinator status usually means the map data has not been requested yet. Click the refresh or load map control and wait up to 30 seconds. If only the coordinator appears, your new device has not joined as a router or is out of range. If nothing appears after a refresh, the frontend may be caching stale data; clear the browser cache and reload.

## Verification test

Power cycle the coordinator, wait for Zigbee2MQTT to reconnect, then open the map and refresh. A working setup shows the coordinator as the central node. Pair one router nearby and refresh again; the router should appear connected. If the map remains empty, this is a **zigbee2mqtt network map empty** condition that needs deeper log inspection.

## Rollback and recovery

If you changed configuration before the map broke, restore your previous configuration.yaml and restart. Keep a backup so you can revert cleanly.

![Zigbee2MQTT dashboard showing a paired device and MQTT state](/images/service-detail-960.webp "Zigbee2MQTT device pairing verification")

If these steps do not restore the map, [ask for help](/#consult) with your logs and coordinator model.
