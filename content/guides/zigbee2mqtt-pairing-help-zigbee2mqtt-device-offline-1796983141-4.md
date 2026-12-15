---
title: "Zigbee2MQTT: Device Joins Then Stops Reporting — Fix the Silent Drop-Off"
description: "A device pairs but stops reporting state after a short time. Follow these checks to diagnose the silent drop-off and restore reliable reporting in Zigbee2MQTT."
seo_title: "Zigbee2MQTT Device Offline: Why It Joins Then Stops Reporting"
seo_description: "A device pairs but stops reporting state after a short time. Follow these checks to diagnose the silent drop-off and restore reliable reporting in Zigbee2MQTT."
keywords:
  - "zigbee2mqtt device offline"
date: 2026-12-15T11:15:58+08:00
publishDate: 2026-12-15T11:15:58+08:00
draft: false
categories:
  - "Smart Home"
category_slug: "smart-home"
---

You paired a new Zigbee device with your USB coordinator, it joined successfully, but after a short time it stops reporting state — leaving you with a **zigbee2mqtt device offline** situation.

## Confirm the device is truly offline

Open the Zigbee2MQTT web interface and check the device's last seen timestamp. If it has not updated in over an hour, the device is offline. Also check the device's link quality (LQI) in the last interview data. A value below 50 suggests a weak signal, not a failed pairing.

## Check the coordinator and network path

Verify the coordinator is responsive by checking the log for recent messages. Then move the device closer to the coordinator or a known-good router. If the device comes back online immediately, the issue is range or interference, not pairing. Check for USB 3.0 ports or metal enclosures near the coordinator — these cause 2.4 GHz noise.

## Verify with a controlled test

Remove the device from Zigbee2MQTT, factory reset it, and pair again while watching the log. After pairing, send a command (e.g., toggle a switch) and observe whether the state updates. If it updates once then stops, the device is likely sleeping or dropping off due to a weak link. If it never updates, the interview may be incomplete.

## Rollback and recovery

If the device worked before a recent change, restore your previous Zigbee2MQTT configuration backup and restart the service. This reverts any coordinator or network key changes that may have disrupted the device.

![Zigbee2MQTT dashboard showing a paired device and MQTT state](/images/service-detail-960.webp "Zigbee2MQTT device pairing verification")

If these steps do not resolve the drop-off, [Ask for help](/#consult) with your log excerpt and device model.
