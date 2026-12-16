---
title: "Zigbee2MQTT MQTT Connection Failed: Fix Broker Publishing Before Pairing a New Device"
description: "Zigbee2MQTT cannot publish to the broker and entities stay unavailable after adding a new device. Diagnose the MQTT connection failure with targeted checks and a verification test."
seo_title: "Zigbee2MQTT MQTT Connection Failed: Fix Broker Publishing Before Pairing a New Device"
seo_description: "Zigbee2MQTT cannot publish to the broker and entities stay unavailable after adding a new device. Diagnose the MQTT connection failure with targeted checks and a verification test."
keywords:
  - "zigbee2mqtt mqtt connection failed"
date: 2026-12-16T11:15:59+08:00
publishDate: 2026-12-16T11:15:59+08:00
draft: false
categories:
  - "Smart Home"
category_slug: "smart-home"
---

You are pairing a new Zigbee device and Zigbee2MQTT stops with a broker error, so nothing publishes and entities remain unavailable.

![Zigbee2MQTT dashboard showing a paired device and MQTT state](/images/service-detail-960.webp "Zigbee2MQTT device pairing verification")

## Confirm the broker is reachable

From the machine running Zigbee2MQTT, test the broker port directly. For example, run `nc -vz 127.0.0.1 1883` or `nc -vz <broker-ip> 1883`. If the port is closed, the broker is not listening; start it or correct the host. If it opens, continue.

## Check credentials and client ID

Open your Zigbee2MQTT configuration and compare `mqtt.server`, `mqtt.user`, and `mqtt.password` with the broker's actual settings. A wrong password or a duplicate client ID causes an immediate rejection. Check the broker log for `not authorised` or `connection refused`. Those exact messages mean credentials or ACLs, not the Zigbee radio.

## Read the Zigbee2MQTT log

Restart Zigbee2MQTT and watch the first lines. A message such as `MQTT failed to connect` followed by an error code tells you whether it is a network, authentication, or protocol problem. If the log shows repeated reconnect attempts, the broker is reachable but rejecting the session.

## Verification test

Publish a test message from another client to the same broker on the base topic, for example `mosquitto_pub -h <broker-ip> -t zigbee2mqtt/bridge/state -m online`. Then check that Zigbee2MQTT's log shows a successful connection and that `zigbee2mqtt/bridge/state` appears as `online`. If that works, the **zigbee2mqtt mqtt connection failed** step is resolved and pairing can continue.

## Rollback and recovery

If a configuration change caused the failure, restore the previous `configuration.yaml` and restart. Keep the coordinator plugged in; do not re-pair devices until the broker connection is stable. If the broker log still rejects the client, [Ask for help](/#consult) with the exact log lines.
