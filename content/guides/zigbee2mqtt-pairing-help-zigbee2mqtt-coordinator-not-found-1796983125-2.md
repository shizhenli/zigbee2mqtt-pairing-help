---
title: "Zigbee2MQTT Coordinator Not Found: Diagnose USB Adapter Startup Failure"
description: "Zigbee2MQTT cannot open your USB coordinator on startup. Follow these checks to diagnose the failure, verify the fix, and recover safely."
seo_title: "Zigbee2MQTT Coordinator Not Found: Diagnose USB Adapter Startup Failure"
seo_description: "Zigbee2MQTT cannot open your USB coordinator on startup. Follow these checks to diagnose the failure, verify the fix, and recover safely."
keywords:
  - "zigbee2mqtt coordinator not found"
date: 2026-12-14T11:16:04+08:00
publishDate: 2026-12-14T11:16:04+08:00
draft: false
categories:
  - "Smart Home"
category_slug: "smart-home"
---

You started Zigbee2MQTT with a USB coordinator and a new Zigbee device, but startup stops at the coordinator is not found step before any controlled diagnosis is done.

![Zigbee2MQTT dashboard showing a paired device and MQTT state](/images/service-detail-960.webp "Zigbee2MQTT device pairing verification")

## Confirm the coordinator is visible to the host

Run `ls -l /dev/serial/by-id/` and look for an entry containing your adapter model, such as `usb-ITead_Sonoff_Zigbee_3.0_USB_Dongle_Plus`. If the directory is empty, the host does not see the USB device. Check the cable, try another USB port, and confirm the adapter LED is on. If the entry exists, note the exact path; it is the value your configuration must use.

## Check the configured port and permissions

Open your Zigbee2MQTT `configuration.yaml` and compare `serial.port` with the path above. A mismatch, such as `/dev/ttyUSB0` when the adapter enumerates as `/dev/ttyACM0`, produces this startup failure. Also confirm the user running Zigbee2MQTT is in the `dialout` group. If you recently changed the port, revert to the previous value before retesting.

## Rule out a port conflict

Stop other services that may hold the serial device, such as another Zigbee stack or a modem manager. Then restart Zigbee2MQTT and read the log. A successful start shows the coordinator firmware and IEEE address; a permission error or missing path means the issue is still host-side.

## Verification test

With the corrected port and permissions, restart Zigbee2MQTT. The log should report the coordinator as connected and list its firmware version. If it still fails, the **zigbee2mqtt coordinator not found** message confirms the adapter is not being opened, so return to the port path check rather than pairing the new device.

## Rollback and recovery

If a configuration edit caused the failure, restore the last working `configuration.yaml` and restart. Keep a backup of the serial section before further changes. For persistent cases, [Ask for help](/#consult) with your log excerpt and the `by-id` output.
