---
title: "Zigbee2MQTT Network Map Empty: Why the Coordinator and Routers Do Not Appear"
description: "Troubleshoot an empty Zigbee2MQTT network map when the coordinator or routers are missing. Check MQTT topics, frontend cache, and coordinator link, then verify with a test."
seo_title: "Zigbee2MQTT Network Map Empty: Why the Coordinator and Routers Do Not Appear"
seo_description: "Troubleshoot an empty Zigbee2MQTT network map when the coordinator or routers are missing. Check MQTT topics, frontend cache, and coordinator link, then verify with a test."
keywords:
  - "zigbee2mqtt network map empty"
date: 2026-11-29T11:13:27+08:00
lastmod: 2026-11-29T21:24:25+08:00
publishDate: 2026-11-29T11:13:27+08:00
draft: false
categories:
  - "Smart Home"
category_slug: "smart-home"
---

You are running Zigbee2MQTT with a USB coordinator and a new Zigbee device, and the network map is empty before you can complete a controlled diagnosis.

## Confirm the map data source

Open the Zigbee2MQTT frontend and go to the Network tab. An empty map usually means the frontend received no topology payload, not that your mesh has no routers. In the Zigbee2MQTT log, look for lines containing `networkmap` or `topology`. If you see `MQTT publish` for `zigbee2mqtt/bridge/response/networkmap` with a payload, the coordinator is responding and the issue is display-side. If there is no such line, the request never reached the coordinator.

## Check the coordinator link and MQTT path

Verify the USB coordinator is detected: the log should show the adapter type and a successful `Coordinator started` message. Then confirm the MQTT broker connection is active; a dropped broker stops the frontend from receiving map data even though devices still work. Restart Zigbee2MQTT once and request the map again. If the log still shows no networkmap response, the coordinator may be unresponsive.

## Verification test

After restarting, open the Network tab and click the refresh control. A 30-second wait is not a universal timeout: on a large mesh, the documented scan can take about two minutes. While waiting, check three separate things rather than refreshing repeatedly: the request was sent, the MQTT broker/connection is active, and a scan is already in progress. If the map remains blank after the scan interval and devices still report state, clear the browser cache or open the frontend in a private window and retry once.

## Rollback and recovery

If a recent configuration change preceded the empty map, restore your previous `configuration.yaml` backup and restart. This returns the coordinator to a known state without unpairing devices. If the map is still empty after these checks, this is a **zigbee2mqtt network map empty** condition that needs log-level review.

![Zigbee2MQTT dashboard showing a paired device and MQTT state](/images/service-detail-960.webp "Zigbee2MQTT device pairing verification")

[Ask for help](/#consult) with your log excerpt and adapter model.
