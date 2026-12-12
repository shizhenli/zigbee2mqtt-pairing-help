---
title: "Zigbee2MQTT Message Not Published: Fix MQTT Connection Failures Before Diagnosis"
description: "Troubleshoot Zigbee2MQTT message not published errors when MQTT connection fails. Step-by-step checks to restore broker publishing and entity availability."
seo_title: "Zigbee2MQTT Message Not Published: Fix MQTT Connection Failures Before Diagnosis"
seo_description: "Troubleshoot Zigbee2MQTT message not published errors when MQTT connection fails. Step-by-step checks to restore broker publishing and entity availability."
keywords:
  - "zigbee2mqtt message not published"
date: 2026-12-12T09:25:14+08:00
publishDate: 2026-12-12T09:25:14+08:00
draft: false
categories:
  - "Smart Home"
category_slug: "smart-home"
---

You've paired a new Zigbee device with your USB coordinator, but Zigbee2MQTT can't publish to the broker and entities stay unavailable, leaving you stuck at the mqtt connection fails step.

## Check the MQTT Broker Connection

First, confirm Zigbee2MQTT is actually connected to your broker. Open the Zigbee2MQTT web interface and look at the top status bar. If it shows 'Disconnected' or a red indicator, the connection is down. Next, verify your configuration.yaml MQTT section: the server address, port, username, and password must match your broker's settings exactly. A common mistake is using localhost when the broker runs on another machine. Check the Zigbee2MQTT logs for messages like 'MQTT connect error' or 'Connection refused'. If you see 'ECONNREFUSED', the broker isn't reachable; if 'Not authorized', credentials are wrong.

## Verify Broker Reachability

From the machine running Zigbee2MQTT, test the broker with a simple command. For Mosquitto, run `mosquitto_sub -h <broker_ip> -p 1883 -u <user> -P <pass> -t '#' -v` in a terminal. If it connects and shows messages, the broker is fine. If it fails, fix the broker or network first. Also, ensure the broker allows connections from the Zigbee2MQTT host (check firewall rules).

## Test Publishing

Once the connection is restored, restart Zigbee2MQTT and watch the logs for 'Connected to MQTT server'. Then, trigger a device event (e.g., press a button) and check if the state updates in the web interface. If entities remain unavailable, manually publish a test message to a topic like `zigbee2mqtt/bridge/state` with payload `online` using an MQTT client. If that works, the issue was the connection; if not, revisit broker settings.

## Rollback and Recovery

If changes to configuration.yaml caused the failure, revert to the last working version and restart. Keep a backup of your configuration before editing. For persistent issues, [ask for help](/#consult) with your logs and configuration details.

![Zigbee2MQTT dashboard showing a paired device and MQTT state](/images/service-detail-960.webp "Zigbee2MQTT device pairing verification")

Remember, a **zigbee2mqtt message not published** error often stems from a simple broker connection problem—fix that first before deeper diagnosis.
