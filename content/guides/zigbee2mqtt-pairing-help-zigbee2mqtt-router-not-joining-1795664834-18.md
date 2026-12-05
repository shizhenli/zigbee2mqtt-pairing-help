---
title: "Zigbee2MQTT Network Map Empty: When the Coordinator and Routers Don't Appear"
description: "Troubleshoot an empty Zigbee2MQTT network map when the coordinator and routers are missing. Learn specific checks, result interpretation, and a verification test to restore visibility."
seo_title: "Zigbee2MQTT Router Not Joining: Fix Empty Network Map"
seo_description: "Troubleshoot an empty Zigbee2MQTT network map when the coordinator and routers are missing. Learn specific checks, result interpretation, and a verification test to restore visibility."
keywords:
  - "zigbee2mqtt router not joining"
date: 2026-12-05T11:15:49+08:00
publishDate: 2026-12-05T11:15:49+08:00
draft: false
categories:
  - "Smart Home"
category_slug: "smart-home"
---

You are running Zigbee2MQTT with a USB coordinator and have just added a new Zigbee device, but the network map is empty and you suspect a **zigbee2mqtt router not joining** issue. Before you assume the worst, let's walk through a controlled diagnosis.

![Zigbee2MQTT dashboard showing a paired device and MQTT state](/images/service-detail-960.webp "Zigbee2MQTT device pairing verification")

## Check Coordinator Visibility

First, confirm the coordinator is recognized. In the Zigbee2MQTT frontend, go to Settings > About. Look for the coordinator entry. If it shows a model and firmware version, the coordinator is online. If it says "not connected" or is missing, the problem is the USB adapter, not the router. In that case, re-seat the USB cable, check the port in configuration.yaml, and restart Zigbee2MQTT.

## Inspect the Network Map Data

The network map is built from lqi and routing tables reported by devices. An empty map usually means no device has reported yet. Click the map tab and press the refresh button. Wait 30 seconds. If still empty, check the Zigbee2MQTT logs for "No network map data" or "Failed to get network map". These indicate the coordinator cannot scan the mesh.

## Verify Router Joining

Put a known-good router (e.g., a smart plug) in pairing mode and permit join. Watch the logs for "Device joined" and "Interview successful". Then refresh the map. If the router appears, the map was simply stale. If it does not, the router may be out of range or using an incompatible stack.

## Verification Test

After any fix, restart Zigbee2MQTT and wait two minutes. Open the map and confirm the coordinator and at least one router are visible. If the map remains empty, the issue is likely coordinator firmware or USB interference.

## Rollback and Recovery

If changes make things worse, restore your previous configuration.yaml and restart. For persistent issues, [ask for help](/#consult) with your logs and map screenshot.
