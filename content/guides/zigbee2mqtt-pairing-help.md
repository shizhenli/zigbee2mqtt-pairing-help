---
title: "Zigbee2MQTT Pairing Failed: Coordinator, Permit-Join, Device, Logs"
description: "Trace a failed Zigbee2MQTT pairing from coordinator state through permit-join, device reset, and logs, then verify the join and roll back safely."
seo_title: "Zigbee2MQTT Pairing Failed: Trace the Join From Coordinator to Log"
seo_description: "Trace a failed Zigbee2MQTT pairing from coordinator state through permit-join, device reset, and logs, then verify the join and roll back safely."
keywords:
  - "zigbee2mqtt pairing failed"
date: "2026-11-13"
publishDate: "2026-11-13"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Smart Home"
category_slug: "smart-home"
---

When **zigbee2mqtt pairing failed** shows up in the log, the device never completed a join interview with the coordinator. In most cases the coordinator is not answering, permit-join is not active on the right channel, or the device was never put into pairing mode. Work through the four layers in order: coordinator, permit-join, device, logs.

## Quick triage: match the symptom to the layer

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| `zigbee-herdsman` startup error, adapter path missing | Coordinator not found or USB permission denied | `configuration.yaml` serial block and `ls -l /dev/serial/by-id/` |
| Log shows `Permit join enabled` but nothing else | Device not in pairing mode, or wrong channel | Device reset procedure and `advanced.channel` |
| `Failed to interview` or `Device announce` with no model | Weak signal or incomplete interview | Distance to a router, then re-interview |
| Device appears in UI, then disappears | Stale `database.db` entry or duplicate IEEE address | `data/database.db` and log lines around the announce |
| No MQTT messages after a successful join | Broker or topic problem, not pairing | Broker connection state in the log |

## Layer 1: confirm the coordinator is actually running

Pairing cannot start if the coordinator failed to open. Check the startup log before anything else:

```bash
# Docker install
docker logs zigbee2mqtt 2>&1 | head -n 40

# systemd install
journalctl -u zigbee2mqtt -n 40 --no-pager
```

Look for the adapter path and firmware line. If you see `Error: Failed to connect to the adapter` or a permission error, stop here and fix the coordinator first. The dedicated walkthrough for that failure is [Zigbee2MQTT Coordinator Not Found: Fix the USB Adapter Startup Error](/guides/zigbee2mqtt-pairing-help-zigbee2mqtt-coordinator-not-found-1794646048-3/).

Confirm the serial device exists and the service user can read it:

```bash
ls -l /dev/serial/by-id/
id zigbee2mqtt
```

On a bare-metal install, the `serial.port` value in `configuration.yaml` should point at the stable `/dev/serial/by-id/...` path, not `/dev/ttyUSB0`, which can change after a reboot.

## Layer 2: verify permit-join is open on the right channel

Permit-join is time-limited. Open the Zigbee2MQTT frontend, go to **Settings → Permit join**, and set it to 254 seconds or All. Alternatively, publish the request over MQTT:

```bash
mosquitto_pub -h localhost -t zigbee2mqtt/bridge/request/permit_join -m '{"value": true, "time": 254}'
```

The log should confirm it. If the message never appears, the bridge is not receiving MQTT commands, which is a broker problem rather than a pairing problem. See [Zigbee2MQTT MQTT Connection Fails: Fix Broker Publishing](/guides/zigbee2mqtt-pairing-help-zigbee2mqtt-mqtt-connection-1794646052-4/).

Also check `advanced.channel` in `configuration.yaml`. A device flashed or previously joined on a different channel will not be found. Changing the channel requires re-pairing every device on the network, so treat it as a last resort. If permit-join is open and the log stays silent, the fuller checklist is in [Zigbee2MQTT Permit Join: Why Your New Device Never Appears](/guides/zigbee2mqtt-pairing-help-zigbee2mqtt-permit-join-1794646040-1/).

## Layer 3: put the device into pairing mode correctly

Most failed joins are device-side. Reset the device per its manual, usually a long press until an LED blinks, and keep it within a metre of a mains-powered router or the coordinator during the interview. Battery devices that were previously paired to another hub will not join until factory reset.

Watch the log while you reset the device. A healthy attempt produces an announce line within seconds:

```
info  2024-05-12 10:14:02: Device '0x00158d000abc1234' joined
info  2024-05-12 10:14:02: MQTT publish: topic 'zigbee2mqtt/bridge/log', payload '{"type":"device_joined"}'
info  2024-05-12 10:14:05: Successfully interviewed '0x00158d000abc1234'
```

If you see `device_joined` but no successful interview, the device is too far from a router or the interview timed out. Move it closer and trigger a re-interview from the device page. If the device joins and then drops off, the follow-up diagnosis is in [Zigbee2MQTT Device Offline After Pairing: Diagnose the Drop-Off](/guides/zigbee2mqtt-pairing-help-zigbee2mqtt-device-offline-1794646056-5/).

## Layer 4: read the log for the exact failure point

Raise the log level temporarily in `configuration.yaml`:

```yaml
advanced:
  log_level: debug
```

Restart the service, attempt one pairing, then search the output:

```bash
docker logs zigbee2mqtt 2>&1 | grep -iE 'permit|joined|interview|error|failed'
```

Common patterns and what they mean:

- `Failed to interview` with a timeout: signal or distance problem.
- `Device already exists` with a different IEEE address: a stale entry in `data/database.db`.
- `No converter available`: the device is joined but unsupported by your Zigbee2MQTT version.
- Repeated `Device announce` with no interview: the device keeps resetting, often a weak battery.

## Safe repair, verification, and rollback

Before changing anything, back up the data directory:

```bash
cp -a /opt/zigbee2mqtt/data /opt/zigbee2mqtt/data.bak.$(date +%F)
```

Repair in this order, one change at a time: fix the coordinator path or permissions, open permit-join, factory reset the device, move it closer, then re-interview. If the device is stuck as a stale entry, remove it from the frontend before re-pairing rather than editing `database.db` by hand.

Verification pass condition: the log shows `Successfully interviewed` for the device's IEEE address, the device appears in the frontend with a model and link quality, and a state change on the device publishes to `zigbee2mqtt/<friendly_name>`.

If the network degrades after a change, stop the service, restore the backup, and restart:

```bash
systemctl stop zigbee2mqtt
rm -rf /opt/zigbee2mqtt/data
cp -a /opt/zigbee2mqtt/data.bak.2024-05-12 /opt/zigbee2mqtt/data
systemctl start zigbee2mqtt
```

![Zigbee2MQTT dashboard showing a paired device and MQTT state](/images/service-detail-960.webp "Zigbee2MQTT device pairing verification")

For multi-coordinator or large-network setups where pairing fails repeatedly, the [diagnostic kit](/diagnostic-kit/) covers log capture and network analysis. If you have worked through these layers and the join still fails, you can [book a consultation](/#consult) with the details from your debug log.

## FAQ

### Why does Zigbee2MQTT say permit join enabled but no device appears?

Permit-join only opens the network; it does not reset the device. The device must be factory reset and within range of a router. Check the log for any announce line during the reset window before assuming a coordinator fault.

### Can a device pair successfully but still be unusable?

Yes. A join can complete while the interview fails, leaving a device with no model or endpoints. Re-interview it from the device page, and if it still fails, check that your Zigbee2MQTT version supports the device.

### Does changing the Zigbee channel fix pairing failures?

Rarely. Channel changes only help when the device was previously joined on a different channel or when Wi-Fi interference is severe. It forces every existing device to re-pair, so exhaust coordinator, permit-join, and device checks first.

### Should I delete database.db to fix a failed pairing?

No. Deleting `database.db` removes every paired device and their network keys. Remove only the stuck device entry from the frontend, and keep a backup of the data directory before any repair.
