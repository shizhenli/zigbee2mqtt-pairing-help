---
title: "Zigbee2MQTT Permit Join: Why a New Device Is Never Found"
description: "Permit join runs but your new Zigbee device never appears in Zigbee2MQTT? Follow these checks to diagnose the coordinator, network, and device state."
seo_title: "Zigbee2MQTT Permit Join Not Finding a Device: Fix Guide"
seo_description: "Permit join runs but your new Zigbee device never appears in Zigbee2MQTT? Follow these checks to diagnose the coordinator, network, and device state."
keywords:
  - "zigbee2mqtt permit join"
date: 2026-12-13T11:15:56+08:00
publishDate: 2026-12-13T11:15:56+08:00
draft: false
categories:
  - "Smart Home"
category_slug: "smart-home"
---

You started permit join in Zigbee2MQTT, but your new Zigbee device never appears in the dashboard, and you want to diagnose the failure before changing anything else.

![Zigbee2MQTT dashboard showing a paired device and MQTT state](/images/service-detail-960.webp "Zigbee2MQTT device pairing verification")

## Confirm permit join is actually active

Open the Zigbee2MQTT web interface and check the permit join countdown. If it shows 0 or has already expired, enable **zigbee2mqtt permit join** again and watch the timer. A countdown that immediately resets usually means the coordinator rejected the request, so check the Zigbee2MQTT log for a coordinator error before continuing.

## Check the coordinator and USB link

Verify the USB coordinator is detected and the serial port in your configuration matches the device path. Unplug and replug the coordinator, then restart Zigbee2MQTT. In the log, look for a successful coordinator startup line. If the adapter is not found, pairing cannot work regardless of permit join.

## Test the device and distance

Put the new device into pairing mode according to its manual, usually a long button press until an LED blinks. Place it within one meter of the coordinator during this test. If the device has been paired before, reset it fully; a stale pairing entry can block a new join.

## Verification test

With permit join active and the device blinking, watch the Zigbee2MQTT log for an incoming join or interview message. If nothing appears within two minutes, the coordinator is not receiving the device's request. Try a different USB port or a short extension cable to rule out interference.

## Rollback and recovery

If you changed the serial port or adapter settings, restore the previous configuration and restart before further testing. If the coordinator still shows no join traffic, [ask for help](/#consult) with your log excerpt and adapter model.
