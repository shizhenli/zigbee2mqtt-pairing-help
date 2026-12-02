---
title: "Zigbee2MQTT Permit Join Runs but No Device Appears: Diagnose the Silent Failure"
description: "Permit join runs but your new Zigbee device never appears in Zigbee2MQTT? Follow these focused checks to diagnose the silent failure and restore pairing."
seo_title: "Zigbee2MQTT Permit Join Not Finding Device: Troubleshooting Guide"
seo_description: "Permit join runs but your new Zigbee device never appears in Zigbee2MQTT? Follow these focused checks to diagnose the silent failure and restore pairing."
keywords:
  - "zigbee2mqtt permit join"
date: 2026-12-02T11:15:32+08:00
publishDate: 2026-12-02T11:15:32+08:00
draft: false
categories:
  - "Smart Home"
category_slug: "smart-home"
---

You have started permit join in Zigbee2MQTT, but the new device never shows up in the interface. This guide walks you through a controlled diagnosis for that exact stuck point.

## Confirm Permit Join Is Actually Active

Open the Zigbee2MQTT web interface and check the permit join status. It should display a countdown (e.g., 254 seconds remaining). If it shows 0 or disabled, click to enable it again. A common mistake is assuming it is on when it has already timed out. Also verify the coordinator is online: the dashboard should show the adapter as connected. If not, resolve the coordinator connection first.

## Check Device Compatibility and Pairing Mode

Ensure your device is supported by Zigbee2MQTT by checking the supported devices list. Then put the device into pairing mode according to its manual—usually a long press until an LED blinks rapidly. Keep the device within one meter of the coordinator during this test. If the LED never blinks, the device may have a depleted battery or require a different button sequence.

## Run a Verification Test

With permit join active, watch the Zigbee2MQTT logs (Settings → Logs). You should see messages about incoming device announcements. If no messages appear after two minutes, the issue is likely radio-related. Try a different USB port (preferably USB 2.0) and use a USB extension cable to move the coordinator away from interference. Then repeat the **zigbee2mqtt permit join** process and observe the logs again.

## Rollback and Recovery

If you changed any settings during diagnosis, revert them. Restart Zigbee2MQTT to clear any stuck state. If the device still does not appear, consider resetting the device to factory defaults and retrying. For persistent issues,

![Zigbee2MQTT dashboard showing a paired device and MQTT state](/images/service-detail-960.webp "Zigbee2MQTT device pairing verification")

[Ask for help](/#consult) with your logs and device model.
