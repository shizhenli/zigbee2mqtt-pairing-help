---
title: "Zigbee2MQTT Pairing Failed: Reset the Device and Re-Interview"
description: "A focused fix for when Zigbee2MQTT permit join never finds a new device: reset the device, confirm the coordinator is listening, and re-interview."
seo_title: "Zigbee2MQTT Pairing Failed: Fix a Device That Never Appears"
seo_description: "A focused fix for when Zigbee2MQTT permit join never finds a new device: reset the device, confirm the coordinator is listening, and re-interview."
keywords:
  - "zigbee2mqtt pairing failed"
date: 2026-12-02T09:16:11+08:00
publishDate: 2026-12-02T09:16:11+08:00
draft: false
categories:
  - "Smart Home"
category_slug: "smart-home"
---

You started permit join in Zigbee2MQTT, but your new Zigbee device never appears in the devices list. This is a common **zigbee2mqtt pairing failed** symptom, and it usually means the device never sent a join request the coordinator could hear.

## Confirm permit join is actually active

Open the Zigbee2MQTT frontend and check that permit join is enabled for the coordinator, not just a router. The countdown should be counting down. If it shows 0 or disabled, enable it again and keep the window open. Also check the Zigbee2MQTT log for a line confirming permit join was enabled; if the log shows an error instead, stop here and fix that first.

## Reset the device into pairing mode

Most new devices do not join automatically. Put the device into pairing mode using its manual: usually a long press, a triple press, or holding the button until an LED blinks rapidly. Do this while permit join is active and within a few metres of the coordinator. If the LED never blinks, replace the battery or try a different power source before continuing.

## Verification test

With permit join active, reset the device once more and watch the Zigbee2MQTT log. You should see a join or interview message within 60 seconds. If the log stays empty, move the device closer, try a USB extension cable for the coordinator, and reset again. If a message appears but the interview stalls, the device is reachable and the issue is the interview step, not discovery.

## Rollback and recovery

If you changed coordinator channel or network key while troubleshooting, restore the previous configuration and restart Zigbee2MQTT before retrying. Remove any half-created device entry so the next join starts clean. If the device still never appears after these checks,

![Zigbee2MQTT dashboard showing a paired device and MQTT state](/images/service-detail-960.webp "Zigbee2MQTT device pairing verification")

[Ask for help](/#consult) with your log excerpt and device model.
