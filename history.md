# History

This file records how the rules in the other documents came about: incidents, outage timelines,
test-run results and superseded designs. `CLAUDE.md` does not import it, so it stays out of
context unless you read it on purpose. The other documents state the current design. If this
file and another document disagree, the other document wins.

Entries are dated records, grouped by area, oldest first within each area.

## Network security

### VLAN moves

The back-garden camera moved off the main network onto the Cameras VLAN (`192.168.3.211`) so
that the camera containment rules apply to it.

The Hive Hub moved off the main network onto the IOT VLAN (`192.168.2.125`, DHCP, wired on
`Basement Switch` port 8, port isolation on). The Hive integration is cloud-only, so the hub
needs only internet access and no Home Assistant exception. During the move, reassigning the
port's VLAN did not drop the link, so the hub kept its old-subnet lease and lost its gateway.
Bouncing the switch-port link forced a fresh lease, and a manual power-cycle made the hub
register with its cloud again.

### Containment blocks dropped return traffic

UniFi created `Block IOT to LAN` and `Block Cameras to LAN` with `connection_state_type: ALL`.
That dropped the `ESTABLISHED` and `RELATED` returns of LAN-initiated flows and silently broke
Internal to IOT for every main-LAN host except Home Assistant, which survived because its allow
sat above the block at index 10000. AirPrint to the HP printer on the IOT VLAN failed while Home
Assistant worked. The LAN client's SYN reached the device and the device answered, but the reply
was dropped and the flow hung in `SYN_RECV`. Setting both blocks to `CUSTOM` with `NEW` and
`INVALID` fixed it with containment intact.

### Public DNS and the first DNS blocks

IOT devices were found going directly to public DNS (8.8.8.8, 8.8.4.4, 1.1.1.1, 1.0.0.1,
9.9.9.9, 149.112.112.112 and others), including DoH on port 443, bypassing the gateway resolver,
so their lookups did not reach CoreDNS and could not be logged. Two BLOCK rules were added above
the ALLOW. Several devices, including the Hive Hub (`.125`) and the Kitchen Display (`.18`),
retried public DNS rather than falling back, and had degraded resolution until the DNAT redirect
gave them a local answer.

At that time UniFi's Insights Flows, and the `unifi_get_traffic_flows` tools, returned only
blocked flows on this console, even for a custom ALLOW with logging, so the logged ALLOW and the
syslog pipeline to Loki were built to capture per-flow destinations.

### Public NTP

IOT devices were sending about 100 flows an hour to public NTP. The worst were the Prusa camera
(`.67`), the WiiM (`.10`) and the two aircons, which poll public servers whatever DHCP says.
chrony, DHCP option 42, the udp port 123 redirect and `Block IOT NTP to Internet` followed. The
redirect was verified by the WiiM and the Prusa camera appearing in chrony.

### DNAT redirect

An earlier note, based on Scott Helme's same-subnet Pi-hole example, said the redirect needed
MASQUERADE. It does not, because the target is on a different subnet.

The drift alert was tested by removing the DNAT: the alert fired, then resolved on restore.

The catch-all ALLOW has been deleted and re-created twice to put it last again, when the NTP
block and then the No-Internet block were added. Its earlier policy IDs were
`6a3502dc2753ee32cc1f2955` and `6a3676352753ee32cc2398b6`.

### Per-device block: the OON design that did not enforce

The per-device block was first built as a MAC-based client group (`IOT - No Internet`) and an
OON policy with `secure.internet.mode: TURN_OFF_INTERNET`. It was configured correctly, with
every MAC and the clients tagged into the group, and it did not enforce. OON-generated rules are
predefined, so the block landed at index 30001, after the custom catch-all ALLOW at index 10005,
which matched every packet first. The schedule was not the cause: the rules were
`schedule: null`. The OON policy and the client group were deleted and replaced with the custom
client-MAC rule.

The WAN drop was verified for the original 12 devices: no hits in
`{log_type="firewall", rule="Log IOT to Internet (ALLOW)"}`, active drops in
`{log_type="firewall", rule="Block IOT No-Internet Devices"}`, and the aircons and Norman
shutters still responsive.

At the time, `unifi_create_firewall_policy` failed with `redact_sensitive_fields() got an
unexpected keyword argument 'include_sensitive'`, so the rule was created through the raw v2
API.

### 2026-09-19: AirGradient removed from the block

Tom's Office - AirGradient (`.177`, `34:b7:da:9f:7e:10`) was in the original block list, because
its Home Assistant path is the local API. It was removed to restore its internet access.

### 2026-10-01: Checks made during the docs clean-up

- `unifi_create_firewall_policy` and `unifi_delete_firewall_policy` worked on `unifi-network-mcp` 0.20.9, tested with a disabled throwaway policy. The preview accepted a `CLIENT` MAC source. The reorder tool was not retested.
- `unifi_get_traffic_flows` returned allowed and blocked flows for the IOT network, including allowed local flows with no policy attached.
- The IOT network's DHCP DNS server and NTP server were both `192.168.0.12`.
- The port 53 and port 123 blocks had no hits in seven days, and Traffic Flows showed IOT DNS flows to public resolvers marked `local` and allowed, which is the redirect at work.

### 2026-10-17: Nursery network for the eufy baby camera

The eufy baby camera and monitor in the nursery were on the `iot` SSID. Traffic Flows and the
firewall log showed both talking only to eufy's cloud: HTTPS to `care-app-eu.eufylife.com` and
UDP to three AWS relay addresses on port 32100, the ThroughTek Kalay protocol, plus LAN streaming
from the phones, which `LAN to IOT` allows. There was no gateway-visible traffic between the two
devices, and the monitor moved about 150 KB a day, which is not video. The likely reading is that
the monitor receives video over the devices' own 2.4 GHz radio and uses WiFi only for the cloud.
Neither device appeared in the AdGuard query log, which is #2.

To let the pair talk locally, a `nursery` SSID with Client Device Isolation off was created on
the IOT VLAN and both devices moved to it. That reopened a gap: an unisolated wireless client on
the IOT VLAN reaches the wired IOT devices, because switch-port isolation only blocks traffic
between isolated ports. The fix was a Nursery network (VLAN 5, `192.168.5.0/24`) in the IOT zone,
the SSID repointed at it, a logged `Block IOT Inter-Network` policy as the auditable copy of the
predefined intra-zone block, and the DNAT redirect script extended to `br5`. Creating the network
through the MCP server rejected `mdns_enabled` as read-only, so the network came up with mDNS
reflection on. After the SSID move, the monitor's flows carried a second source address,
`192.168.32.222`, on about half its relay keepalives, which looks like the monitor's own pairing
interface leaking out of its WiFi uplink; harmless, but worth knowing if it misbehaves.

### 2026-10-31: IOT DNS bypassed AdGuard

The AdGuard query log held only a handful of IOT clients (#2), mostly the WiiM and the two Arylic
LP10s. Loki matched AdGuard's own query log exactly, so the Alloy pipeline was not at fault.
Conntrack on the gateway showed the cause: the Dyson fan's query to `192.168.0.12:53` was answered
from `127.0.0.1:1053`, the gateway's CoreDNS. The UniFi content-filter profile `IOT`, which
blocked the `ADVERTISEMENT` category, had put `192.168.2.0/24` in the `dnsfilter` ipset, and
UniFi's `DNSFILTER` chain DNATed that subnet's DNS to CoreDNS. Our redirect rule ends the chain
for DNS addressed elsewhere, so the speakers with hardcoded public resolvers reached AdGuard,
while every device that used the DHCP resolver was hijacked. The Nursery network had no profile,
which is why the eufy monitor did appear.

The `IOT` profile was disabled. Within minutes the Dyson fan, the Kitchen Display, the VELUX
gateway and the AirGradient appeared in AdGuard and in Loki.

The same day, #29 (no blocked queries) was closed: protection was on, the AdGuard DNS filter held
about 185,000 rules and blocked `doubleclick.net` on test, and the IOT devices that reached
AdGuard looked up nothing on the list. The LogQL in that issue filtered on a top-level `Reason`,
which the on-disk log does not have; a blocked line carries `Result.IsFiltered: true`.

### 2026-11-11: UniFi OS 6.0.17 and intrusion detection

The UDM upgraded itself overnight to UniFi OS 6.0.17 and UniFi Network 11.0.99, rebooting at
about 05:02. `network-security.md` said an upgrade wipes `/etc` and that `install.sh` had to be
re-run. It did not: `/etc/systemd/system/iot-redirect.service` kept its June timestamp and was
still enabled, the unit ran at boot and logged "applied IOT DNAT", and all six DNAT rules for
`br2` and `br5` were in place. The root filesystem is an overlay whose writable layer survives
the upgrade. iptables is still the legacy build (1.8.7). Network 11 re-keyed every Network
object (networks, WLANs, firewall policies, zones and groups) with a UUID, so the 24-character IDs
in the docs were replaced.

The same day, IDS was turned on in **Notify** mode for IOT, Nursery and Cameras, with the 26,656
Standard signatures and every category selected. The plan is to review its detections for a week
or two and then decide whether to move to **Notify and Block**. The setting had to be made in the
UniFi UI, through the cloud console in Chrome: the MCP server cannot set the network scope, and a
`PUT` to the raw settings API returned `ok` but ignored it.

While reading the IPS settings, `ad_blocking_configurations` still listed the IOT network, and
the **Content Filter** page still has the `IOT` filter with **Ad Block** ticked, greyed out. That
is the profile disabled on 2026-10-31; the settings API keeps listing a disabled profile's
network.

### 2026-11-12: PMF on the cameras WLAN

Ubiquiti's specifications for the G4 Doorbell Pro (firmware 4.72.38) don't say whether it
supports PMF, and UniFi's client record has no field for it. The `cameras` WLAN was switched from
PMF disabled to optional, and the Ground Floor AP then listed the doorbell with the `[MFP]` flag,
so it had negotiated PMF. The WLAN was then set to required. The doorbell reconnected within
seconds with `[MFP]`, and Protect showed it connected and recording.

The same day, a network audit found that UniFi's settings API listed the IOT network under ad
blocking. `ipset list dnsfilter` on the gateway held only `192.168.0.0/24`, so IOT DNS still went
to AdGuard. The listing is the disabled profile described in
[_2026-11-11: UniFi OS 6.0.17 and intrusion detection_](#2026-11-11-unifi-os-6017-and-intrusion-detection).

### 2026-11-12: Eufy vacuum replaced the Deebot

The Kitchen Deebot X9 Pro Omni stopped working and was replaced by a Eufy S1 Pro (`MACH-R1`,
`70:68:71:ec:90:54`) on the `iot` WLAN. The HACS integration
`tkoba1974/ha-eufy-robovac-s1-pro` v1.0.6 signed in to the Eufy cloud and loaded, but created no
entities and logged `Could not find device ... Available devices: none`. It finds a device's IP
address only from Tuya UDP broadcasts, which do not reach Home Assistant on the Default network.
The `tomwilkie/ha-eufy-robovac-s1-pro` fork added a `host` option, proposed upstream as
[tkoba1974/ha-eufy-robovac-s1-pro#29](https://github.com/tkoba1974/ha-eufy-robovac-s1-pro/pull/29),
and the vacuum connected on TCP 6668 with no firewall change, because `LAN to IOT` allows it.

The Deebot's Matter device and its UniFi tracker were removed. Removing the device also deleted
the `history_stats` entry behind `sensor.kitchen_vacuum_cleaning_time`, as the Ecovacs removal
did on 2026-07-18, so it was re-created and renamed to take the ID back. The Eufy entities took
the `kitchen_vacuum` IDs, so the dashboards, `input_datetime.kitchen_vacuum_last_run` and the
vacuum automations needed no edits. The rule is in
[_Cross-VLAN discovery_](network-security.md#cross-vlan-discovery).

### 2026-11-22: Eufy vacuum moved to Eufy Clean

The fork showed `vacuum.kitchen_vacuum` as `error` with `error_code: 280` while the Eufy app
showed no error, because it treats any DPS 6 value of 100 or more as an error. Eufy Clean
(`jeppesens/eufy-clean` v1.13.1, domain `robovac_mqtt`) reads errors from DPS 177 with an S1 Pro
code table, reported the vacuum `docked` with `error_code: 0`, and adds room cleaning, a live
map and the robot camera. It was installed from the Marketplace, given the local Tuya host, and
the fork's entry and repository were removed.

Removing the fork's device deleted the `history_stats` entry behind
`sensor.kitchen_vacuum_cleaning_time` for the third time, so it was restored from an ha-mcp
per-helper backup, which took the ID back. The new entities came up as
`*.kitchen_kitchen_vacuum_*` and were renamed to `*.kitchen_vacuum_*`. The integration's own
last-run duration sensor became `sensor.kitchen_vacuum_last_cleaning_time`, because the
`history_stats` sensor holds `sensor.kitchen_vacuum_cleaning_time`. The fork's running-status,
dirty-water-tank and auto-return entities have no equivalent and nothing used them. The
automations and dashboards needed no edits.

The room list was empty after setup and after a reload with the fork removed, and is expected to
arrive after the vacuum's next run.

### 2026-12-06: Camera port hardening

The r/UnifiProtect post
[_Don't forget to limit access to your network if your cables are outside_](https://www.reddit.com/r/UnifiProtect/comments/1yc5pb7/dont_forget_to_limit_access_to_your_network_if/)
pointed out that an outdoor camera cable is a way onto the network, and its comments recommended blocking tagged VLANs on camera ports, **Lock Port to UniFi Device** and
disabling unused ports. An audit against that list found the VLAN, the firewall zone, the
internet block and port isolation already in place, and the following gaps:

- **Tagged VLANs:** `Garage Switch` ports 5 and 7 and `Basement Switch` port 3 had `tagged_vlan_mgmt: auto`, which allows every network. They were set to `block_all`. Every camera stayed connected and recording.
- **Unused ports:** `Garage Switch` ports 1, 2, 3, 4, 6 and 10 had no link and were disabled. The first attempt sent `forward: disabled`, which the controller rewrote to `all`. The field the UI writes is `port_security_enabled: true` with no MAC addresses, found by reading the Network web app's code on the gateway.
- **Stale override:** `Basement Switch` port 8 was still set to IOT with isolation for a device that had been removed. Its override was deleted.
- **Port lock:** not applied. Neither `USWED37` switch reports `switch_caps.feature_caps2`, which the UI checks before it offers the lock, and Port Manager confirmed it: a camera port's **Port Security** section holds only **Port Isolation**, while a `USW Pro Max 16 PoE` port also lists **Lock Port to UniFi Device**, **MAC Address Filter** and **Client Authentication (802.1X)**.

Port Manager also showed "Port Isolation cannot block traffic between port 1-4 and 5-9 on this
device" on the `USWED37` switches. The cameras on the `Garage Switch` share a group. On the
`Basement Switch` the camera and the alarm module are in different groups, but they are on
different VLANs, so the firewall separates them.

Shrinking the Cameras DHCP pool to the number of cameras, which the post also did, was rejected.
The rules are in [_Wired port hardening_](network-security.md#wired-port-hardening) and
[_Switch port overrides_](access-home-assistant.md#switch-port-overrides).

### 2026-12-07: Remote access tightened after an audit

An audit of the ways into Home Assistant from the internet led to the following changes:

- **Gateway VPNs:** the UDM's WireGuard server and Teleport were both enabled and neither was in use as the route home, so both were disabled. The gateway had no port forwards and no NAT rules, and UPnP was off. The rule is in [_Gateway VPN servers_](network-security.md#gateway-vpn-servers).
- **Cloudflare TLS:** the public hostname answered plain HTTP with the page instead of a redirect, and accepted TLS 1.0 and 1.1. **Always Use HTTPS** was turned on and **Minimum TLS Version** set to TLS 1.2. A test from outside then got a 301 redirect for HTTP and a refused handshake for TLS 1.0 and 1.1. HSTS was left off, as described in [_Remote access_](access-home-assistant.md#remote-access).
- **Doorbell webhook:** removed, as recorded in [_2026-12-07: Doorbell webhook removed_](#2026-12-07-doorbell-webhook-removed).
- **Front-door snapshot:** `automation.front_door_notification` saved its snapshot under `/config/www`, so the last picture of the front door was readable at `/local/snapshots/frontdoor.jpg` on the public hostname without a login. The automation was changed to save under `/media` and the old file was deleted. Cloudflare had cached the file for 31 days and kept serving it until a custom purge of its URL, after which the URL returned 404. The rule is in [_`automation.front_door_notification`_](notifications.md#automationfront_door_notification).
- **User accounts:** the `Kitchen Tablet` user, left over from the display retired on 2026-11-14, was deleted. Rachana enrolled in TOTP, so every account that can sign in from the internet has a second factor.
- **Alloy's token:** Alloy scraped `/api/prometheus` with a long-lived token of the owner account. It now uses a token of a dedicated `Alloy` user that is not an administrator and is local-only, and the scrape returned the same series. The variable is described in [_Environment variables_](observability.md#environment-variables).
- **go2rtc debug page:** `configuration.yaml` had a `go2rtc:` block with `debug_ui: true` and a guessable password, which served go2rtc's debug page on port 11984 of every address. The block was removed, which returns the built-in go2rtc to its defaults.
- **Grafana Cloud's token:** removed along with the datasource that used it, as recorded in [_2026-12-07: Cars dashboard stopped pulling from Home Assistant_](#2026-12-07-cars-dashboard-stopped-pulling-from-home-assistant).

### 2026-12-07: Home Assistant ports closed to IOT and Cameras

The same audit found that `IOT to Home Assistant` and `Cameras to Home Assistant` allowed every
port on `192.168.0.12`, which put each service on the host within reach of any device on those
networks. Two changes followed:

- **WebRTC Camera removed.** The WebRTC Camera integration from HACS ran its own copy of go2rtc, whose API on port 1984 and RTSP server on port 8554 took no login. No dashboard used its `custom:webrtc-camera` card after the [`kitchen-home` dashboard was retired](#2026-11-14-kitchen-home-dashboard-retired), so the config entry, the HACS repository and the `go2rtc-1.9.9` binary it had downloaded to `/config` were removed. The go2rtc that Home Assistant Core runs for its own camera streams is unaffected.
- **Firewall narrowed.** `IOT to Home Assistant` was limited to a port group and `Cameras to Home Assistant` was deleted.

The port list came from the gateway's Traffic Flows, which held a week of UDP and about three days
of TCP from IOT to `192.168.0.12`:

| Destination | Source | Outcome |
|---|---|---|
| UDP 53 | Every IOT and Nursery device | Allowed |
| UDP 123 | The custom ESPHome devices | Allowed |
| UDP 5140 | The custom ESPHome devices, 1829 flows in the week | Allowed |
| TCP 8123 | Voice assistants and the doorbell, 44 downloads of about 79 KB at the times the doorbell rang | Allowed as port 80, which Home Assistant moved to on 2026-12-06 |
| TCP 8097 | None seen, because nothing played through Music Assistant in the window | Allowed, as Music Assistant's configured stream port |
| TCP 32768 and later | The WiiM speaker only, 414 flows to ten ports | Blocked; most likely UPnP event callbacks |
| UDP 30000 | The air conditioners, 12 flows with no reply | Blocked |

No IOT device connected to the MQTT broker, SSH or any add-on web UI, and the Cameras network
made no connection to Home Assistant at all. The gateway's connection tracker showed no open
device-started connection outside the list. It did show connections from the voice assistants'
port 8928 and the dryer's port 443, which Home Assistant had started and the tracker had picked
up in the middle. The rule is in
[_Ports that IOT reaches on Home Assistant_](network-security.md#ports-that-iot-reaches-on-home-assistant).

### 2026-12-22: Gateway admin ports closed to IOT and Cameras

A security review found that UniFi's predefined policies let IOT, Nursery and Cameras reach every
port on the gateway. A laptop on the `iot` SSID had connected to the admin page and SSH.

The port lists came from the gateway's Traffic Flows, which held about four days:

| Source | To the gateway | Outcome |
|---|---|---|
| Cameras | TCP 6666, 7442, 7444 and 7550 | Allowed, for UniFi Protect |
| Cameras | UDP 53 and 67 | Allowed |
| Cameras | UDP 33435 to 33437 | Allowed, as traceroute |
| IOT | UDP from port 5353 to a high port, from most devices | Allowed, as replies to the mDNS reflector |
| IOT, Nursery | UDP 67 | Allowed |
| IOT, Nursery | ICMP, mostly from the eufy baby camera and the Elgato light | Allowed |

The allow policies went in first, then `Block IOT to Gateway`, then `Block Cameras to Gateway`,
with a check after each. No device went offline, ESPHome discovery returned the same devices, and
the cameras stayed connected.

The first set of policies missed the cameras' replies to UniFi discovery, which Traffic Flows did
not show. The block log did: 1143 lines in 20 minutes, all from UDP port 10001 to a high port. The
replies got their own policy, and so did the gateway's own discovery broadcasts, which it receives
back. The two blocks went from about 2,300 log lines in 10 minutes to about 130.

A laptop on the `iot` SSID then found every tested TCP port closed on `192.168.2.1` and
`192.168.0.1` except 53, which the DNAT redirect sends to AdGuard. The first run showed
`192.168.0.1` open, because the laptop's tunnel route carried the test, so the run was repeated
with the Wi-Fi interface forced. The rules are in
[_Ports that IOT and Cameras reach on the gateway_](network-security.md#ports-that-iot-and-cameras-reach-on-the-gateway).

## Network

### 2026-11-11: Wi-Fi channel plan

An RF scan from each AP, one at a time, measured how busy each channel was:

- **2.4 GHz** was the busiest band everywhere. Channels 4 to 10 were 30–50% busy at most APs, and the Garage AP heard 60–68% on channels 7 to 11, most likely from neighbouring networks. Channel 1 was the quietest at most APs, but it overlaps Zigbee channel 11, so it was ruled out.
- **5 GHz** was almost empty (mostly 0–7%) at every AP.
- **6 GHz** was almost empty. The Basement AP (channel 37) and the Ground Floor AP (channel 41) were both at 160 MHz, so they shared the 33–61 block.

5 GHz was widened from 40 MHz to 80 MHz on every AP, and the Ground Floor AP's 6 GHz radio moved
from channel 41 to 21. The Ground Floor AP was first left on channel 136, but a MacBook connected
there at 40 MHz: it does not support channel 144, the top of the 132–144 block. The Ground Floor
AP and the Garage AP then swapped, to 36 and 136. An iperf3 test from the MacBook on channel 36
(80 MHz, -65 dBm) to the UDM measured 287 Mbps upload and 340 Mbps download.

The same day:

- **The `HTTPS` port forward was deleted.** It forwarded TCP 8443 to `192.168.0.60`, the old Home Assistant machine, whose DHCP reservation was also removed. The EE hub in front of the UDM had no matching forward, so it never reached the internet. Remote access goes through Home Assistant Cloud and Tailscale.
- **Internet 2 was disabled.** It had been enabled at failover priority 3 with no port assigned, probably by the Network 11 upgrade.
- **Fast Roaming was confirmed off** on `catch22` and `catch25`, where it had been turned off earlier because the Apple TVs dropped streams while roaming.
- **Switch port counters were clean.** No port had CRC errors, and the 10 Mbps and 100 Mbps links matched what each device supports.

### 2026-11-12: Smart Queues

A network audit found the open alarm `NETWORK_WAN_FAILED_MULTIPLE_TIMES_2` and an ISP speed of
55/12 Mbps on `Internet 1`. The UniFi speed test had reported 218 Mbps down, but that came from
the 5G connection: the daily 07:00 test runs on every WAN. The EE hub reported a DSL sync of
64.68 Mbps down and 13.17 Mbps up, so the ISP speed was set to 60/12 Mbps.

The [Waveform bufferbloat test](https://www.waveform.com/tools/bufferbloat) was run from the
MacBook on `catch22`. The 5G runs used a temporary traffic route for the MacBook only, as
described in [_Test the 5G connection from one device_](network.md#test-the-5g-connection-from-one-device).
The following table lists the results, with latency added under load:

| WAN | Smart Queues caps | Idle | Download | Upload | Speed down / up | Grade |
|---|---|---|---|---|---|---|
| DSL | off | 14 ms | +61 ms | +394 ms | 43.5 / 12.2 Mbps | D |
| DSL | 40 / 11 Mbps | 13 ms | +4 ms | +1 ms | 33.1 / 9.4 Mbps | A+ |
| DSL | 45 / 11.5 Mbps | 16 ms | +16 ms | +0 ms | 37.3 / 10.6 Mbps | A |
| 5G | off | 28 ms | +172 ms | +858 ms | 187.4 / 9.9 Mbps | F |
| 5G | 150 / 8 Mbps | 29 ms | +84 ms | +13 ms | 132.0 / 7.1 Mbps | C |

The DSL caps stayed at 45/11.5 Mbps, which is above the unshaped download, so a higher cap would
add latency for little speed. The 5G caps stayed at 150/8 Mbps. During that run the cell
delivered only 132 Mbps, so the download queue formed in the mobile network; a 100 Mbps cap was
considered and not applied.

## Observability

### Unpoller discovery vanished

The unpoller keep rule was `/addon_[a-z0-9]+_unpoller`. After the Supervisor renamed the
container prefix from `addon` to `app`, it matched nothing and
`up{job="integrations/unpoller"}` disappeared, with no error, no `up == 0` and nothing in the
Alloy log. It went unnoticed for months: a check on 2026-09-30 found no unpoller series in 120
days. The same rename leaked `app_<repo>_` into every Docker `service_name`. The fix and the
`Exporter down` alert followed.

### Temperature dashboard axis

Device self-heat sensors read 26 to 57 °C against 22 to 28 °C rooms and compressed the y-axis.
Master Bedroom stretched to 42.8 °C for the clock's board temperature.
`basement_washing_machine_door_temperature` is the one self-heat sensor without the `device_`
prefix, hence the `door_temperature` exclusion.

### AdGuard query log batching

At the default `size_memory: 1000`, AdGuard flushed the query log about hourly, so Loki received
it in hourly batches. `size_memory: 0` gives about 24,000 to 36,000 small appends a day.

### 2026-06-25: alerts never delivered

Every alert rule was healthy and evaluating, but the only contact point,
`grafana-default-email`, still held Grafana's placeholder address `<example@email.com>`. No
alert had ever reached an inbox, including the `IOT DNAT redirect removed` test that had been
recorded as emailed. A provisioned `email receiver` contact point was created and the default
notification policy repointed to it. `grafana-default-email` was left in place, unreferenced.

### 2026-10-01: U5G Max modem resets

The U5G Max's cellular modem (a Sierra Wireless EM9291) hangs and reboots itself, typically on
weekday mornings, and keeps no crash dump. The `U5G Max modem reset` alert in
[observability.md](observability.md#u5g-max-modem-reset) counts the resets. The state of the
investigation on 2026-10-01 was as follows:

- **Onset.** No modem resets from 2026-07-02 to 2026-08-04. The first was on 2026-08-05, four days after the U5G upgraded from 7.4.1 to 7.5.3, which left the modem firmware (`SWIX65C_02.17.08.00`) unchanged. There were 75 resets from then to 2026-09-25.
- **Pattern.** 36 of the 75 fell between 08:00 and 10:00, nearly all on weekdays (Fri 23, Thu 19, Sat 4, Sun 1). Load-balanced, the rate was 1.49 a day, with a reset on 61% of weekdays. As backup only, from 2026-09-20, it fell to 0.42 a day and 22% of weekdays, but four of the five resets as backup came with the link idle.
- **Ruled out.** Signal (SINR 12 to 17 dB, transmit power about 15 dBm), heat (43 °C), PoE (the U5G is not powered by the AP's passthrough port) and cell switching (about 260 a day, peaking at 13:00 to 16:00, not in the morning).
- **Change.** On 2026-10-01 the U5G went to Early Access 8.0.2 by manual firmware URL, which updated the modem to `SWIX65C_03.04.10.01`. After the update, SINR on the same n78 cell reads 0 to 3.5 dB, with RSRP and RSRQ unchanged, which may be a reporting change. A 30-ping test over `wwan0` showed no loss and a 42 ms average.
- **Plan.** Keep the U5G as backup for a week. If no resets occur, return it to load balancing for at least two weeks, the condition that produced most resets. Compare the 07:52 speed test over `gre1` (`unpoller_device_speedtest_download{port="if!gre1"}`, 314 Mbps before the upgrade) to tell a SINR reporting change from a real loss. If the radio is worse or the resets continue, roll back to 7.5.3, which is cached on the UDM.

### 2026-10-29: eBPF profiling ruled out

The first attempt at continuous profiles of Home Assistant Core used Alloy's `pyroscope.ebpf`,
targeted at the `homeassistant` container. The HAOS kernel (6.18.52-haos) has BPF syscalls,
perf events, kprobes and uprobes, but neither BTF nor the BPF JIT. Three errors followed in
turn:

- **Kernel symbols.** `unable to read kallsyms addresses`. With `perf_event_paranoid` at 2, the kernel hides addresses without `CAP_SYSLOG`. Adding the capability fixed it.
- **Locked memory.** `failed to set temporary rlimit`. Setting `ulimits: memlock: -1` in the compose file fixed it.
- **Syscall tracepoints.** `open /sys/kernel/tracing/events/syscalls/sys_enter_bpf/id: no such file or directory`. The kernel is built without `CONFIG_FTRACE_SYSCALLS`, and HAOS offers no way to change the kernel.

The change was rolled back, including the extra capabilities (`SYS_ADMIN`, `BPF`, `PERFMON`,
`SYSLOG`). The same day, the `ha-pyroscope` integration replaced it, profiling from inside the
process and pushing through Alloy, as described in
[_Home Assistant profiles_](observability.md#home-assistant-profiles).

### 2026-10-30: AppArmor audit flood

A log review found about 4.7 million journal lines a day with no `unit` or `level` label. Nearly
all of them were kernel audit records (AVC, SYSCALL and PROCTITLE lines) of AppArmor denying
Alloy's ptrace reads:

```text
AVC apparmor="DENIED" operation="ptrace" profile="docker-default" comm="alloy" requested_mask="read" peer="hassio-supervisor"
```

The peers were unconfined host processes and other containers. The flood also overflowed the
kernel audit backlog (`audit: backlog limit exceeded`) 19 to 40 times a day, which dropped real
audit events. The denials ran at a steady 1,100 a minute. At 10:36 UTC, `make up` recreated the
container with `apparmor=unconfined`, and no denials appeared from 10:37 to 10:49. The issue
was [#16](https://github.com/tomwilkie/home/issues/16).

### 2026-12-07: Backup upload delayed metrics

`Exporter down` fired at 06:44 UTC for the `homeassistant`, `zigbee2mqtt` and `unpoller` jobs
and resolved at 07:04. Nothing was down: looked at afterwards, `up` was 1 for every job with no
gap. The automatic backup, 1,630 MiB, began uploading to Home Assistant Cloud at 05:41. From
05:42 to 07:04 Alloy's pushes to Grafana Cloud timed out, for metrics, logs and profiles alike,
and Alloy dropped log batches at 06:49 and 06:57. The first upload attempt failed after an hour
with a `500` error, as did a second, and the backup succeeded at 07:41. The uplink's saturation
was inferred from the timing and was not measured.

The backup was then cut to 377 MiB the same day. The following table lists what it held and
what was done:

| Part | Before | Change |
|---|---|---|
| Recorder database | 2,139 MiB on disk | 539 MiB, by the steps that follow |
| Nest event snapshots, dated 2022 to 2024 | 568 MiB | Deleted |
| Dated copies of the `zigbee2mqtt` folder | 350 MiB on disk | Deleted |
| UniFi MCP app image | 204 MiB | Prebuilt image, and the image itself halved |
| Prusa Connect and Unpoller app images | 76 MiB | Prebuilt images |

The database shrank in four steps, each followed by a repack:

- **Target tracking and gateway utilisation excluded.** The presence sensors' target tracking and the gateway's CPU and memory sensors were 2.7 million of the 4.4 million state rows. The database fell to 1,115 MiB, of which 382 MiB had been free pages.
- **Statistics older than 13 months deleted.** That was 5.03 million of 9.58 million long-term rows, reaching back to March 2022. The database fell to 761 MiB.
- **Target tracking statistics cleared.** They were 22% of the remaining long-term rows. The database fell to 674 MiB.
- **Diagnostics, TfL sensors and phone distances excluded.** State history fell from 1.25 million rows to 770,000, and attribute storage from 83 MiB to 37 MiB, of which the TfL sensors had been 45 MiB. The database fell to 539 MiB.

The 377 MiB test backup was taken before the last step. The rules that came out of the day are
in [recorder.md](recorder.md), and the `Backup too large` alert is in
[observability.md](observability.md#backup-too-large).

### 2026-12-07: Cars dashboard stopped pulling from Home Assistant

The `cars` dashboard read `/api/states` through an Infinity datasource named `home-assistant`,
because the DVLA sensors' registration, make and dates are text and never reach Prometheus. That
put a long-lived token of the owner account in Grafana Cloud, and needed an exception in the
Cloudflare country rule for `/api/states` from Germany on Amazon's network (AS16509), where
Grafana Cloud sends its queries from.

Home Assistant has no read-only role, so a token of a separate user would still have been able to
control devices. The dashboard was rebuilt instead on the days-until sensors that Alloy already
pushes, which give the registration, in the `entity` label, and both dates. The dates matched
Home Assistant's own for every car. The make and its logo column were dropped. The datasource,
the token and the country rule's exception were then removed. The design is in
[_Cars dashboard_](observability.md#cars-dashboard).

### 2026-12-08: Vehicle alert resolved every morning

`Vehicle tax or MOT due` resolved at about 04:00 every day and fired again soon after, and it
repeated every four hours, the default notification policy's `repeat_interval`. Each resolve also
reset the repeat timer, so the flap added emails of its own. The rule read only the latest
sample, so the series vanishing during the early-morning maintenance restarts, or while the
backup upload delayed Alloy's pushes, resolved every instance. The exact cause was inferred from
the timing and was not confirmed. The rule now takes the lowest value over three hours and
repeats daily, as described in [_Vehicle tax or MOT due_](observability.md#vehicle-tax-or-mot-due).

### 2026-12-21: Prometheus integration replaced by ha-prometheus

The built-in Prometheus integration exports no `input_select` states, so the House State panel of
the Presence dashboard had nothing to read. [`ha-prometheus`](https://github.com/tomwilkie/ha-prometheus),
a fork of the built-in integration at 2026.12.2 that adds `homeassistant_input_select_state` and
`homeassistant_select_state`, was installed from HACS at version `main` and replaced it at the
02:36 UTC restart. The `prometheus:` entry in `configuration.yaml` was unchanged. Every existing
metric name and label is the same, because the fork is core's code plus two handlers, so the other
dashboards and alerts were unaffected. The new series start at that restart.

To roll back, remove **Prometheus** from HACS and restart Home Assistant, which loads the built-in
integration again. The House State panel then goes empty, and nothing else changes.

## Notifications

### 2026-08-17 and 2026-08-22: appliance helpers reset by `initial`

Both appliance helpers carried `initial: idle`, so the nightly restart reset any cycle in flight
and the "finished" notification was lost: `washing_machine_state` went `running` to `idle` at
04:00:31 on 2026-08-17, and `tumble_dryer_state` went `active` to `idle` mid-cycle at 04:00:15
on 2026-08-22.

### 2026-08-19: HomePod announcement killed the sleep sound

The notification players group originally held native entities. A tumble-dryer announcement was
delivered to `media_player.master_bedroom_homepod_mini`, the native `apple_tv` entity for the
speaker that Music Assistant was streaming the sleep sound to. An `apple_tv` HomePod does not
advertise `MEDIA_ANNOUNCE`, so ChimeTTS replaced playback: the announcement took the AirPlay
output and the HomePod did not return to Music Assistant's stream. Music Assistant is
fire-and-forget on its `cliraop` process, so it did not notice. Its process stayed alive, its
queue kept advancing, the dashboard read `playing`, and `pause` and `play` could not recover a
session that was never torn down.

The group moved to the Music Assistant proxies. That left three toggles behind
(`kitchen_display`, `living_room_arylic_lp10`, `master_bedroom_homepod_mini`), because the
proxies' toggles carry the `_ma_player` suffix. They were deleted.

### Doorbell webhook stopped delivering

The Protect "Ring" rule originally pointed at the external Nabu Casa URL, which sent every ring
out to the internet and back. That path stopped delivering: no webhook reached Home Assistant
for more than seven days, consistent with the 2026 UniFi Alarm Manager and Protect 7.x
transition. The native `doorbell` trigger was added as the primary path, and the rule was
pointed at the LAN address.

### 2026-09-20: `notify_on_automation_failure` was dead code

With no `system_log:` block, `system_log_event` was never fired, so the automation had not
triggered since 2026-08-16. The Hive hot-water failure that morning produced no notification,
and the first sign was a cold shower. `fire_event: true` was added, with `script.annouce` and
`automation.notify_on_automation_failure` added to the exclusion list. Both exclusions were
verified by firing synthetic events from those loggers and confirming that `last_triggered` did
not move.

### 2026-12-07: Doorbell webhook removed

A security audit found that the `webhook` trigger of `automation.front_door_state` had
`local_only: false`, so it answered a `GET` from the internet. The logbook for 2026-12-06 showed
every webhook call arriving within about 300 ms of a `doorbell` trigger for the same press, so
the webhook added nothing. We removed the trigger from the automation and the Custom Webhook
action from the UniFi Protect "Ring" alarm rule. The rule keeps its push notifications.

### 2026-11-30: tumble dryer finished event not delivered

The dryer's operation state went from `Run` to `Finished` at 14:59:20, but
`event.basement_dryer_laundrycare_dryer_event_dryingprocessfinished` did not fire. Its only
trigger gone, `input_select.tumble_dryer_state` stayed at `active` for 21 hours, until a later
load finished at 11:07 on 2026-12-01, and the 14:59 notification was lost. No restart was
involved. On 2026-12-08 we added the operation state as a second `finished` trigger of
`automation.tumble_dryer_state`.

### 2026-12-08: appliance notifications lost at restart

[Issue 1](https://github.com/tomwilkie/home/issues/1) reported that the dryer and washing
machine notifications did not persist across restarts. The helpers had restored correctly since
2026-08-22, but Home Assistant keeps persistent notifications in memory, so the 04:00 restart
still discarded the notification of a load that sat in the drum overnight. The dryer helper was
`finished` across the restarts of 2026-11-29, 2026-12-05 and 2026-12-08. We added the `restore`
trigger to both notification automations. The design is in
[_Appliance pattern_](notifications.md#appliance-pattern).

### 2026-12-20: House alarm notifications and the vacuum test

Before the House Alarm was first relied on, we checked that it would not go off on its own and
set up its notifications. The design is in [_House alarm_](notifications.md#house-alarm).

- **No false triggers.** No zone triggered unexpectedly. Every sensor and the panel went `unavailable` for about a second at each nightly restart, which is Home Assistant restarting rather than the panel.
- **Vacuums.** In three runs of the Living Room Roomba and the Kitchen Eufy, no zone triggered.
- **Critical alerts.** A test critical push reached Tom's and Rachana's iPhones through Focus.
- **Arm and disarm.** The panel armed after its 30-second exit delay, `automation.notify_on_house_alarm` ran, and the code that the scheduled disarm uses disarmed it.

## Dashboards

### Kitchen display memory leak

The three `custom:webrtc-camera` cards were set to `background: true`. Three permanent H.264
decoders and three peer connections leaked the Fully Kiosk WebView at about 600 MB a day:
`sensor.kitchen_display_free_memory` fell from 2634 MB to 876 MB over three days without
recovering, and the browser froze after a few hours.

### Music Assistant proxies re-created

Seen twice. In June 2026 the Living Room proxy came back as
`living_room_arylic_lp10_music_assistant`. In September 2026 both Arylic LP10 proxies were
re-created as `media_player.dining_room` and `media_player.toms_office`.

### 2026-11-14: Kitchen Display removed

The Pixel Tablet in the kitchen went out of use, so its `fully_kiosk` entry and Music Assistant
proxy were removed, along with what existed only for it: the foreground watchdog, which brought
Fully Kiosk back after a cast session left Android on the Cast receiver or the launcher; the
04:45 browser restart, which cleared the WebView leak in
[_Kitchen display memory leak_](#kitchen-display-memory-leak); its notification toggle and
membership of `media_player.notification_players`; its 50% volume step in
`automation.set_assistant_volumes`; and its tile on the Home dashboard.

### 2026-11-14: `kitchen-home` dashboard retired

With the Kitchen Display gone, the `kitchen-home` dashboard it showed was deleted from Home
Assistant. Its last YAML is kept at
[`backups/dashboards/kitchen-home.yaml`](backups/dashboards/kitchen-home.yaml). To bring it
back, first reinstall the cards and integrations listed in
[`backups/dashboards/kitchen-home-integrations.yaml`](backups/dashboards/kitchen-home-integrations.yaml),
then push `kitchen-home.yaml` with `hass-cli dashboard set` as in [_Workflow_](dashboards.md#workflow).

On 2026-12-11 the Marketplace (HACS) repositories that served only this dashboard were
uninstalled: the HASL departure, Clock Weather, Calendar Card Pro, Weather Card and Paper Buttons
Row cards, and the London TfL and Kleenex Pollen Radar integrations with their config entries.
The built-in London Underground integration's entry, the stale dashboard resource for the
WebRTC camera card and the TfL sensors' recorder exclusions were removed with them.

It was the always-on touch screen for the household, with the following sections:

- **Environment:** kitchen temperature, CO2 and humidity (Netatmo)
- **Appliances:** vacuum control and hot water
- **Family calendar:** upcoming events with weather conditions, high temperature and UV index
- **Transport:** London Underground Weaver and Victoria line status, and bus departures from Rectory Road
- **Weather and pollen:** a clock and weather card for My Home, and grass, tree and weed pollen levels
- **Cameras:** live WebRTC feeds
- **Media:** Fully Kiosk launcher buttons for Apple Music and YouTube
- **Automations:** a "Turn Everything Off" button, and "Turn on Bedroom Aircon for 1hr" when the bedroom is above 21 °C
- **Location:** Where is Tom and Where is Rachana tiles

Its `custom:webrtc-camera` cards had to keep `background: false`. With `background: true`, every
stream kept decoding off-screen and while the tablet's screen was off, overriding the
`intersection: 0.75` pause on each card, and the decoders leaked the WebView as described in
[_Kitchen display memory leak_](#kitchen-display-memory-leak). Keep the setting if the cards are
reused on another always-on screen.

## Lighting

### 2026-09-20: Tom's Office adaptive lighting was dead

The instance's `lights` held four pre-rename IDs: `light.elgato_key_light`, `light.nano_dimmer`,
`light.tom_s_office_light_3d_printers` and `light.tom_s_office_desk_lamp`. It had adapted
nothing since the rename. It surfaced when a `min_brightness` change was rejected with
`entity_missing`. Submitting a single known-good light through `ha_set_integration` returned the
same error, which showed that the tool does not pass `lights`. It was repaired in the UI the
same day, and all six instances were swept: none of 18 lights was missing.

`min_brightness` was raised from 10 to 25 on the same day.

### 2026-09-20: Living Room lights did not come on

`use_sun` was a condition only. Occupancy had been `on` since 15:24, the window opened at 18:03,
and `last_triggered` still read 07:36 with every stored trace `failed_conditions`. The
`darkness_fell` trigger was added to the blueprint, which fixed the three `use_sun: true` rooms
(Living Room, Nursery, Rear Guest Room) at once. Basement and Tom's Office render the trigger
`enabled: false`.

### 2026-10-04: Living Room lights stayed on all morning

The lights came on at 07:04, inside the night window. From 07:53 the Apple TV reported `playing`
(NOW, Sky Sports F1), the presence sensor held `on` and motion kept firing, so the occupancy
group never went `off` and the turn-off never ran. The window closed at about 08:05 with nothing
watching it, and the lights stayed on until they were turned off by hand at 11:05. The
`daylight` trigger was added to the blueprint as the counterpart of `darkness_fell`.

### 2026-12-22: Security lights never ran

`automation.security_lights` required `binary_sensor.house_occupancy` to be `off` with
`for: 24h`. The 04:00 restart resets `last_changed`, so the timer never passed 24 hours, and the
automation had not run since 28 December 2024. It now reads `input_select.house_state` Away, which
the recorder backs. Its action turned on `entity_id: all`, which included indicator LEDs, and now
targets the `room-light` label. It moved to the current `triggers`, `conditions`, `actions` and
`action` syntax at the same time.

### 2026-12-30: kitchen vacuum in `error` passed the filter

The kitchen Everything Presence Lite flickered for about 15 minutes on 28 December while nobody was in the
kitchen. The Eufy vacuum was `error` at the time, and had been since the end of its first run
that morning. It left its dock while it reported `error`, so the radar saw it move, and the
filtered sensor turned `binary_sensor.kitchen_occupancy` and `binary_sensor.house_occupancy` on.
The filter only treated `cleaning`, `returning` and `paused` as out, and the five-minute grace
period had long passed. All four vacuum-filtered helpers now count the vacuum as out in every
state except `docked`, `unavailable` and `unknown`. Listing `unavailable` keeps an offline vacuum,
as Tom's Office Roomba can be, from hiding its room's presence sensor for good.

## Maintenance

### 2026-12-07: Zigbee2MQTT MCP app could not find the broker

The Zigbee2MQTT MCP app had been stopped since 2026-12-05 15:19, exiting at each start with
`No MQTT broker found … (Supervisor: GET /services/mqtt: Service not enabled)`. Mosquitto was
healthy and had been up since 2026-11-21, but the Supervisor, which restarted on 2026-12-04,
listed it as the MQTT provider with the service unavailable. Mosquitto publishes the service
only when it starts, so the registration was most likely lost at the Supervisor restart.

The app's `mqtt_url`, `mqtt_username` and `mqtt_password` options were set, which avoids the
lookup and a broker restart. It then connected and reported the Zigbee network. The registration
itself stays missing until Mosquitto next restarts. The rule is in
[_Zigbee2MQTT MCP server_](access-home-assistant.md#zigbee2mqtt-mcp-server).

### 2026-08-02: commissioning run of the restart sweep

Triggered by hand on a Sunday, so only the daily block ran.

- All seven iterations fired exactly 20 seconds apart (15:53:20 to 15:55:21 UTC).
- The weekly and monthly blocks skipped (`now_weekday: "sun"`).
- Hallway - Doorbell went from 77.8 days of uptime to 23 seconds.
- Living Room Arylic blipped `unavailable` to `idle`.
- All three `assist_satellite` entities returned to `idle`, and the Voice PEs came back at `volume_level: 1.0`.
- The Nursery WiiM press failed, and `continue_on_error: true` let the sweep finish.

Devices had been reaching more than 75 days of uptime. The Kitchen - Boiler Monitor was at 77
days. Two of the three Voice PE restart buttons shipped `disabled_by: integration` and were
enabled. `automation.restart_audio_streamers`, which restarted the two Arylic LP10s at 09:00
from a hardcoded list, was deleted and absorbed into the sweep.

### Nursery WiiM restart

On `linkplay`, the WiiM's restart button failed every time with
`LinkPlayRequestException: Didn't receive expected OK from https://192.168.2.10`. The speaker
(`project: WiiM_Sound`, firmware `Linkplay.5.2.813247`) answers `unknown command` to the
`reboot` httpapi command. Upstream:
[Velleman/python-linkplay#121](https://github.com/Velleman/python-linkplay/issues/121), open
since 2025-08-02, where commenters found `StartRebootTime:1`.

The speaker was for a while adopted by both `linkplay` and `wiim`, giving one device two native
`media_player` entities plus the Music Assistant proxy. The `linkplay` entry was removed. `wiim`
adds `NEXT_TRACK`, `PREVIOUS_TRACK` and `SEEK` and loses only `SELECT_SOUND_MODE`.

### Netatmo outages

Every outage began at 03:00 UTC, the 04:00 BST restart, and every recovery coincided with a
later restart or a manual reload. The long-term statistics gaps were identical across the base
station, the outdoor module and the three indoor modules, which ruled out radio, battery and
WiFi.

| Outage start (UTC) | Recovered | Duration |
|---|---|---|
| 2026-09-05 03:00 | 09-05 20:00 | 16 h |
| 2026-09-07 03:00 | 09-08 03:00 | 23 h |
| 2026-09-09 03:00 | 09-11 03:00 | 47 h |
| 2026-09-12 03:00 | 09-19 05:12 | 169 h |

There were no gaps between 2026-06-21, the start of the 90-day statistics window, and
2026-09-05. The onset is consistent with the move to 2026.8.x, where `UNAVAILABLE_AFTER_ERRORS`
and the publisher `available` flag first appear in the coordinator, but the upgrade date was not
confirmed. During a stranded window the log carried `not ready yet` lines for `roomba`,
`norman_shutters` and `music_assistant` and none for `netatmo`, and `config_entry_setup`
finished in about four seconds.

The cause is in the integration, confirmed against the 2026.8.3 source and present in 2026.9.3:

1. `NetatmoDataHandler.async_setup()` fetches the account topology once.
2. The fetch swallows `pyatmo.ApiError` and logs it at `DEBUG`, so a failure does not raise.
3. `async_dispatch()` creates entities by iterating `account.homes`. If the fetch failed, that is empty, and no entities are dispatched.
4. `async_dispatch()` is called only from `async_setup()`, so polling cannot repair it.

The only visible sign was a different call a few seconds later, which logged at `ERROR`:
`Error during webhook registration - 503 - Service Unavailable`. A 503 with code 27 is Netatmo's
backend being unhealthy, not a quota. The fix belongs upstream: `async_setup()` needs to raise
`ConfigEntryNotReady` when the topology fetch fails.

- **2026.9.3 logs the first fetch error at `INFO`** (`Error while fetching %s data`) with a matching recovery line, which makes the failure visible.
- **[core#181448](https://github.com/home-assistant/core/issues/181448) does not apply.** 2026.9.0 drops every entity when a Netatmo `Home` device is disabled. This instance has no `Home` device. Check again before an upgrade if that changes.

### 2026-09-20: Hive outage

The house had no hot water or heating for six hours. The 04:00 restart hit a five-second read
timeout to `sso.hivehome.com` during Hive's setup, and the entry landed in `SETUP_ERROR` until a
manual reload at 09:59. `automation.morning_hot_water` fired at 07:00 and failed in 2 ms:

```text
07:00:01 ERROR [automation.morning_hot_water] Morning Hot Water: Error executing
script. Service not found for call_service at pos 1: Action hive.boost_hot_water not found
```

The following upstream defects combined:

1. **`getLoginInfo` returns `None` on a timeout.** `requests.ReadTimeout` subclasses `OSError`, which the library catches and logs, and `async_init` then raises `AttributeError`. [Pyhive #145](https://github.com/Pyhass/Pyhive/pull/145) fixes it but was unreleased, and core pinned `pyhive-integration==1.0.9`. With #145 released, the crash becomes `HiveUnknownConfiguration`, which is still uncaught and still not retried.
2. **Core catches an exception that cannot be raised.** `async_setup_entry` handles `HiveReauthRequired` and a server-side `HTTPException` class, so every other failure becomes `SETUP_ERROR`. This is [core#182752](https://github.com/home-assistant/core/issues/182752).
3. **Every startup forces a fresh sign-in.** In [Pyhive #123](https://github.com/Pyhass/Pyhive/issues/123), `tokenCreated` defaults to `datetime.min`, so stored tokens read as expired, and a restart calls the sign-in endpoint with a five-second timeout.

While the watchdog was being tested, a reload of the loaded entry wedged it in `FAILED_UNLOAD`,
and a plain reload from the UI wedged it again that evening. `async_unload_entry` unloads the
full platform list, this house has no Hive lights, unloading `light` raises, and the entry lands
in `FAILED_UNLOAD` ([core#182753](https://github.com/home-assistant/core/issues/182753)).
[core#176594](https://github.com/home-assistant/core/pull/176594) makes the unload failure
non-fatal from 2026.10. The first version of the watchdog had no `continue_on_error` on the
reload, so it failed silently every 15 minutes for six hours. `fan.master_bedroom_dyson_fan` was
seen with `restored: true` while its `dyson_local` entry was loaded, which is why every watched
entity must be a stub.

`automation.morning_hot_water` gained its `hive_recovered` and `ha_start` catch-up triggers the
same day.

### 2026-10-31: Hive watchdog removed

`automation.hive_watchdog` was deleted after the `tomwilkie/ha-hive` fork, at version 0.1.5
with `apyhiveapi` 0.1.5, fixed both defects that it worked around:

- **A transient setup failure is retried.** The library turns timeouts, network errors, HTTP 5xx responses, Cognito throttling and an empty device list into `HiveConnectionError`, and the fork raises `ConfigEntryNotReady` for it, so the entry goes to `SETUP_RETRY`.
- **Reloading a loaded entry no longer wedges it.** The fork forwards and unloads the same platform list, and has no `light` platform. A reload of the healthy, loaded entry at 13:30 UTC came back `loaded`, both thermostats returned without `restored`, and no Hive errors were logged.

The watchdog polled every 15 minutes and reloaded only when `water_heater.hallway_thermostat`
and `climate.hallway_thermostat` had been `unavailable` for 15 minutes and both carried
`restored: true`, which marks a placeholder from an entry that never set up. A loaded entry
whose hub was offline matched neither, so a third branch announced it without reloading. The
reload step had `continue_on_error: true`, because `reload_config_entry` raises on an entry in
`FAILED_UNLOAD`, which also leaves restored stubs. Rebuild it on these lines if Hive goes back to
core's integration.

The same day, `automation.netatmo_watchdog` moved from a reload by `target` to
`entry_id: "{{ config_entry_id(...) }}"`. Reloading by target logs a deprecation warning and stops
working in 2027.4 ([issue #26](https://github.com/tomwilkie/home/issues/26)). Loki traced both
warnings in the preceding week, at 23:15 on 27 October and 17:30 on 28 October, to the Netatmo
watchdog.

### 2026-11-09: Dyson fan stranded after restarts

`fan.master_bedroom_dyson_fan` went `unavailable` at four restarts in ten days, at 13:35 on
31 October and at 04:00 on 2, 6 and 9 November. Three times it stayed down until the next
restart or later: about 14 hours, 22 hours and 24 hours. On 9 November it came back in four
seconds. The fan's WiFi was healthy throughout, on the IOT VLAN at −59 dBm.

The `dyson_local` entry (HACS `libdyson-wg/ha-dyson` v1.7.0, `libdyson-neon` 1.6.0) had an empty
`host`, so after each restart it logged `will connect when discovered by the discovery service`
and waited for the fan's `_dyson_mqtt._tcp` announcement. On good restarts Loki shows
`Connected to device` from the zeroconf browser thread within seconds. On bad ones it shows
nothing at all, with no connect attempt and no error, for the whole outage: the announcement
never crossed the mDNS reflector. On 3 November it arrived at 02:37 on its own.

The library also cannot retry a failure in this mode: `DysonDiscovery.device_discovered` pops
the callback before it runs, and a failed connect returns `False` without re-registering. The
entry stays `loaded`, so Home Assistant does not retry either. `automation.power_cycle_dyson_fan`
did not help, because its guard requires the fan to be `off` and it skipped the nights the fan
was `unavailable`.

The fix was a DHCP reservation for `192.168.2.19` and a fresh entry with that host. The entity
IDs, names, device area and voice-assistant exposure all came back unchanged, and the fan
connected at once.

The same day, `automation.power_cycle_dyson_fan` was rebuilt. It dated from April 2025, when the
fan went `unavailable` after about a week because its MQTT broker filled with dead connections,
and at that point it ran at 00:00 only when the fan was `off`. A full pool makes the fan
`unavailable`, so that guard skipped the cycle on exactly the nights that needed it. The
nightly cycle now skips only a running fan, and a 15-minute watchdog cycles a fan that has been
`unavailable` for 15 minutes, at most once an hour. A manual run took no branch and left the
plug alone; the watchdog path has not yet fired for real.

## Naming

### July 2026: redundant name overrides

A sweep found 54 overrides where `name` equalled `original_name`. All were cleared, which
restored the composed names.

The Hive device was renamed from `Hallway - Thermostat` to `Hallway - Hive`, which changed
`climate.hallway_thermostat` from `Hallway - Thermostat Thermostat` to
`Hallway - Hive Thermostat`.

### 2026-07-18: Kitchen Deebot moved to Matter

The Ecovacs cloud integration broke on a server-side auth error (`1013`, "Please update to the
latest version"), a global outage awaiting upstream
[DeebotUniverse/client.py#1706](https://github.com/DeebotUniverse/client.py/pull/1706). The
Kitchen Deebot X9 Pro Omni was moved to a local Matter connection. The Matter entity was renamed
to take back `vacuum.kitchen_vacuum`, so the dashboards, `input_datetime.kitchen_vacuum_last_run`
and the vacuum automations needed no edits. The `history_stats` sensor
`sensor.kitchen_vacuum_cleaning_time` was deleted with the Ecovacs entry and was re-created
through the config flow, which produced a mangled entity ID until it was renamed.

### 2026-08-22: UniFi tracker cleanup

A sweep removed 382 UniFi trackers, taking the entity registry from 633 to 251 entries: 355 with
private MACs, 23 ghosts from the camera ports and 4 aged-out clients. The pre-sweep registry is
backed up at `/config/core.entity_registry.bak-privatemac` on the Home Assistant host. The same
day, 12 trackers with doubled names got a name override and were renamed area-first with a
`_unifi` suffix.

### 2026-10-28: Hive names compose

The `tomwilkie/ha-hive` fork was a legacy integration with `has_entity_name: false`, so it
built each `friendly_name` itself. The v0.1.4 battery sensor arrived as `Thermostat Battery
Level`, and a bare `Battery Level` override stripped the device name instead of composing it.
v0.1.5 set `has_entity_name` on every entity and gave each a bare name: `None` for the climate
entity, `Hot water` for the water heater, `Battery level` and `Boost` for the sensors. After the
upgrade the `Battery Level` and `Boost` overrides were cleared, and the device went back from
`Hallway - Hive` to `Hallway - Thermostat`, because the stutter that forced the July rename was
gone. `climate.hallway_thermostat` now displays as `Hallway - Thermostat` and
`water_heater.hallway_thermostat` as `Hallway - Thermostat Hot water`.

### 2026-11-01: case-only name overrides

Two bars on the Grafana Batteries dashboard were labelled only `Battery Level` and
`Battery Percent`, because bare overrides had stripped the `{Area} - {Device}` prefix. The July
sweep had compared `name` with `original_name` exactly, so it missed overrides that changed only
the capitalisation. An audit found 369 overrides on enabled entities with composed names, and the documented query later found 11 more: 10 on disabled Z-Wave and Zigbee entities, and the Kleenex pollen sensor.

- **Cleared 326.** The audit cleared overrides that matched the integration's name ignoring case (every Nest Protect entity, the Adaptive Lighting sub-switches, the printer cartridges, the Hive boost sensor and some Z-Wave entities), along with cosmetic Nest Protect rewordings (`WiFi Test`, `Brightness`, `Last Audio Self Test`), Z-Wave overrides that embedded a device name or reworded a readable name, and `Light` or `On/Off` overrides on device-named lights.
- **Set full names on 10 UniFi trackers** whose overrides were fragments such as `Doorbell`, `Status` or `Presence`. The Hive hub's UniFi device was renamed from `myHivehub` to `Basement - Hive Hub`.
- **Renamed the Dining Room Nest Protect.** The device became `Living Room - Nest Protect (Dining Room)`, and its 21 `*.nest_protect_dining_room_*` entities became `*.living_room_nest_protect_dining_room_*`. No automation, script, dashboard or Grafana rule referenced them.
- **Kept** the per-room `Adaptive Lighting` switch names, the Z-Wave `Electric Consumption [W]` style replacements, the Z-Wave entities whose `original_name` is empty or `unknown`, and the firmware and status overrides on update and printer entities with no `original_name`.

## Wake routines

### Sleep sound volume

For months the automation set 0.36 on `media_player.master_bedroom_homepod_mini` before the play
call. Music Assistant reset it to 0.60 about 0.7 seconds later, so the heartbeat played at 0.60
every night. 0.48 was chosen by ear on 2026-09-04.

### 2026-09-19: boost indicator

`binary_sensor.basement_hotwater_boost` went `on` at 07:00:12 and `off` at 08:00:57, bracketing
the one-hour boost, while `water_heater.hallway_thermostat` stayed `off` and
`sensor.basement_hotwater_mode` did not move.

### 2026-09-30: accidental boost during a test

`automation.trigger` with `skip_condition: false` started a real boost, because the wake time
had been moved to 07:45 and the test ran inside the window.

### 2026-10-12: onward flight overwrote the early boost

Two flights sat on the calendar for the same morning: "Flight to Paris (DL 8307)" from London
LHR at 06:15, and "Flight to San Francisco (DL 8726)" from Paris CDG at 09:20. At 18:15 the
`schedule` trigger ran for the Paris flight, passed the filter and set
`input_datetime.flight_hot_water_time` to 02:15. At 21:20 it ran for the San Francisco flight,
also passed the filter and overwrote the helper with 05:20. Because `script.annouce` uses the
slugified title as the `notification_id`, the second notification replaced the first, so only
the San Francisco flight was visible. The 02:15 boost never ran, and Tom boosted the water by
hand at 02:45.

Two faults combined:

- The airport check was `regex_search(...) is not none`. Home Assistant's `regex_search` returns
  `True` or `False`, never `None`, so the comparison was always true and the check had never
  excluded anything. A live render confirmed it: `'Paris CDG' | regex_search('LHR|LGW|STN|LTN|LCY')`
  gives `False`, and `False is not none` gives `True`.
- The automation kept one helper and wrote it on every passing run. The `schedule` trigger
  fires 12 hours before each event, so the later flight's run always came last.

The fix dropped `is not none`, added an earliest-wins condition and put the event summary in
the notification title. The rules are in
[_Filter_](wake-routines.md#filter) and [_Notification_](wake-routines.md#notification).

### 2026-10-17: heartbeat moved to the nursery sleep routine

The heartbeat track had played from `automation.turn_bedroom_lights_on_before_sunset` at 20:00
or sunset and stopped in `automation.wake_up_routine`'s "Fade out the white noise" branch, first
on the master bedroom HomePod and, after the HomePod moved to the Nursery, on the nursery one.
Those steps were removed, and `automation.nursery_sleep_routine` took them over, keyed on
`input_boolean.kiran_asleep` so that bedtime no longer followed sunset or the parents' wake
time. The same change took `light.nursery_rocket_lamp` out of the Nursery adaptive lighting
instance and set `select.nursery_hue_go_power_on_behavior` to `previous`.

### 2026-11-13: naps driven by the bed sensor

A Tuya TS0601 bed presence strap (`_TZE200_seq9cm6u`, "Nursery - Bed Sensor") went under Kiran's
mattress on 2026-11-05. Zigbee2MQTT exposes its datapoint 12 as illuminance, but it is pressure:
switching the Nursery and master bedroom lights off did not change it. A threshold helper on that
value was tried and deleted, because the reading sat at 286–292 whether the cot was full or empty.
Over the following week every change of occupancy to `on` carried a reading of 299–326 in the
same message, and no other reading reached 295, so the value is the peak of the event that set
occupancy, not a weight.

The occupancy state itself proved usable. From 2026-11-11 it matched every nap and night the
household confirmed, with one false trigger: on 2026-11-12 it reported occupied at 12:20 with
the cot empty, 53 minutes before Kiran went in, and held that until 14:49.

Settings changed in Home Assistant had not reached the sleepy device: `interval_time` showed 5
for six days while the strap still reported hourly. Publishing the settings the moment it woke
from a button press, at 11:23:50 on 2026-11-12, took effect, and it then reported every 5 minutes
with sensitivity `middle`.

On 2026-11-13 the sensor started driving `input_boolean.kiran_asleep` for naps, the heartbeat
moved out of `automation.nursery_sleep_routine` into `automation.nursery_heartbeat` on the
19:00–07:00 schedule, and the routine took over the nursery notifications toggle, which had been
off permanently.

### 2026-12-20: heartbeat volume cut with no pull request

The live heartbeat volume was 0.39 while `wake-routines.md` said 0.43, which is one 10% cut. The
monthly task had fired on 20 December and opened no pull request. It was a Cowork task with no repo
attached, and its prompt still named `master`, so either could have stopped the pull request. The
task's run left no log to say which. The prompt moved to the `heartbeat-volume` skill, which checks
that it can push before it changes the volume, and
[scheduled-tasks.md](scheduled-tasks.md) records how tasks are managed.

### 2027-01-01: heartbeat moved back into the nursery sleep routine

`automation.nursery_heartbeat` followed the schedule alone, so toggling
`input_boolean.kiran_asleep` by hand at night changed the lights but not the sound. The track moved
back into `automation.nursery_sleep_routine`, limited to the night so that naps still get no
heartbeat, and `automation.nursery_heartbeat` was deleted.

### 2027-01-01: bed sensor restarted the heartbeat

Somebody turned `input_boolean.kiran_asleep` off by hand before 07:00, and the heartbeat stopped.
When they lifted Kiran out 82 seconds later, the bed sensor read occupied for five seconds.
`automation.kiran_sleep_schedule` turned the boolean back on, and the bedtime branch restarted the
heartbeat in an empty room. The three earlier occupied readings in the same half hour lasted 10 to
29 seconds. The automation now ignores the sensor while the schedule is on, and needs a minute of
occupancy at other times.

### 2027-01-01: master bedroom sunrise looked dim

`automation.wake_up_routine` sent the lamps one 30-minute transition to 100%, starting at the wake
time. Three faults were found:

- At 08:00 `automation.reset_lighting_automations_every_morning` cleared manual control, and adaptive lighting set the lamps to 35% at 2000 K. On 31 December they needed most of an hour to climb back.
- In a run started by hand, Home Assistant restarted 10 minutes in. The restart ended the run and cleared manual control, and adaptive lighting set the lamps to 25%.
- Two hours after the wake time, the lamps turned off and came back on within 0.1 seconds. The routine cleared manual control before it turned them off, so adaptive lighting's `light.turn_on` landed last.

Whether the lamps complete a 30-minute transition was not established, because Zigbee2MQTT
reported 254 from the moment it began. The fade moved to `automation.master_bedroom_sunrise`, in
steps of a minute that end at the wake time.

## Heating

### 2026-10-30: house state never reached Away

`automation.update_house_state` set `input_select.house_state` to `Away` only when
`binary_sensor.house_occupancy` had been `off` with `for: 24h`. A `for:` duration counts from
`last_changed`, and the 04:00 restart resets `last_changed` even when the state comes back
unchanged, so the timer never passed 24 hours. Over the 10 days of recorder history,
`house_state` was only ever `Day` or `Night`. The condition was replaced with
`sensor.house_occupancy_last_24h` below `0.01` hours, which the recorder backs and a restart
does not reset. At the time of the change no automation, script or repo dashboard read
`house_state`, so `Away` had no effect on anything else. Reported in issue #13.

### 2026-11-28: Hive moved to Zigbee2MQTT

The Hive receiver (SLR2d) and wall thermostat (SLT3d) were reset off the Hive hub and paired to
Zigbee2MQTT, to take the heating and hot water off the Hive cloud, whose outages and failed
setups had cost a morning's hot water (see [_Hive outage_](#2026-09-20-hive-outage)). The steps
followed the Zigbee2MQTT SLT6 page: with the wall thermostat's battery out and the boiler
power-cycled, hold the receiver's Central heating button until the light turns pink, hold it
again until it flashes amber, and pair it; then factory-reset the wall thermostat (Menu and Back
held together) and pair it with **Permit join** set to the receiver.

The migration changed the following:

- **`switch.heating_relay`** drives `climate.basement_boiler_receiver_heat` instead of `climate.hallway_thermostat`, with the same 24 °C and 15 °C setpoints.
- **`climate.house_thermostat`** reads `sensor.basement_boiler_receiver_local_temperature_heat`. The template helper `sensor.hallway_thermostat_temperature`, which existed only because the Hive fork exposed no temperature sensor, was deleted, and the home dashboard's Hallway cards moved to the new sensor.
- **The hot-water boosts** call `script.boost_hot_water`, a single Zigbee2MQTT message, instead of `hive.boost_hot_water`. The catch-up trigger `hive_recovered` became `receiver_recovered`, and the boost guard reads `climate.basement_boiler_receiver_water` instead of `binary_sensor.basement_hotwater_boost`.
- **The Hive integration and the `tomwilkie/ha-hive` component** were removed, with the Hive debug loggers in `configuration.yaml`.

Tests run on the day:

- **A one-minute boost** sent as one message ran for one minute and returned the water channel to `off` by itself. During the boost Zigbee2MQTT reported `system_mode_water: emergency_heating` and `running_state_water: heat`, and Home Assistant showed the water climate entity as `heat` with `hvac_action: heating`.
- **Cancelling with `system_mode_water: off`** changed the reported mode, but `running_state_water` stayed `heat` for the 30 seconds watched, so the boiler kept heating. A boost message with a duration of 0 and the hold off stopped it within five seconds, and the mode fell back to `off`. The script cancels that way.
- **`switch.heating_relay` off** set the receiver's heating setpoint to 15 °C with the hold on.
- **The receiver's water temperature sensor** read `unknown` throughout and was disabled.

On pairing, the receiver held 20 °C with the hold on and carried a weekly schedule of its own,
which the hold overrides.

### 2026-12-22: thermostat follows house state

`automation.set_thermostat_state` used to set the `away` preset when `zone.home` had been `0`
and `binary_sensor.house_occupancy` `off` for an hour, read with `for: 1h`. A reload of the
template entities recreates `binary_sensor.house_occupancy`, which resets `last_changed` even
though the state comes back `off`. When the comfort schedule started within the hour after a
reload, the away check failed, and the automation set the comfort target in an empty house until
the hour passed. A startup branch already covered the 04:00 restart, but not a reload. The
automation now follows `input_select.house_state`, which a reload does not change, and gives up the
one-hour setback for an afternoon out. `automation.update_house_state` gained a guard that skips
it while `sensor.house_occupancy_last_24h` has no value, so a restart cannot set Night in an
empty house.

### December 2026: Away threshold raised to 15 minutes

The Away rule in `automation.update_house_state` used to need `sensor.house_occupancy_last_24h`
below `0.01` hours, about 36 seconds. The rear guest room's Everything Presence Lite then tracked
one radar target for 45 seconds, outside its zone 1, and no other sensor in the house saw anything.
The room's occupancy was on for one minute, the 10-minute off delay on
`binary_sensor.house_occupancy` stretched that to 11 minutes, and House State stayed out of Away
for the next 24 hours, with the heating following it. The threshold is now `0.25` hours.
The sensor's zone 1 has never turned on, so it can't yet stand in for the room-wide occupancy.
[Issue 76](https://github.com/tomwilkie/home/issues/76) tracks mapping the room.

## ESPHome

### 2026-11-01: configs moved out of the ESPHome dashboard

The ESPHome Device Builder add-on held stale configs. Its `doorbell.yaml` was a stub with no
speaker and with the API key, OTA password and fallback hotspot password inline, so installing
from the dashboard would have flashed a doorbell that cannot chime. Its `boiler-monitor.yaml`
included a `debug.yaml` that had moved to `lib/` (#25), and it pulled `one_wire` from
`ssieb/esphome@onewire`, a branch that no longer existed, so it could not build. The clock had
no config there at all; it was built from its own repo. The `archive/` folder held only retired
devices: three Apollo PLT-1B plant sensors, the wind tunnels, a house thermostat, a shutter
controller and an ESPHome web install. The wind tunnel config was already on GitHub.

The clock and doorbell repos became submodules under `esphome/`, the boiler monitor moved into
this repo, and the add-on and `/config/esphome` were removed. A leftover `Wind Tunnel` ESPHome
config entry for `192.168.2.82`, with no device behind it, was left to remove by hand.

The doorbell's real API key matched the dashboard stub, not `home_assistant_api_key` in Home
Assistant's `secrets.yaml`. The clock's API had no key at all. Each device was flashed with
ESPHome 2026.10.1 on a plaintext migration upload, then again with encrypted OTA only. The clock
needed a third flash: its `mipi_spi` display had a `transform:` pinned to no mirroring, copied
from the `ili9xxx` defaults, and it drew the face mirrored left to right.

### 2026-11-01: doorbell dashboard gaps

The dashboard reported `doorbell.yaml` going from `online` to `unknown` (via mDNS) on most days,
for 20 minutes to 2 hours (#28). In every daytime gap from 18 October to 1 November, UniFi
logged no Wi-Fi disconnect and Home Assistant logged no API disconnect. Only the dashboard's
mDNS-based status lapsed. The dashboard's record of version 2026.10.1 was also wrong: the
doorbell was running 2025.7.5, as its version sensor showed.

### 2026-11-01: clock API disconnects

`time.master_bedroom_clock_alarm_time` blipped `unavailable` for under a second (#7). Home
Assistant logged unexpected API disconnects for the clock as follows:

| Period | Unexpected disconnects | Clock Wi-Fi signal |
|---|---|---|
| 7 to 14 October | 22 | about −60 dBm |
| 15 to 29 October | 0 | about −60 dBm, falling from 22 October |
| 30 and 31 October | 4 | −80 to −85 dBm |

The clock's uptime matched its Wi-Fi association time, so the later drops were neither reboots
nor Wi-Fi drops. Its signal fell from 22 October while it was on the Nursery AP. When the gateway
restarted at about 16:10 on 24 October for a firmware update, the clock rejoined on the Ground
Floor AP at about −71 dBm (UniFi's reading) and stayed there. The 7 to 14 October cluster
happened at good signal, and its cause was not found.

The clock was reflashed with `power_save_mode: none` and the seconds hand redrawn every 100 ms
instead of 25 ms. After the reboot it rejoined at −48 dBm.

`power_save_mode: none` raised the clock's internal temperature from an hourly average of 42 to
46 °C that morning to about 58 °C. Its signal had recovered to between −48 and −62 dBm on a
nearer AP, so the same day it went back to the default light power save, relying on the better
link and the seconds-hand change.

### 2026-11-01: boiler short cycles

Boiler On showed 2-minute firings every 8 to 10 minutes from 25 to 27 October. The colour
channels separated the burner from daylight. The burner moved blue from about 44 to about 67 and
clear from about 17 to about 52, with red flat near 24. Daylight raised red to between 49 and
64 and saturated clear at 100.

Matched against Hive from 22:15 on 27 October, when `climate.hallway_thermostat` came back
after the move to the Hive fork:

- **Every long firing matched a call** for heating, a hot water boost, or both.
- **Four one-minute readings matched no call**, all around midday: 12:45 on 28 October, 13:18 and 13:30 on 30 October and 12:55 on 31 October. Three had the daylight signature. The 13:30 reading did not show it in the 60-second samples.
- **The short cycles of 25 to 27 October had the burner signature,** while Hive was `unavailable`, so nothing in Home Assistant recorded the call.

The fix was a red-channel condition on Boiler On rather than delays, which would have hidden the
real short cycles.

### 2026-11-15: clock face redraw

The clock's second hand lurched: as a meter indicator on a 0 to 720 scale it had six positions
a second, rounded to whole degrees, and it read seconds and microseconds from two clocks, so it
could step back at the turn of a second. It became a separate line widget redrawn every 33 ms
from one `gettimeofday()`, with the display's SPI clock raised from 10 to 40 MHz, in
[tomwilkie/clock#2](https://github.com/tomwilkie/clock/pull/2). The same change gave the face
a Type B flieger dial, hid the alarm circle except while the dial turns, removed the date, and
moved the face into `face.yaml` with a host preview.

The redraw interval went from 100 ms to 33 ms, against the 100 ms chosen during the clock API
disconnects. The line widget redraws only the hand's bounding box, not the meter. In the 30
minutes after the flash, the internal temperature read 42.8 to 44.8 °C, against 42.8 to 43.8 °C
in the 10 minutes before it, and free memory fell from 133 KB to 127 KB.

## Zigbee

### 2026-12-21: one lost ping fired the channel access alert

At 22:01:18 UTC the first ping to `Nursery - Hue Go` failed with `MAC_CHANNEL_ACCESS_FAILURE`, and
the alert sent an email. The light reported four seconds later, and other devices reported
throughout. It was the only such failure since the move to the SLZB on 8 December, against about
134,000 successful sends between 9 and 22 December. What occupied the channel is unknown. No
access point was on Wi-Fi channel 1, which overlaps Zigbee channel 11.

The alert counted every log line with the error, so its count was changed to leave out a first
ping (`attempt 1/2`). Checked against every failure in Loki since 23 November, the new count
finds all 13 bursts of two or more failures and a single failed command on 29 November. It
leaves out four lone first pings, including this one.

### 2026-12-08: coordinator moved to the SLZB-06p10

From late November the coordinator, a Sonoff ZBDongle-P (CC2652P) on Z-Stack firmware
`20240710`, went deaf in short bursts on most days. It stopped receiving from every device for
30 seconds to five minutes, and every send failed after about 9 s with
`MAC_CHANNEL_ACCESS_FAILURE`. On 6 December a burst made the 21:00 electric blanket automation
fail silently. Devices, Wi-Fi, host load, a USB disconnect and Z-Wave were ruled out, as
recorded in [issue #49](https://github.com/tomwilkie/home/issues/49).

On 8 December the Sonoff was replaced with an SMLIGHT SLZB-06p10 running ZeroStack v1.0.1, on
Ethernet in the server rack. Zigbee2MQTT wrote its backup on stop at 13:01 UTC and restored it
onto the SLZB on start at 13:10. In the first two minutes 20 devices sent 54 messages, two pings
failed while routes rebuilt, and none followed. By 10:00 on 9 December all 49 devices had
reported, and Loki had no `MAC_CHANNEL_ACCESS_FAILURE` since the move, against bursts on
7 December and twice on the morning of 8 December.

The move changed the stick, the radio chip, the firmware and the stick's place at once, so if
the bursts stay away, this test can't say which change fixed them.
