---
title: "Zigbee2MQTT Device Unavailable After Restart: Repair the Stale Pairing"
description: "Diagnose why a paired Zigbee device drops to unavailable after a Zigbee2MQTT restart, then repair the stale pairing and verify it survives the next reboot."
seo_title: "Zigbee2MQTT Device Unavailable After Restart: Stale Pairing Fix"
seo_description: "Diagnose why a paired Zigbee device drops to unavailable after a Zigbee2MQTT restart, then repair the stale pairing and verify it survives the next reboot."
keywords:
  - "zigbee2mqtt device unavailable after restart"
date: "2026-11-16T10:13:03+08:00"
publishDate: "2026-11-16T10:13:03+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Smart Home"
category_slug: "smart-home"
---

A device that worked before the restart and now shows `unavailable` in the Zigbee2MQTT frontend is almost always a stale pairing: the device's network address or interview data no longer matches what the coordinator expects, so state requests time out. The restart itself rarely breaks the radio link; it exposes a mismatch that was already there.

If you are seeing **zigbee2mqtt device unavailable after restart**, treat it as a data-consistency problem first and a radio-range problem second. Most cases resolve by re-interviewing the device or clearing the broken entry and re-pairing it, not by moving the coordinator.

## Quick triage before you touch anything

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Device shows `unavailable` immediately after restart, was fine before | Stale entry in `database.db` or `state.json`; interview data lost | `data/log/zigbee2mqtt.log` for `interview` or `Failed to ping` lines |
| Only one device affected, others fine | That device's parent router changed or its entry is corrupt | `zigbee-herdsman` network map and the device's `last_seen` value |
| All devices unavailable after restart | Coordinator did not start, or MQTT broker not reachable | Startup log for `Coordinator` and `MQTT` connection lines |
| Device unavailable only after a host reboot, not a Zigbee2MQTT restart | USB adapter path changed (`/dev/ttyUSB0` became `/dev/ttyUSB1`) | `serial.port` in `configuration.yaml` and `ls -l /dev/serial/by-id/` |
| Device returns briefly then drops again | Weak link to parent router, or device re-joined under a new address | Signal quality in the frontend and the device's `ieee_address` in the log |

## Reproduce the failure and read the logs

The goal is to confirm the failure is deterministic and to capture the exact error before changing configuration. Restart the service the same way you normally would, then read the log tail.

```bash
# Docker install
 docker restart zigbee2mqtt
 docker logs --tail 200 zigbee2mqtt

# systemd / bare-metal install
 sudo systemctl restart zigbee2mqtt
 sudo journalctl -u zigbee2mqtt -n 200 --no-pager

# Log file inside the data directory
tail -n 200 /opt/zigbee2mqtt/data/log/zigbee2mqtt.log
```

Look for these specific lines and what they mean:

- `Failed to ping '<friendly_name>'` — the coordinator sent a request and got no reply. This is the classic stale-pairing signature.
- `Interview failed for '<friendly_name>'` or `Device ... not found in database` — the entry exists in `state.json` but the interview data is incomplete or missing.
- `Coordinator failed to start` or `Error: No such file or directory, cannot open /dev/ttyUSB0` — the adapter is not present at the configured path. That is a coordinator problem, not a device problem; see [Zigbee2MQTT Coordinator Not Found: Fix the USB Adapter Startup Error](/guides/zigbee2mqtt-pairing-help-zigbee2mqtt-coordinator-not-found-1794646048-3/).
- `MQTT publish failed` or repeated reconnect attempts — the device may be fine and only the state reporting is broken. Compare with [Zigbee2MQTT Message Not Published: When the Broker Connection Fails](/guides/zigbee2mqtt-pairing-help-zigbee2mqtt-message-not-published-1794661271-4/).

Confirm the device's entry in the database before you change anything:

```bash
# Inspect the persisted device list (read-only)
cat /opt/zigbee2mqtt/data/database.db | head -c 2000

# Check when the device was last seen in the frontend state
curl -s http://localhost:8080/api/devices | jq '.[] | select(.friendly_name=="kitchen_sensor")'
```

If `last_seen` is hours or days old and the device is mains-powered, the pairing is stale. If `last_seen` updates but the state still reads `unavailable`, the problem is in the reporting path or the entity mapping, not the radio link.

## Repair the stale pairing safely

Work in this order. Stop as soon as the device responds, because each step changes persisted state.

1. **Re-interview the device in place.** In the frontend, open the device, click the three-dot menu, and choose *Re-interview*. Watch the log for `Interview successful`. This rebuilds the endpoint and cluster data without removing the pairing. It fixes most stale-entry cases where the device is still physically reachable.
2. **Ping the device.** Use the *Ping* action in the same menu. A successful ping with a reported `last_seen` timestamp is your first confirmation that the radio path works.
3. **Check the parent router.** If the device is a battery sensor and its parent is a router that was also restarted, the device may be waiting to rejoin. Open the network map and confirm the parent is present and online. An empty or partial map points to a coordinator or router issue; see [Zigbee2MQTT Network Map Empty: Why the Coordinator and Routers Don't Appear](/guides/zigbee2mqtt-pairing-help-zigbee2mqtt-network-map-empty-1794661259-1/).
4. **Remove and re-pair only if steps 1–3 fail.** Removing the device deletes its entry and its entity history. Before you do it, back up the data directory:

```bash
sudo systemctl stop zigbee2mqtt
sudo cp -a /opt/zigbee2mqtt/data /opt/zigbee2mqtt/data.backup.$(date +%F-%H%M)
sudo systemctl start zigbee2mqtt
```

Then remove the device in the frontend, enable permit join, and put the device into pairing mode. If the device never appears during permit join, the problem is on the join side, not the restart side; follow [Zigbee2MQTT Permit Join: Why Your New Device Never Appears](/guides/zigbee2mqtt-pairing-help-zigbee2mqtt-permit-join-1794646040-1/).

5. **Re-interview after pairing.** A fresh join can complete before the interview finishes. Wait for `Interview successful` in the log before you test state reporting.

### Verification pass condition

The repair is complete only when all of these are true after a second, clean restart:

- The device shows its normal state in the frontend, not `unavailable`.
- `last_seen` updates within the device's normal reporting interval.
- The log contains no `Failed to ping` or `Interview failed` lines for that device after startup.
- A manual state change (button press, sensor trigger) appears in the MQTT topic for that device.

If the device passes after re-interview but fails again on the next restart, the entry is being overwritten at shutdown. Check that the data directory is writable and not on a volume that resets, and confirm `advanced.last_seen` and database settings are not being reset by an environment variable or compose file.

### Rollback

If the re-pair made things worse, restore the backup and restart:

```bash
sudo systemctl stop zigbee2mqtt
sudo rm -rf /opt/zigbee2mqtt/data
sudo cp -a /opt/zigbee2mqtt/data.backup.YYYY-MM-DD-HHMM /opt/zigbee2mqtt/data
sudo systemctl start zigbee2mqtt
```

You will be back to the pre-repair state, including the stale entry. That is expected; it gives you a known baseline to try a different fix.

## When the device is reachable but still unavailable

A device that answers pings but stays `unavailable` usually has a reporting or entity problem rather than a pairing problem. Check the device's `definition` in the frontend: if it shows as unsupported or has no exposes, the interview data is incomplete and a re-interview is the correct fix. If exposes are present but state never updates, compare the device's behavior with [Zigbee2MQTT Device Not Responding After Pairing: A Step-by-Step Fix](/guides/zigbee2mqtt-pairing-help-zigbee2mqtt-device-not-responding-1794646044-2/), which covers the reporting path in more detail.

For battery devices, also check that the device is not in a deep sleep cycle that outlasts the availability timeout. Increasing the availability timeout in `configuration.yaml` under `availability` is a legitimate fix for slow-reporting sensors, but it masks a weak link if the device is also dropping off the network.

![Zigbee2MQTT dashboard showing a paired device and MQTT state](/images/service-detail-960.webp "Zigbee2MQTT device pairing verification")

## FAQ

### Why does my Zigbee2MQTT device go unavailable only after a restart?

Because the restart forces the coordinator to re-establish state from the persisted database. If the device's stored address or interview data is stale, the first state request after startup times out and the frontend marks it unavailable. The device may have been silently unreachable for a while before the restart; the restart just made it visible.

### Does re-interviewing a device remove it from my automations?

No. Re-interview keeps the same `friendly_name` and entity IDs, so automations and dashboards continue to work. Removing and re-pairing does delete the entry and its history, which is why you back up the data directory first and prefer re-interview.

### Can a USB adapter path change cause a single device to go unavailable?

Not directly. A changed adapter path stops the coordinator from starting, which makes every device unavailable. If only one device is affected, the adapter is running and the problem is specific to that device's entry or its parent router.

### How do I know whether to fix the pairing or the network?

Ping the device and check `last_seen`. A reply means the radio path works and the pairing data is the suspect. No reply, with other devices fine, means the device's link to its parent is the suspect. No reply and all devices unavailable means the coordinator or broker is the suspect.

## Escalation

If you have worked through re-interview, re-pair, and a clean restart without a stable result, the remaining variables are usually environmental: adapter firmware, USB extension and interference, or a coordinator with too many children. For multi-coordinator or large-network setups, the [diagnostic kit](/diagnostic-kit/) collects the logs and topology needed to narrow it down. If you would rather walk through the logs with someone, you can [book a session](/#consult) and bring the startup log and the device's `last_seen` history.
