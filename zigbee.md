# Zigbee

This document covers the Zigbee coordinator: the hardware and firmware, how it connects to
Zigbee2MQTT, how to move the network onto another coordinator without re-pairing, and the alert
that watches it. To keep Zigbee2MQTT names in line with Home Assistant, see
[zigbee2mqtt-sync.md](zigbee2mqtt-sync.md).

## Coordinator

The coordinator is an SMLIGHT SLZB-06p10 (TI CC2674P10 radio) running SMLIGHT's ZeroStack
firmware. Its parts are the following:

- **Network:** Ethernet with PoE, on port 3 of the `USW Pro Max 16 PoE` in the server rack. The port's native network is IOT. The UniFi client is `Server Rack - Zigbee Coordinator`, with a DHCP reservation of `192.168.2.33`. Ethernet keeps the coordinator off Wi-Fi and away from the Home Assistant host's USB hub, which it shared with the Z-Wave stick.
- **Firmware:** SLZB-OS on the stick's ESP32, and ZeroStack on its radio. Update both on the stick's web UI under **Settings and Tools** > **Firmware update**. ZeroStack runs only on SMLIGHT hardware.
- **Mode:** on the stick's **Mode** page, **Connection mode** is **Ethernet connection** and **Radiomodule mode** is **Zigbee coordinator**. Don't choose **Zigbee Hub**, which runs the stick's built-in hub in place of Zigbee2MQTT.
- **Socket:** the **Z2M and ZHA** page serves the radio on TCP port 6638 at 115200 baud. Don't choose 921600 baud, because ZeroStack doesn't answer at that speed.

ZeroStack presents itself to Zigbee2MQTT as a Z-Stack 3.x coordinator (`ZStack3x0`), so
Zigbee2MQTT uses its `zstack` adapter. The `serial:` block in
`/config/zigbee2mqtt/configuration.yaml` points at the socket:

```yaml
serial:
  port: tcp://192.168.2.33:6638
  baudrate: 115200
  adapter: zstack
  disable_led: false
```

`advanced.transmit_power` is 9, the value from the previous coordinator, kept through the move
so that the move changed one thing fewer. SMLIGHT's suggested settings raise it to 20, the
radio's maximum.

Without a `serial:` block, Zigbee2MQTT looks for a coordinator on USB. A missing block is how the
previous USB stick worked, and with the SLZB it means Zigbee2MQTT finds nothing.

## Move the network to another coordinator

Zigbee2MQTT restores its `coordinator_backup.json` onto a blank coordinator that uses the same
adapter driver, carrying over the channel, the PAN ID, the network key, the coordinator's IEEE
address and the devices' link keys, so no device needs re-pairing. A move between drivers, for
example from `zstack` to `ember`, is not restored this way.

To move the network, do the following:

1. Flash and configure the new coordinator before it joins anything. Flashing erases the radio's copy of a network.
2. Stop the Zigbee2MQTT add-on and wait for it to stop. It writes `coordinator_backup.json` as it shuts down, which can take 30 seconds or more over a network adapter.
3. Copy `/config/zigbee2mqtt/` (without `log/`) off the host, so that you can go back.
4. Unplug the old coordinator. Two coordinators running the same network conflict.
5. Point the `serial:` block at the new coordinator. Leave the channel, PAN ID and network key settings unchanged.
6. Start the add-on, and look for `zigbee-herdsman started (restored)` in the log.

Mains devices answer within a minute. A few pings fail with `NWK_NO_ROUTE` while routes rebuild,
and battery devices report when they next wake.

`ha apps logs` keeps only the last 100 lines, and with `zh:zstack` debug logging on, startup
fills them in seconds. Read the full run from Zigbee2MQTT's own log instead:
`/config/zigbee2mqtt/log/<start time>/log.log`.

To go back to the previous coordinator, repeat the steps in the other direction, using the backup
that Zigbee2MQTT wrote on its last stop. An older backup lacks the link keys of devices paired
since.

## Channel access failures

`MAC_CHANNEL_ACCESS_FAILURE` (0xe1) means the coordinator could not find the channel clear to
transmit. Commands sent during a burst fail after about 9 s, so an automation that sends one and
doesn't check the result fails silently.

The alert [_Zigbee coordinator channel access failures_](observability.md#zigbee-coordinator-channel-access-failures)
emails on each burst. The bursts on the previous coordinator, and the move to the SLZB, are in
[_2026-12-08: coordinator moved to the SLZB-06p10_](history.md#2026-12-08-coordinator-moved-to-the-slzb-06p10)
and [issue #49](https://github.com/tomwilkie/home/issues/49).
