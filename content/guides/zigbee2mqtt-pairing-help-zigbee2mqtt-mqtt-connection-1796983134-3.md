---
title: "Zigbee2MQTT MQTT Connection Fails: Diagnose Broker Publishing When Entities Stay Unavailable"
description: "Troubleshoot Zigbee2MQTT MQTT connection failure when using a USB coordinator and a new Zigbee device. Check broker credentials, logs, and test publishing to restore entity availability."
seo_title: "Zigbee2MQTT MQTT Connection Fails: Fix Broker Publishing"
seo_description: "Troubleshoot Zigbee2MQTT MQTT connection failure when using a USB coordinator and a new Zigbee device. Check broker credentials, logs, and test publishing to restore entity availability."
keywords:
  - "zigbee2mqtt mqtt connection"
date: 2026-12-15T09:16:56+08:00
publishDate: 2026-12-15T09:16:56+08:00
draft: false
categories:
  - "Smart Home"
category_slug: "smart-home"
---

## Troubleshooting

You have Zigbee2MQTT running with a USB coordinator and a newly paired Zigbee device, but at the MQTT connection stage it fails and entities remain unavailable. Start by opening your Zigbee2MQTT configuration file and confirming the mqtt section. Check the server address: it must match your broker's host and port exactly, for example mqtt://192.168.1.50:1883. If your broker requires authentication, verify the username and password are correct and that the user has publish and subscribe permissions for the base topic. A common mistake is a trailing slash or a missing protocol prefix; correct it and save. Next, inspect the Zigbee2MQTT log at startup. Look for lines such as "MQTT publish: topic 'zigbee2mqtt/bridge/state', payload 'online'" or an error like "Connection refused" or "Not authorized". If you see "Not authorized", the broker rejected the credentials; recheck the username and password. If you see "Connection refused", the broker is not reachable at that address; confirm the broker is running and the port is open. To verify, use a separate MQTT client to subscribe to zigbee2mqtt/bridge/state. Restart Zigbee2MQTT and watch for a retained message with payload online. If it appears, the **zigbee2mqtt mqtt connection** is working. If not, the broker or network is still blocking it. If you changed the configuration and the problem persists, roll back to the previous working mqtt settings and restart. For deeper diagnosis, [Ask for help](/#consult).

![Zigbee2MQTT dashboard showing a paired device and MQTT state](/images/service-detail-960.webp "Zigbee2MQTT device pairing verification")
