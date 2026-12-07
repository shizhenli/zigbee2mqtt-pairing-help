---
title: "Zigbee2MQTT Permit Join: Why the New Device Never Appears and How to Fix It"
description: "Permit join runs but your new Zigbee device never appears in Zigbee2MQTT? Follow these practical checks to diagnose and restore pairing."
seo_title: "Zigbee2MQTT Permit Join: New Device Not Found? Fix It Now"
seo_description: "Permit join runs but your new Zigbee device never appears in Zigbee2MQTT? Follow these practical checks to diagnose and restore pairing."
keywords:
  - "zigbee2mqtt permit join"
date: 2026-12-07T09:16:49+08:00
publishDate: 2026-12-07T09:16:49+08:00
draft: false
categories:
  - "Smart Home"
category_slug: "smart-home"
---

You've started permit join in Zigbee2MQTT, but your new Zigbee device never shows up in the devices list. This article helps you diagnose why the device isn't joining and restore the expected outcome.

![Zigbee2MQTT dashboard showing a paired device and MQTT state](/images/service-detail-960.webp "Zigbee2MQTT device pairing verification")

## Check Coordinator and Network Status

First, verify your USB coordinator is connected and recognized. In Zigbee2MQTT logs, look for a line like `Coordinator firmware version: ...` and no errors about failed serial connection. If the coordinator isn't detected, permit join won't work. Also, check that the network is formed: the log should show `Network key` and `PAN ID`. If not, restart Zigbee2MQTT and ensure the coordinator initializes.

## Confirm Permit Join Is Actually Active

When you enable **zigbee2mqtt permit join**, the frontend should show a countdown (e.g., 254 seconds). If it doesn't, the command may not have reached the coordinator. Check the logs for `Zigbee: allowing new devices to join` or similar. If absent, try toggling permit join off and on again. Also, ensure your device is in pairing mode per its manual—often a long press until an LED blinks.

## Test with a Known-Good Device

To isolate the issue, try pairing a device that previously worked. If it joins, the problem is with the new device (battery, distance, or pairing mode). If it doesn't, the issue is with the coordinator or network. Place the new device within 1 meter of the coordinator during pairing to rule out range issues.

## Rollback and Recovery

If you changed coordinator firmware or settings recently, revert to a known working configuration. Restart Zigbee2MQTT and the coordinator. If devices still don't join, consider re-flashing the coordinator firmware or resetting the network (backup first).

## Verification Test

After adjustments, enable permit join again and put the device in pairing mode. Watch the logs for `Device ... joined` or `interview started`. If nothing appears after 2 minutes, the device isn't communicating. For further assistance, [ask for help](/#consult).
