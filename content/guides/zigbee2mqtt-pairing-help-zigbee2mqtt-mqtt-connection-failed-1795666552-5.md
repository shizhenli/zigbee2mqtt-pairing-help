---
title: "Zigbee2MQTT MQTT Connection Failed: Diagnose Broker Publishing Before You Re-pair"
description: "Zigbee2MQTT cannot publish to the broker and entities stay unavailable. Follow these checks to diagnose the MQTT connection failure and restore publishing."
seo_title: "Zigbee2MQTT MQTT Connection Failed: Diagnose Broker Publishing Before You Re-pair"
seo_description: "Zigbee2MQTT cannot publish to the broker and entities stay unavailable. Follow these checks to diagnose the MQTT connection failure and restore publishing."
keywords:
  - "zigbee2mqtt mqtt connection failed"
date: 2026-12-11T09:16:57+08:00
publishDate: 2026-12-11T09:16:57+08:00
draft: false
categories:
  - "Smart Home"
category_slug: "smart-home"
---

You've added a new Zigbee device to Zigbee2MQTT with your USB coordinator, but at the MQTT connection step the broker won't accept the connection, so nothing publishes and entities stay unavailable.

![Zigbee2MQTT dashboard showing a paired device and MQTT state](/images/service-detail-960.webp "Zigbee2MQTT device pairing verification")

## Check the Broker Address and Port

Open your Zigbee2MQTT configuration and confirm the mqtt server value. It should match the broker's host and port exactly, for example mqtt://192.168.1.10:1883. If the broker runs on the same machine, localhost is fine; from another host, use the LAN IP. A wrong port or a hostname that doesn't resolve will cause an immediate connection refusal.

## Verify Credentials and Access

If your broker requires authentication, check the username and password in the configuration. Test them with a separate MQTT client: if that client connects and Zigbee2MQTT does not, the credentials or client ID are the difference. Also confirm the broker's listener allows remote connections and that no firewall blocks port 1883.

## Read the Log Line

Restart Zigbee2MQTT and read the first MQTT error. Connection refused means the broker is reachable but rejecting you; timeout means the address or network is wrong; not authorized means credentials. This distinction tells you which fix to apply.

## Verification Test

After correcting the setting, restart Zigbee2MQTT and watch for a successful broker connection in the log. Then publish a test message to zigbee2mqtt/bridge/state and confirm the broker receives it. Entities should move from unavailable to available.

## Rollback Note

If changes make things worse, restore your previous configuration file and restart. Keep a backup before editing so you can return to a known state. If the **zigbee2mqtt mqtt connection failed** persists after these checks, [ask for help](/#consult) with your log excerpt.
