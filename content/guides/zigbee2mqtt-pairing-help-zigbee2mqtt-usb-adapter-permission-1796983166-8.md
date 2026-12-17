---
title: "Zigbee2MQTT USB Adapter Permission: Fix the Coordinator Not Found Error"
description: "Zigbee2MQTT cannot open your USB coordinator at startup? Fix the Linux permission error that blocks the adapter and get back to pairing your new Zigbee device."
seo_title: "Zigbee2MQTT USB Adapter Permission: Coordinator Not Found Fix"
seo_description: "Zigbee2MQTT cannot open your USB coordinator at startup? Fix the Linux permission error that blocks the adapter and get back to pairing your new Zigbee device."
keywords:
  - "zigbee2mqtt usb adapter permission"
date: 2026-12-17T11:16:01+08:00
publishDate: 2026-12-17T11:16:01+08:00
draft: false
categories:
  - "Smart Home"
category_slug: "smart-home"
---

You started Zigbee2MQTT with a new Zigbee device ready to pair, but startup stops at "coordinator is not found" because the USB adapter cannot be opened. This usually means the process lacks permission to access the serial device, not that the coordinator is broken.

## Check the adapter path and permissions

First, confirm the USB coordinator is detected. Run `ls -l /dev/serial/by-id/` and note the exact path, such as `/dev/serial/by-id/usb-...`. If the path is missing, reseat the adapter and check the cable before continuing.

Next, inspect the device node permissions with `ls -l /dev/ttyACM0` (or the node your adapter uses). The owner and group must match the user running Zigbee2MQTT. A common cause is that the service runs as a different user than the one you tested with. If the group is `dialout`, add your service user to it: `sudo usermod -aG dialout <user>`, then log out and back in. This is the core **zigbee2mqtt usb adapter permission** fix for most Linux installs.

## Verify the fix

Restart Zigbee2MQTT and watch the log. A successful start shows the coordinator being opened and the firmware version reported. If you still see "coordinator is not found," double-check the `serial.port` value in your configuration matches the by-id path exactly, and confirm no other process is holding the port.

## Rollback note

If you changed group membership or udev rules, revert those edits before trying a different adapter path, so you can isolate which change caused the failure.

![Zigbee2MQTT dashboard showing a paired device and MQTT state](/images/service-detail-960.webp "Zigbee2MQTT device pairing verification")

If the log still refuses to open the port after these checks, [Ask for help](/#consult) with your log excerpt and the output of the permission commands.
