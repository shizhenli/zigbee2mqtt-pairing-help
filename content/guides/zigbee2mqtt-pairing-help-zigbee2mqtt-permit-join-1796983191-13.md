---
title: "Zigbee2MQTT Permit Join: When the Device Never Appears"
description: "Troubleshoot Zigbee2MQTT permit join when a new device never appears. Check coordinator state, interference, and pairing mode with clear verification steps."
seo_title: "Zigbee2MQTT Permit Join Not Finding Device: Fix Guide"
seo_description: "Troubleshoot Zigbee2MQTT permit join when a new device never appears. Check coordinator state, interference, and pairing mode with clear verification steps."
keywords:
  - "zigbee2mqtt permit join"
date: 2026-12-19T11:16:03+08:00
publishDate: 2026-12-19T11:16:03+08:00
draft: false
categories:
  - "Smart Home"
category_slug: "smart-home"
---

You started permit join in Zigbee2MQTT, put your new Zigbee device into pairing mode, and it never shows up in the device list.

## Confirm Permit Join Is Actually Active

Open the Zigbee2MQTT web interface and check the permit join countdown. It should show a remaining time (usually 254 seconds). If the countdown is absent or already at zero, the window closed before your device responded. Click permit join again and watch the timer while you trigger the device. Also check the Logs tab for a line confirming permit join was enabled; if the log shows an error instead, the coordinator did not accept the command.

## Check the Coordinator and Device Side

Verify your USB coordinator is connected and responsive by checking that other devices still report state. Then confirm the new device is genuinely in pairing mode: most require a long press until an LED blinks rapidly, and some need a battery pull first. Place the device within one meter of the coordinator during pairing to rule out range. Keep USB 3.0 ports and cables away from the coordinator, as they cause 2.4 GHz interference.

## Run a Verification Test

Enable **zigbee2mqtt permit join** again, then press the device's pairing button once more and watch the Logs tab for incoming messages. A successful join produces a device interview sequence within 30 seconds. If the log stays silent, the coordinator is not receiving the device's announcements; try a different USB port or a short extension cable.

## Rollback and Recovery

If you changed coordinator firmware or channel settings while troubleshooting, restore the previous configuration and restart Zigbee2MQTT before retrying. Disable permit join when finished to keep your network closed.

![Zigbee2MQTT dashboard showing a paired device and MQTT state](/images/service-detail-960.webp "Zigbee2MQTT device pairing verification")

If these checks leave you stuck, [Ask for help](/#consult) with your log excerpt and coordinator model.
