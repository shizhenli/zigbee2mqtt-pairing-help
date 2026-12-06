---
title: "Zigbee2MQTT Device Unavailable After Restart: A Practical Fix"
description: "Troubleshoot a Zigbee2MQTT device that becomes unavailable after a service restart with a USB coordinator. Step-by-step checks and a verification test."
seo_title: "Zigbee2MQTT Device Unavailable After Restart: A Practical Fix"
seo_description: "Troubleshoot a Zigbee2MQTT device that becomes unavailable after a service restart with a USB coordinator. Step-by-step checks and a verification test."
keywords:
  - "zigbee2mqtt device unavailable after restart"
date: 2026-12-06T09:16:41+08:00
publishDate: 2026-12-06T09:16:41+08:00
draft: false
categories:
  - "Smart Home"
category_slug: "smart-home"
---

You restarted Zigbee2MQTT or your MQTT broker, and now your new Zigbee device shows as unavailable, leaving you stuck before any controlled diagnosis. Let's walk through this calmly.

## Check the coordinator and network state first

After a restart, Zigbee2MQTT must reconnect to the USB coordinator and rejoin the Zigbee network. Open the Zigbee2MQTT web interface and look at the coordinator status. If it shows as connected, the network is up. Next, check the device's last seen time. If it is older than the restart time, the device has not checked in since the service came back. That points to a stale MQTT retained state or a device that lost its parent route.

## Inspect MQTT retained messages

Use an MQTT client to subscribe to `zigbee2mqtt/<device_name>/availability`. If you see `offline` retained, the broker is holding an old state. Restarting the broker can drop retained messages, so confirm the broker's persistence settings. If retained messages are enabled, clear the stale availability topic for that device and let Zigbee2MQTT republish it.

## Verification test

Power-cycle the Zigbee device (remove and reinsert the battery). Watch the Zigbee2MQTT logs for an incoming message from that device. If the log shows a state update within two minutes, the device is reachable and the issue was stale availability. If nothing appears, the device may have lost its network key or parent; re-pair it without removing it first.

## Rollback and recovery

If clearing retained messages makes things worse, restore your previous Zigbee2MQTT `configuration.yaml` and broker retained state from backup. Then re-run the checks above. For persistent cases where the **zigbee2mqtt device unavailable after restart** symptom returns, gather logs and

![Zigbee2MQTT dashboard showing a paired device and MQTT state](/images/service-detail-960.webp "Zigbee2MQTT device pairing verification")

[Ask for help](/#consult) with the coordinator model and device details.
