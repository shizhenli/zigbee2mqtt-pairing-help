---
title: "Zigbee2MQTT Coordinator Not Found: Fix USB Adapter Startup"
description: "Zigbee2MQTT cannot open your USB coordinator on startup? Follow these checks to diagnose and restore the coordinator connection."
seo_title: "Zigbee2MQTT Coordinator Not Found: Fix USB Adapter Startup — Diagnostic Path"
seo_description: "Zigbee2MQTT cannot open your USB coordinator on startup? Follow these checks to diagnose and restore the coordinator connection."
keywords:
  - "zigbee2mqtt coordinator not found"
date: 2026-12-09T09:17:05+08:00
publishDate: 2026-12-09T09:17:05+08:00
draft: false
categories:
  - "Smart Home"
category_slug: "smart-home"
---

You are running Zigbee2MQTT with a USB coordinator and a new Zigbee device, but startup stops at "coordinator is not found" before any controlled diagnosis is done.

![Zigbee2MQTT dashboard showing a paired device and MQTT state](/images/service-detail-960.webp "Zigbee2MQTT device pairing verification")

## Check the Physical Connection and Port

First, confirm the USB coordinator is firmly seated in the host. If you use a USB extension cable, remove it and plug the coordinator directly into a different USB port. Then list the serial devices on the host with `ls -l /dev/serial/by-id/`. You should see an entry for your adapter. If the directory is empty or the entry is missing, the host is not detecting the coordinator, so the problem is physical or driver-related, not a Zigbee2MQTT setting.

## Verify the Configured Serial Path

Open your Zigbee2MQTT configuration and check the `serial` section, especially `port`. The path must exactly match the by-id entry from the previous step. A common mistake is leaving a placeholder like `/dev/ttyUSB0` when the actual adapter appears as `/dev/ttyACM0` or under a different by-id name. Correct the path, save the file, and restart Zigbee2MQTT. If startup still reports **zigbee2mqtt coordinator not found**, the adapter may be held by another process.

## Rule Out Port Conflicts

Stop any other service that might claim the serial port, such as another Zigbee2MQTT instance, a container, or a serial terminal. Then restart Zigbee2MQTT and watch the log. A successful start shows the coordinator firmware and IEEE address instead of the not-found error.

## Verification Test

After restarting, open the Zigbee2MQTT web interface and check that the coordinator status is online. Then try pairing your new device with permit join enabled. If the device appears, the coordinator is working.

## Rollback and Recovery

If the fix fails, restore your previous configuration file and reconnect the coordinator to its original port. Keep a backup of the working `configuration.yaml` before further changes. For guided diagnosis, [ask for help](/#consult).
