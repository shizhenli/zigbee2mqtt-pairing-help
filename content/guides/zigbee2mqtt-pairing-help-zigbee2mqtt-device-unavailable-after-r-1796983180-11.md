---
title: "Zigbee2MQTT Device Unavailable After Restart: Fix Retained MQTT State"
description: "Fix Zigbee2MQTT devices that become unavailable after a service restart by checking retained MQTT state, availability topics, and restoring the expected entities."
seo_title: "Zigbee2MQTT Device Unavailable After Restart: Fix Retained MQTT State"
seo_description: "Fix Zigbee2MQTT devices that become unavailable after a service restart by checking retained MQTT state, availability topics, and restoring the expected entities."
keywords:
  - "zigbee2mqtt device unavailable after restart"
date: 2026-12-19T09:17:07+08:00
publishDate: 2026-12-19T09:17:07+08:00
draft: false
categories:
  - "Smart Home"
category_slug: "smart-home"
---

You restarted Zigbee2MQTT or your MQTT broker, and now every entity from your new Zigbee device shows as unavailable.

## Check the retained availability state

Open your MQTT broker's topic viewer or a tool like MQTT Explorer. Look at `zigbee2mqtt/<friendly_name>/availability`. If it shows `offline` while Zigbee2MQTT is running, the broker is holding a stale retained message from before the restart. Publish an empty retained payload to that topic to clear it. Then restart Zigbee2MQTT once and watch whether the topic returns to `online`.

## Confirm the device rejoined the network

In the Zigbee2MQTT frontend, open the device's page and check the last seen timestamp. If it is older than the restart, the device did not rejoin. Press the device's pairing button briefly while permit join is enabled, and confirm the timestamp updates. If it does not, the device may be out of range or bound to a stale coordinator state.

## Verification test

After clearing the retained availability topic and confirming the device is seen, toggle the device physically and watch the state in the frontend. Then restart Zigbee2MQTT and check the entity again. It should return as available within one reporting cycle. If it still shows unavailable, the issue is a **zigbee2mqtt device unavailable after restart** state that needs deeper inspection of your broker's retained messages and the device's availability configuration.

## Rollback note

If clearing retained topics makes things worse, restore your previous `configuration.yaml` and broker retained state from backup before making further changes. Do not delete device entries from the database unless you are prepared to re-pair.

![Zigbee2MQTT dashboard showing a paired device and MQTT state](/images/service-detail-960.webp "Zigbee2MQTT device pairing verification")

If these checks do not restore the device, [Ask for help](/#consult) with your logs and MQTT topic dump.
