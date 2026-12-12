---
title: "Zigbee2MQTT Device Unavailable After Restart: Check the Coordinator Port First"
description: "All entities go unavailable after a Zigbee2MQTT or broker restart? Check the coordinator port and state restore, then verify with a controlled restart."
seo_title: "Zigbee2MQTT Device Unavailable After Restart: Fix the Coordinator Port"
seo_description: "All entities go unavailable after a Zigbee2MQTT or broker restart? Check the coordinator port and state restore, then verify with a controlled restart."
keywords:
  - "zigbee2mqtt device unavailable after restart"
date: 2026-12-12T11:24:14+08:00
publishDate: 2026-12-12T11:24:14+08:00
draft: false
categories:
  - "Smart Home"
category_slug: "smart-home"
---

## Troubleshooting

You paired a new Zigbee device through a USB coordinator, restarted Zigbee2MQTT or the broker, and now every entity shows unavailable. Start by checking whether the coordinator came back on the same port. Open your Zigbee2MQTT configuration and note the serial port value, for example /dev/ttyACM0 or /dev/ttyUSB0. Then compare it with the current device path on the host. If the path changed, the service cannot reach the coordinator, so no device can be reached either. Fix the port in the configuration, or better, use a stable by-id path, then restart Zigbee2MQTT. Next, confirm the coordinator actually reconnected: the log should show the adapter opening successfully and the network starting, not a repeated open failure. If the port is correct but the log shows the adapter opening and then no device traffic, check that state restore is enabled and that the database file was not replaced or cleared during the restart. A cleared database explains why a previously paired device is now missing. Also confirm the broker restart did not change the MQTT base topic or credentials, because entities will appear unavailable when Zigbee2MQTT cannot publish state. This is the usual cause of a **zigbee2mqtt device unavailable after restart** when the coordinator path is unstable. Verification test: restart only Zigbee2MQTT, wait for the network start message, then toggle the device and watch for a state message in the log. If state returns, the port was the fault. Rollback: if the change makes things worse, restore the previous serial port value and restart. If the device stays unavailable after these checks, [ask for help](/#consult).

![Zigbee2MQTT dashboard showing a paired device and MQTT state](/images/service-detail-960.webp "Zigbee2MQTT device pairing verification")
