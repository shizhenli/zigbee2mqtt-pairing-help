---
title: "Zigbee2MQTT Router Not Joining: When the Network Map Shows Nothing"
description: "Troubleshoot a Zigbee2MQTT router that won't join when the network map is empty. Check coordinator link, permit join, and radio interference, then verify with a fresh map."
seo_title: "Zigbee2MQTT Router Not Joining: When the Network Map Shows Nothing"
seo_description: "Troubleshoot a Zigbee2MQTT router that won't join when the network map is empty. Check coordinator link, permit join, and radio interference, then verify with a fresh map."
keywords:
  - "zigbee2mqtt router not joining"
date: 2026-11-30T11:15:41+08:00
publishDate: 2026-11-30T11:15:41+08:00
draft: false
categories:
  - "Smart Home"
category_slug: "smart-home"
---

You added a new Zigbee router, but Zigbee2MQTT's network map is empty and shows neither the coordinator nor any routers.

## Confirm the coordinator is actually online

Open the Zigbee2MQTT frontend and check the coordinator status on the dashboard. If it shows offline or the USB adapter is not detected, stop here: the map cannot render without a live coordinator. Re-seat the USB coordinator, confirm the correct serial port in configuration.yaml, and restart the add-on. A coordinator that reports online but still produces an empty map points to a radio or permit-join issue, not a map bug.

## Check permit join and the router's join state

Enable permit join for at least 180 seconds. Put the router into pairing mode per its manual, usually a long press until an LED blinks. Watch the Zigbee2MQTT log for interview messages. If nothing appears, the router is not reaching the coordinator. Move the router within one meter of the coordinator and retry. If it joins only when close, interference or a weak link is the cause. This is the most common reason for **zigbee2mqtt router not joining**.

## Verify with a fresh network map

After a successful join, wait two minutes, then regenerate the network map. A correct result shows the coordinator and the new router as connected nodes. An empty map after a confirmed join means the map generation failed, so restart Zigbee2MQTT and regenerate once more.

## Rollback and recovery

If the router joined but destabilized the mesh, remove it in the frontend, power it off, and restart Zigbee2MQTT. Existing devices should reconnect on their own. If the coordinator itself stops responding, restore your last working configuration backup before further changes.

If the map stays empty after these checks, [ask for help](/#consult) with your log excerpt and coordinator model.

![Zigbee2MQTT dashboard showing a paired device and MQTT state](/images/service-detail-960.webp "Zigbee2MQTT device pairing verification")
