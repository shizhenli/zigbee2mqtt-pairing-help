---
title: "Zigbee2MQTT Network Map Empty: When the Coordinator and Routers Do Not Appear"
description: "Troubleshoot a Zigbee2MQTT network map that shows no coordinator or routers. Check the frontend, coordinator link, and map generation, then verify with a fresh device interview."
seo_title: "Fix an Empty Zigbee2MQTT Network Map After Adding a New Device"
seo_description: "Troubleshoot a Zigbee2MQTT network map that shows no coordinator or routers. Check the frontend, coordinator link, and map generation, then verify with a fresh device interview."
keywords:
  - "zigbee2mqtt network map empty"
date: 2026-12-17T09:16:54+08:00
publishDate: 2026-12-17T09:16:54+08:00
draft: false
categories:
  - "Smart Home"
category_slug: "smart-home"
---

**zigbee2mqtt network map empty**. You are running Zigbee2MQTT with a USB coordinator, just added a new Zigbee device, and the network map shows no coordinator or routers at all.

## Check the map page itself

Open the Zigbee2MQTT frontend and select the Network tab. If the canvas is blank, first confirm you are looking at the map view, not the device list. Then click the map refresh or generate control once. A map that stays empty after a manual refresh is not a rendering delay.

## Confirm the coordinator is online

In the frontend, open Settings and check the coordinator line under the adapter section. It should show a connected state and a firmware version. If it shows disconnected or an error, the map cannot draw because there is no coordinator node to anchor it. Restart Zigbee2MQTT and watch the log for the adapter opening message. A successful start ends with the coordinator ready line.

## Interpret what you see

If the coordinator appears but no routers do, the map is only partially empty; give routers time to report and refresh again. If nothing appears, including the coordinator, treat it as a data-source problem rather than a device problem. Check that the frontend is connected to the same MQTT broker and base topic as the service, because a mismatched topic shows an empty map even when the network is healthy.

## Verification test

Remove and re-add the new device with permit join enabled, then refresh the map. You should now see the coordinator and at least one router or the new device linked to it. If the map remains blank, note the exact log lines around startup and map generation.

## Rollback and recovery

If a recent configuration change preceded the empty map, restore the previous configuration file and restart. Keep the coordinator on a short USB extension cable, away from the host port, to avoid link instability.

![Zigbee2MQTT dashboard showing a paired device and MQTT state](/images/service-detail-960.webp "Zigbee2MQTT device pairing verification")

If these checks leave the map empty, [Ask for help](/#consult) with your log excerpt and coordinator model.
