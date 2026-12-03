---
title: "Zigbee2MQTT MQTT Connection Errors: Diagnose Broker Publishing Before You Pair"
description: "Troubleshoot Zigbee2MQTT MQTT connection failures when the broker is unreachable or entities stay unavailable. Step-by-step checks and a verification test."
seo_title: "Zigbee2MQTT MQTT Connection Errors: Diagnose Broker Publishing Before You Pair"
seo_description: "Troubleshoot Zigbee2MQTT MQTT connection failures when the broker is unreachable or entities stay unavailable. Step-by-step checks and a verification test."
keywords:
  - "zigbee2mqtt mqtt connection"
date: 2026-12-03T11:16:08+08:00
publishDate: 2026-12-03T11:16:08+08:00
draft: false
categories:
  - "Smart Home"
category_slug: "smart-home"
---

You are pairing a new Zigbee device with a USB coordinator, but Zigbee2MQTT stops at the MQTT connection step and cannot publish to the broker, leaving entities unavailable.

## Check the Broker Address and Port
Open your Zigbee2MQTT configuration and confirm the mqtt server field matches the broker's actual host and port. For a local broker, use localhost or 127.0.0.1 with port 1883. If the broker runs in Docker, the host may be the container name or the host IP, not localhost. A wrong host or port will always fail before any device pairing can proceed.

## Verify Credentials and Access
Check the username and password in the same configuration block. Then test the broker directly: from the Zigbee2MQTT host, run `mosquitto_pub -h <broker> -p 1883 -u <user> -P <password> -t test -m hello`. If this returns a connection refused or not authorized error, the problem is credentials or broker access, not Zigbee2MQTT. If it succeeds, the broker is reachable and the issue is in Zigbee2MQTT's configuration or network path.

## Confirm the Network Path
If the broker is on another machine, ensure port 1883 is open and the broker listens on 0.0.0.0, not only 127.0.0.1. For Docker, check that Zigbee2MQTT and the broker share a network or that the host IP is used. A firewall blocking 1883 produces the same publishing failure.

## Verification Test
Restart Zigbee2MQTT and watch the log. A healthy **zigbee2mqtt mqtt connection** shows a successful connect message and no repeated reconnect attempts. Then publish a test message to the Zigbee2MQTT base topic and confirm it appears in your MQTT client. Entities should become available within a minute.

## Rollback and Recovery
If changes break startup, restore your previous configuration file from backup and restart. Keep the old broker settings until the new ones are verified. If the failure persists after these checks,

![Zigbee2MQTT dashboard showing a paired device and MQTT state](/images/service-detail-960.webp "Zigbee2MQTT device pairing verification")

[Ask for help](/#consult) with your log excerpt and broker details.
