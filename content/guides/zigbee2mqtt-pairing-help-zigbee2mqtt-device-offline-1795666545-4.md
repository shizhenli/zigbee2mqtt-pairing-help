---
title: "Zigbee2MQTT Device Offline After Restart: Fix Unavailable Entities"
description: "All entities become unavailable after Zigbee2MQTT or the broker restarts. Learn how to diagnose and restore your device with a controlled test."
seo_title: "Zigbee2MQTT Device Offline After Restart: Fix Unavailable Entities"
seo_description: "All entities become unavailable after Zigbee2MQTT or the broker restarts. Learn how to diagnose and restore your device with a controlled test."
keywords:
  - "zigbee2mqtt device offline"
date: 2026-12-10T11:09:38+08:00
publishDate: 2026-12-10T11:09:38+08:00
draft: false
categories:
  - "Smart Home"
category_slug: "smart-home"
---

You restarted Zigbee2MQTT or the MQTT broker, and now every entity from your new device shows as unavailable.

![Zigbee2MQTT dashboard showing a paired device and MQTT state](/images/service-detail-960.webp "Zigbee2MQTT device pairing verification")

## Check the device's last known state

Open the Zigbee2MQTT web interface and go to the device's page. Look at the last seen timestamp and the link quality (LQI) value. If the last seen is recent (within minutes) and LQI is above 30, the device is still communicating. If last seen is hours old or LQI is 0, the device may have dropped off the network entirely. This distinction matters: a recent timestamp points to a reporting or state-refresh issue after restart, while an old timestamp suggests a genuine **zigbee2mqtt device offline** condition.

## Verify MQTT retained messages

Use an MQTT client to subscribe to `zigbee2mqtt/<device_name>/availability`. After a restart, Zigbee2MQTT republishes availability, but the broker may not have retained the last state. If you see `offline` or no message, the broker lost the retained state. Restart Zigbee2MQTT once more and watch for a fresh `online` message. If it never appears, the device itself is not responding.

## Force a state refresh

Press the device's physical button once (if it has one) to trigger a report. Then check the entity state in your home automation platform. If the state updates, the device is fine and the issue was a stale retained message. If nothing changes, proceed to re-interview the device from the Zigbee2MQTT interface.

## Verification test

After re-interviewing, restart Zigbee2MQTT again. Wait two minutes, then confirm the entity is available and responds to a command. If it becomes unavailable again, the device likely has a weak link or is sleeping. Check the LQI and consider a router nearby.

## Rollback and recovery

If re-interviewing fails, remove the device from Zigbee2MQTT and pair it again. Before removing, note its friendly name and settings. If pairing still fails, restore your last working Zigbee2MQTT configuration backup and restart the service. For persistent cases, [ask for help](/#consult) with your logs.
