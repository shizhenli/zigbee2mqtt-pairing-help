---
title: "Zigbee2MQTT Pairing Failed: No Device Found During Permit Join"
description: "Troubleshoot Zigbee2MQTT pairing failed when permit join never finds a device. Check coordinator, interference, and device reset with a verification test."
seo_title: "Zigbee2MQTT Pairing Failed: No Device Found During Permit Join"
seo_description: "Troubleshoot Zigbee2MQTT pairing failed when permit join never finds a device. Check coordinator, interference, and device reset with a verification test."
keywords:
  - "zigbee2mqtt pairing failed"
date: 2026-12-06T11:15:54+08:00
publishDate: 2026-12-06T11:15:54+08:00
draft: false
categories:
  - "Smart Home"
category_slug: "smart-home"
---

## Check coordinator and network readiness

You started permit join in Zigbee2MQTT, but your new Zigbee device never appears, so you are stuck before any controlled diagnosis. First, confirm the coordinator is actually in permit join mode. In the Zigbee2MQTT frontend, open Settings > Permit join and set it to 254 seconds. Then watch the Logs tab. You should see a line like `Permit join enabled for 254 seconds`. If you see no such line, the command did not reach the coordinator; restart Zigbee2MQTT and try again. Next, verify the USB coordinator is connected and recognized. Check the Logs for `Coordinator firmware version` at startup. If that line is missing, the adapter is not communicating, and pairing cannot work. Also move the coordinator away from USB 3.0 ports and metal surfaces, as interference can block join requests.

![Zigbee2MQTT dashboard showing a paired device and MQTT state](/images/service-detail-960.webp "Zigbee2MQTT device pairing verification")

## Reset the device and test proximity

Put the new device into pairing mode according to its manual, usually a long press until an LED blinks. Place it within one meter of the coordinator during this test. Start permit join again and watch the Logs for any incoming message. If nothing appears after two minutes, the device is not reaching the network. Try a different channel: set `advanced: channel: 15` in configuration.yaml, restart, and repeat. This is a common fix for a **zigbee2mqtt pairing failed** situation caused by Wi-Fi interference.

## Verification test

After adjusting channel and proximity, enable permit join once more. A successful join shows `Device '0x...' joined` in the Logs and the device appears in the Devices list. If it still does not appear, the issue is likely the device itself or the coordinator firmware. Revert the channel change if other devices become unstable; set it back to your previous value and restart. For personalized diagnosis, [ask for help](/#consult).
