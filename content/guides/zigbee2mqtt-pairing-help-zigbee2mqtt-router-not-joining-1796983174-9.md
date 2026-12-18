---
title: "Zigbee2MQTT Network Map Empty: Why Your New Router Won't Join"
description: "Troubleshoot an empty Zigbee2MQTT network map when a new router won't join. Check coordinator link, permit join, and router mode, then verify with a map refresh."
seo_title: "Fix: Zigbee2MQTT Router Not Joining and Empty Network Map"
seo_description: "Troubleshoot an empty Zigbee2MQTT network map when a new router won't join. Check coordinator link, permit join, and router mode, then verify with a map refresh."
keywords:
  - "zigbee2mqtt router not joining"
date: 2026-12-18T09:17:01+08:00
publishDate: 2026-12-18T09:17:01+08:00
draft: false
categories:
  - "Smart Home"
category_slug: "smart-home"
---

You added a new Zigbee router, but Zigbee2MQTT's network map shows neither the coordinator nor any routers, leaving you stuck before you can diagnose the join.

## Confirm the coordinator is actually online

Open the Zigbee2MQTT frontend and check the coordinator status. In Settings > About, the coordinator type and firmware should be listed. If the coordinator is missing or the log shows a startup error, the map cannot render anything. Restart Zigbee2MQTT and watch the log for "Coordinator firmware" or "zigbee-herdsman" startup lines. If those never appear, fix the USB adapter connection first; the router join is a secondary symptom.

## Check permit join and router mode

With the coordinator online, enable permit join for at least 180 seconds. Then confirm the device is in router mode, not end-device mode. Many routers require a button hold or a specific power-on sequence; check the device manual. While permit join is active, watch the Zigbee2MQTT log for incoming device announcements. No log entries at all means the device is not transmitting a join request.

## Verify with a map refresh

After the permit join window, open the Network Map and click refresh. A correct result shows the coordinator as a node and, once joined, the router connected to it. If the map remains empty, the coordinator is not publishing map data, so treat it as a coordinator issue rather than a router issue. If the map shows the coordinator but not the router, the join never completed.

## Rollback and recovery

If you changed coordinator settings or firmware during these checks, restore the previous configuration and restart Zigbee2MQTT before retesting. This prevents a configuration change from masking the original **zigbee2mqtt router not joining** fault.

![Zigbee2MQTT dashboard showing a paired device and MQTT state](/images/service-detail-960.webp "Zigbee2MQTT device pairing verification")

If the map still stays empty after these checks, [Ask for help](/#consult) with your log excerpt and coordinator details.
