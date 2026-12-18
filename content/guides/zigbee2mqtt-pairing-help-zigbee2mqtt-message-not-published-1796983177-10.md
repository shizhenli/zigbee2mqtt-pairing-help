---
title: "Zigbee2MQTT Message Not Published: Fix Broker Publishing When Entities Stay Unavailable"
description: "Troubleshoot Zigbee2MQTT when it cannot publish to the MQTT broker after adding a new device, with checks, a verification test, and recovery steps."
seo_title: "Zigbee2MQTT Message Not Published: Fix Broker Publishing"
seo_description: "Troubleshoot Zigbee2MQTT when it cannot publish to the MQTT broker after adding a new device, with checks, a verification test, and recovery steps."
keywords:
  - "zigbee2mqtt message not published"
date: 2026-12-18T11:16:04+08:00
publishDate: 2026-12-18T11:16:04+08:00
draft: false
categories:
  - "Smart Home"
category_slug: "smart-home"
---

You've added a new Zigbee device to Zigbee2MQTT with your USB coordinator, but at the MQTT connection step the interface reports that publishing failed and entities remain unavailable.

![Zigbee2MQTT dashboard showing a paired device and MQTT state](/images/service-detail-960.webp "Zigbee2MQTT device pairing verification")

## Confirm the broker connection state

Open the Zigbee2MQTT log and look for the last connection line. If it says connected but then shows a publish error, the broker accepted the socket but rejected or dropped the message. If it says connection refused or timeout, the broker is unreachable. Note the exact error text before changing anything.

## Check the MQTT settings

In configuration.yaml, verify the server address, port, username, and password. A common cause is a broker restart that invalidated a session or changed credentials. Confirm the broker is listening on the expected port with a quick client test from the same host. If authentication fails, the **zigbee2mqtt message not published** error will repeat on every state update.

## Inspect topics and permissions

List the broker's ACLs or default permissions. Zigbee2MQTT needs publish and subscribe rights on its base topic, usually zigbee2mqtt/#. If the base topic was changed in settings but the ACL still points to the old one, publishing is silently denied. Align the base topic in configuration.yaml with the ACL entry.

## Verification test

Restart Zigbee2MQTT, then trigger a state change on the new device, such as pressing its button. Watch the log for a successful publish line and confirm the entity updates in your dashboard. If the log still shows a publish failure, the broker is rejecting the message, not the device.

## Rollback and recovery

If a recent configuration edit caused the failure, restore the previous configuration.yaml from backup and restart. Then reapply changes one at a time, testing after each. If the broker itself was reconfigured, revert that change first, since Zigbee2MQTT cannot publish until the broker accepts connections again. For guided diagnosis, [Ask for help](/#consult).
