---
title: "Zigbee2MQTT USB Adapter Permission: Fix Coordinator Access on Startup"
description: "Zigbee2MQTT cannot open your USB coordinator due to a permission issue? Follow these steps to diagnose and fix the zigbee2mqtt usb adapter permission error."
seo_title: "Zigbee2MQTT USB Adapter Permission Error: Coordinator Not Found Fix"
seo_description: "Zigbee2MQTT cannot open your USB coordinator due to a permission issue? Follow these steps to diagnose and fix the zigbee2mqtt usb adapter permission error."
keywords:
  - "zigbee2mqtt usb adapter permission"
date: 2026-11-30T09:15:35+08:00
publishDate: 2026-11-30T09:15:35+08:00
draft: false
categories:
  - "Smart Home"
category_slug: "smart-home"
---

You're setting up a new Zigbee device, but Zigbee2MQTT fails at the coordinator is not found step because it cannot open the USB adapter on startup. This usually points to a permissions problem.

## Check the adapter path and permissions

First, confirm the adapter path in your configuration.yaml (or via the frontend). It should be something like /dev/ttyUSB0 or /dev/ttyACM0. Then, run `ls -l /dev/ttyUSB0` (replace with your actual path). The output shows the owner and group. Typically, the device is owned by root and group dialout. If your Zigbee2MQTT user is not in the dialout group, it won't have access.

## Verify group membership

Check if the user running Zigbee2MQTT is in the dialout group with `groups`. If dialout is missing, add the user: `sudo usermod -a -G dialout your_username`. Log out and back in for changes to take effect. This is the most common **zigbee2mqtt usb adapter permission** fix.

## Test access directly

After adjusting permissions, verify by running `sudo -u your_username ls /dev/ttyUSB0`. If it lists the device without error, permissions are correct. Alternatively, use `sudo -u your_username cat /dev/ttyUSB0` and press Ctrl+C; if it doesn't immediately fail with permission denied, access is granted.

## Restart and verify

Restart Zigbee2MQTT. The coordinator should now be found. If it still fails, double-check the path and consider udev rules for persistent naming. If you need further assistance,

![Zigbee2MQTT dashboard showing a paired device and MQTT state](/images/service-detail-960.webp "Zigbee2MQTT device pairing verification")

[Ask for help](/#consult).

## Rollback note

If adding the user to dialout causes issues, you can revert with `sudo gpasswd -d your_username dialout`. Always ensure you have a way to regain access if needed.
