---
title: "Zigbee2MQTT Pairing Failed: Fix Permit Join That Never Finds Your Device"
description: "Troubleshoot Zigbee2MQTT pairing failed when permit join runs but a new Zigbee device never appears. Check coordinator link, channel, and device reset with a verification test."
seo_title: "Zigbee2MQTT Pairing Failed: Permit Join Never Finds Device"
seo_description: "Troubleshoot Zigbee2MQTT pairing failed when permit join runs but a new Zigbee device never appears. Check coordinator link, channel, and device reset with a verification test."
keywords:
  - "zigbee2mqtt pairing failed"
date: 2026-12-13T09:16:54+08:00
publishDate: 2026-12-13T09:16:54+08:00
draft: false
categories:
  - "Smart Home"
category_slug: "smart-home"
---

You started permit join in Zigbee2MQTT, put your new Zigbee device into pairing mode, and it never appears in the devices list.

## Confirm permit join is actually active

Open the Zigbee2MQTT frontend and check the permit join countdown. If it shows 0 or has already expired, enable it again and watch the timer. A countdown that resets or never starts points to a coordinator communication problem, not a device problem.

## Check the coordinator link and channel

In the frontend, open Settings and confirm the coordinator is connected and responding. Then check the channel under the network settings. If your Wi-Fi router is close to the coordinator and using a nearby 2.4 GHz channel, move the coordinator away or change the Zigbee channel to 15, 20, or 25. A channel conflict can make permit join run while no device is heard.

## Reset the device correctly

Hold the device's reset or pairing button for the full time stated in its manual, usually 5 to 10 seconds, until an LED blinks. Start permit join first, then reset the device, and keep it within one meter of the coordinator during the attempt.

## Verification test

After resetting, watch the Zigbee2MQTT log. A successful join shows incoming messages from a new device address. If the log stays silent for two minutes, the coordinator is not receiving the device at all. This is a common form of **zigbee2mqtt pairing failed** and usually means the device is out of range or not in pairing mode.

## Rollback and recovery

If you changed the Zigbee channel, set it back to the previous value and restart Zigbee2MQTT. Devices that were already paired should reconnect on the old channel. If they do not, re-pair them one at a time.

![Zigbee2MQTT dashboard showing a paired device and MQTT state](/images/service-detail-960.webp "Zigbee2MQTT device pairing verification")

If these checks do not resolve it, [ask for help](/#consult) with your coordinator model and log excerpt.
