---
title: "Zigbee2MQTT: Why a Newly Paired Device Stops Reporting After a Short Time"
description: "A newly paired Zigbee device stops reporting state after a short time. Learn how to diagnose and fix the zigbee2mqtt device not responding issue with practical checks and a verification test."
seo_title: "Zigbee2MQTT Device Not Responding After Pairing: Fix the Drop-Off"
seo_description: "A newly paired Zigbee device stops reporting state after a short time. Learn how to diagnose and fix the zigbee2mqtt device not responding issue with practical checks and a verification test."
keywords:
  - "zigbee2mqtt device not responding"
date: 2026-12-03T09:16:11+08:00
publishDate: 2026-12-03T09:16:11+08:00
draft: false
categories:
  - "Smart Home"
category_slug: "smart-home"
---

You just paired a new Zigbee device with Zigbee2MQTT, but after a short while it stops reporting its state, leaving you with a device that appears online but is unresponsive.

## Check the Device's Last Seen and Link Quality

Open the Zigbee2MQTT frontend and locate the device. Check the last seen timestamp and link quality (LQI). If last seen is recent but state updates are missing, the device may be sending only some reports. If LQI is below 50, the signal is weak. Move the device closer to the coordinator or a router and recheck. A stable LQI above 70 is ideal.

## Verify the Coordinator and Network Stability

Inspect the coordinator's USB connection. A loose cable or interference from USB 3.0 ports can cause intermittent drops. Use a USB extension cable to move the coordinator away from the computer. Also, check the Zigbee2MQTT logs for errors like 'Device ... not responding' or timeout messages. If you see repeated timeouts, the network may be overloaded or the device is sleeping incorrectly.

## Test with a Controlled Rejoin

Remove the device from Zigbee2MQTT, reset it, and pair it again while watching the logs. After pairing, send a command (e.g., toggle a switch) and observe if the state updates. If it responds initially but stops after a minute, the device might be entering a deep sleep mode or have a firmware issue. Try updating the device firmware if available.

## Rollback and Recovery

If the device worked before a recent change, roll back that change. For example, if you updated Zigbee2MQTT, revert to the previous version. If the device never worked reliably, consider replacing it or adding a Zigbee router nearby to strengthen the mesh.

If these steps don't resolve your **zigbee2mqtt device not responding** issue,

![Zigbee2MQTT dashboard showing a paired device and MQTT state](/images/service-detail-960.webp "Zigbee2MQTT device pairing verification")

[Ask for help](/#consult) for personalized troubleshooting.
