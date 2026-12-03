---
title: "Zigbee2MQTT Device Unavailable After Restart: Restore the Missing Entity"
description: "A step-by-step troubleshooting guide to fix a Zigbee2MQTT device that becomes unavailable after a service restart, with specific checks and a verification test."
seo_title: "Zigbee2MQTT Device Unavailable After Restart: Restore the Missing Entity"
seo_description: "A step-by-step troubleshooting guide to fix a Zigbee2MQTT device that becomes unavailable after a service restart, with specific checks and a verification test."
keywords:
  - "zigbee2mqtt device unavailable after restart"
date: 2026-12-01T11:15:56+08:00
publishDate: 2026-12-01T11:15:56+08:00
draft: false
categories:
  - "Smart Home"
category_slug: "smart-home"
---

You restarted Zigbee2MQTT or your MQTT broker, and now a previously working Zigbee device shows as unavailable in Home Assistant.

## Confirm the Device State in Zigbee2MQTT

Open the Zigbee2MQTT web interface and locate the device. If it shows a grey dot or "offline," the coordinator has lost its route to the device. Check the Last seen timestamp: if it predates the restart, the device has not re-joined the mesh. If it is recent, the issue is likely MQTT publishing, not the Zigbee link.

## Check the MQTT Broker Connection

In Zigbee2MQTT logs, look for a successful connection line after startup. If you see repeated reconnect attempts, the broker restarted before Zigbee2MQTT re-established its session. Restart Zigbee2MQTT once more, then wait two minutes. A stable connection line with no retries means the broker link is healthy.

## Verify the Device Rejoined the Network

Press the device's pairing button briefly to wake it, then watch the Zigbee2MQTT log for an incoming message. If the log shows a message from the device's network address, the route is restored. If nothing appears, the device may have fallen back to a different parent; power-cycle it once and retry.

## Verification Test

Toggle the device from the Zigbee2MQTT interface. If the state changes and Home Assistant updates within five seconds, the **zigbee2mqtt device unavailable after restart** issue is resolved. If it remains unavailable, note the exact log lines and

![Zigbee2MQTT dashboard showing a paired device and MQTT state](/images/service-detail-960.webp "Zigbee2MQTT device pairing verification")

[Ask for help](/#consult) with those details.

## Rollback Note

If changes to your configuration caused the problem, restore the previous configuration.yaml from backup and restart. Do not remove and re-pair the device until you have confirmed the coordinator and broker are stable.
