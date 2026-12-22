# Network security and VLAN segmentation

This document describes how the home network is segmented to contain a compromised IOT or
camera device, and how to audit that the isolation holds.

The network runs on a UniFi Dream Machine Pro Max (UDM), with UniFi Network and UniFi Protect on
the same box. Firewall rules, WLAN isolation, switch-port isolation and multicast DNS (mDNS)
settings live on the UDM and are not file-managed, so this document is the source of truth for
their intent. To apply and inspect them, use the UniFi Network UI or the `unifi-network` MCP
server described in [_UniFi MCP servers_](access-home-assistant.md#unifi-mcp-servers). The
internet connections and the Wi-Fi layout are in [network.md](network.md).

## Goals

- **IOT devices reach the internet and Home Assistant only.** They don't reach the gateway's admin ports, the main LAN, the Cameras VLAN or each other. IOT devices with a local-only integration don't reach the internet either. The one peer-to-peer exception is the [Nursery network](#nursery-network).
- **Cameras reach Home Assistant and the UniFi network video recorder (NVR) only.** They have no internet access and no lateral access, including to each other, and don't reach the gateway's admin ports.
- **The isolation is auditable.** A device that breaches these rules is visible.

## Network map

The following table lists the networks:

| Network | Subnet | VLAN | Network ID | Notes |
|---|---|---|---|---|
| Default (main, SSIDs `catch22` and `catch25`) | 192.168.0.0/24 | untagged | `90e421ce-55cc-47a2-89ef-5cedd284345f` | The UDM is `.1`. Home Assistant lives here. |
| IOT (SSID `iot`) | 192.168.2.0/24 | 2 | `63ae39d7-c21f-4d0e-9503-e5418d0e0600` | |
| Cameras (SSID `cameras`) | 192.168.3.0/24 | 3 | `f8fe2d4e-4046-4c3c-a4cf-346211bfbda1` | UniFi Protect cameras |
| Nursery (SSID `nursery`) | 192.168.5.0/24 | 5 | `b4cf0b75-0452-4bfb-9f86-b04bd5dae468` | The eufy baby camera and monitor. In the IOT zone. See [_Nursery network_](#nursery-network). |
| 5G Internet | 192.168.4.0/24 | 4 | `4932bfc5-e715-4c3c-b3d5-b84a47334eca` | WAN failover |
| Remote-user VPN | 192.168.8.0/24 | none | `060454c3-bcff-46e0-9cfd-a236631b7fc9` | The gateway's WireGuard server, which is disabled. See [_Gateway VPN servers_](#gateway-vpn-servers). |

The Home Assistant host is `192.168.0.12`, wired, on the Default network, with MAC
`c8:ff:bf:03:83:67`. Its address is a DHCP reservation and must stay pinned: it is the single
allow-exception target of the IOT and Camera rules, and the target of the DNS and NTP redirects.

Because Home Assistant is on the main network, the per-network **Network Isolation** checkbox is
the wrong tool: it would also cut IOT off from Home Assistant. The design needs explicit
firewall policies that block IOT to the main network and allow IOT to `192.168.0.12`.

### Gateway VPN servers

The UDM's two remote-access VPNs are off, because each one is another way into the network to
keep audited. The way into the LAN from outside is the Tailscale app on the Home Assistant host,
which advertises the Default network as a subnet route.

- **WireGuard server:** `Dream-Machine-Pro-Max`, on UDP port 51820, is disabled. It keeps its keys and client profiles while disabled, so enabling it restores it unchanged. To change its state, use `unifi_update_vpn_server_state` or **Settings** > **VPN** > **VPN Server**.
- **Teleport:** disabled. The `unifi-network` MCP server cannot turn it on or off, so use the same VPN page, or `PUT` `{"enabled": false}` to `/proxy/network/api/s/default/rest/setting/teleport/SETTING_ID` with the API key, where `SETTING_ID` is the `_id` that a `GET` of the collection returns.

Tailscale runs on the Home Assistant host, so when that host is down there is no remote path into
the LAN. If you need a path that does not depend on it, enable the WireGuard server and remove
the client profiles of devices you no longer own.

### Move a device to another VLAN

- **A Protect camera can show offline after a subnet move** until the NVR rediscovers it. If it doesn't recover, reboot it or power-cycle its PoE port.
- **Reassigning a wired port's VLAN does not drop the link**, so the device keeps its old DHCP lease and loses its gateway. To force a fresh lease, disable and re-enable the switch port. A PoE power-cycle does nothing for a self-powered device.
- **A cloud-registered device needs a power-cycle after the move.** It only re-registers with its cloud after a power cycle, and the controller cannot reboot a self-powered device, so power-cycle it by hand.
- **Music Assistant keeps a moved speaker's old IP address.** The native `wiim` integration polls the current address and recovers, but the Music Assistant proxy goes `unavailable` and stays there. Music Assistant rediscovers speakers over mDNS only when the add-on starts, and the nightly 04:00 restart of Home Assistant Core does not restart the add-on. To recover, restart the Music Assistant add-on (`d5369777_music_assistant`).

## Firewall policies

The design uses the Zone-Based Firewall (ZBF) because it separates the Gateway zone (DHCP and DNS
on the UDM) from the Internal zone, so blocking IOT to Internal does not break DHCP or DNS as a
flat `block 192.168.0.0/16` rule would. IOT and Cameras each have a dedicated zone, so a device
that joins either network is denied by default rather than by an enumerated block:

| Zone | Member network |
|---|---|
| Internal | Default, including Home Assistant |
| External | Internet |
| IOT | IOT, Nursery |
| Cameras | Cameras |

Zones, policies and groups are referenced by name here, not by ID. The IDs change whenever a
policy is re-created, so look them up with `unifi_list_firewall_zones`,
`unifi_list_firewall_policies` and `unifi_list_firewall_groups`.

The UniFi predefined matrix allows IOT to External and allows IOT and Cameras to Gateway (DHCP,
DNS and the NVR). It blocks IOT and Cameras to Internal, and also blocks Internal to IOT and
Internal to Cameras, which would stop Home Assistant controlling devices and pulling streams. It
also blocks routed traffic between two networks in the same custom zone, so the IOT and Nursery
networks cannot reach each other. The following custom policies add the Home Assistant
exceptions, narrow the access to the gateway, block camera internet access and add logging for the audit. Within each zone pair they are listed in evaluation order:

| Zone pair | Policy | Action | Logged | Purpose |
|---|---|---|---|---|
| IOT to Internal | `IOT to Home Assistant` | ALLOW tcp and udp to `192.168.0.12`, port group `Home Assistant IOT Ports` | no | Device-initiated traffic, as listed in [_Ports that IOT reaches on Home Assistant_](#ports-that-iot-reaches-on-home-assistant) |
| IOT to Internal | `Printer to NAS SMB` | ALLOW tcp to `192.168.0.18` port 445, source matched on the printer's client MAC | no | [Scan to the NAS](#scan-to-the-nas) |
| IOT to Internal | `Block IOT to LAN` | BLOCK, `NEW` and `INVALID` states | yes | Containment |
| IOT to IOT | `Block IOT Inter-Network` | BLOCK, `NEW` and `INVALID` states | yes | Logged copy of the predefined intra-zone block, so IOT to Nursery attempts reach the audit |
| IOT to Gateway | `IOT to Gateway Services` | ALLOW udp, ports 67 and 5353 | no | DHCP and mDNS |
| IOT to Gateway | `IOT mDNS Replies to Gateway` | ALLOW udp from source port 5353 to ports 32768 to 60999 | no | [Discovery replies](#ports-that-iot-and-cameras-reach-on-the-gateway) |
| IOT to Gateway | `IOT Ping to Gateway` | ALLOW icmp | no | The eufy baby camera and the Elgato light ping the gateway all the time |
| IOT to Gateway | `IOT Discovery Broadcasts` | ALLOW udp port 10001 to `255.255.255.255` and UniFi's discovery multicast address | no | Keeps the gateway's own broadcasts out of the block log |
| IOT to Gateway | `Block IOT to Gateway` | BLOCK, `NEW` and `INVALID` states | yes | Closes the admin page, SSH and every other port |
| Internal to IOT | `LAN to IOT` | ALLOW | no | The LAN initiates to IOT (ESPHome, Cast, printing) |
| Cameras to Internal | `Block Cameras to LAN` | BLOCK, `NEW` and `INVALID` states | yes | Containment |
| Cameras to External | `Block Cameras to Internet` | BLOCK | yes | Protect updates cameras through the NVR |
| Cameras to Gateway | `Cameras to Gateway Services` | ALLOW tcp and udp, ports 53, 67, 6666, 7442, 7444, 7550 and 33434 to 33534 | no | DNS, DHCP, UniFi Protect and traceroute |
| Cameras to Gateway | `Cameras Ping to Gateway` | ALLOW icmp | no | Cameras ping the gateway |
| Cameras to Gateway | `Camera Discovery Replies to Gateway` | ALLOW udp from source port 10001 to ports 32768 to 60999 | no | [Discovery replies](#ports-that-iot-and-cameras-reach-on-the-gateway) |
| Cameras to Gateway | `Cameras Discovery Broadcasts` | ALLOW udp port 10001 to `255.255.255.255` and UniFi's discovery multicast address | no | Keeps the gateway's own broadcasts out of the block log |
| Cameras to Gateway | `Block Cameras to Gateway` | BLOCK, `NEW` and `INVALID` states | yes | Closes the admin page, SSH and every other port |
| Internal to Cameras | `Home Assistant to Cameras` | ALLOW from `192.168.0.12` | no | Home Assistant pulls camera streams (RTSP) |
| IOT to External | `Block IOT DNS to Internet` | BLOCK tcp and udp, port group `DNS Ports` | yes | Plain DNS and DNS over TLS to any resolver |
| IOT to External | `Block IOT to Public DNS Providers` | BLOCK all ports, address group `Public DNS Resolvers` | yes | DNS over HTTPS and anything else to the known public resolvers |
| IOT to External | `Block IOT NTP to Internet` | BLOCK udp, port group `NTP Ports` | yes | Public NTP |
| IOT to External | `Block IOT No-Internet Devices` | BLOCK, source matched on client MAC | yes | [Per-device internet block](#per-device-internet-block) |
| IOT to External | `Log IOT to Internet (ALLOW)` | ALLOW | yes | Logs every IOT internet connection |

The policies reference the following firewall groups:

| Group | Type | Members |
|---|---|---|
| `Public DNS Resolvers` | address group | 8.8.8.8, 8.8.4.4, 1.1.1.1, 1.0.0.1, 9.9.9.9, 149.112.112.112, 208.67.222.222, 208.67.220.220, 94.140.14.14, 94.140.15.15, 4.2.2.1, 4.2.2.2, 4.4.4.4, 64.6.64.6, 64.6.65.6 |
| `DNS Ports` | port group | 53, 853 |
| `NTP Ports` | port group | 123 |
| `Home Assistant IOT Ports` | port group | 53, 80, 123, 5140, 8097 |

### Ports that IOT reaches on Home Assistant

Home Assistant starts almost every connection to an IOT device, and `LAN to IOT` covers those.
`IOT to Home Assistant` allows only the connections that a device starts, on the ports in
`Home Assistant IOT Ports`:

| Port | Service | Used by |
|---|---|---|
| 53 | AdGuard Home (DNS) | Every IOT and Nursery device |
| 80 | Home Assistant | Voice assistants and the doorbell, which download announcement audio |
| 123 | chrony (NTP) | Every device that syncs time |
| 5140 | Alloy's ESPHome syslog listener | The custom ESPHome devices |
| 8097 | Music Assistant's stream server | Speakers, which pull the audio that Music Assistant tells them to play |

Don't widen the policy to every port. The Home Assistant host also runs services that no IOT
device needs, such as SSH, the MCP servers and add-on web UIs, and some of them have no login.

- **To let a device reach another service,** add its port to the group. The policy keeps its place before `Block IOT to LAN`, so nothing needs reordering.
- **Find what a blocked device wanted** in the firewall log: query `{log_type="firewall", rule="Block IOT to LAN"}` in Loki for lines with `192.168.0.12` as the destination.
- **The Cameras zone has no such policy.** A camera never starts a connection to Home Assistant, which pulls the streams itself through `Home Assistant to Cameras`.
- **Two kinds of traffic are blocked on purpose:** the WiiM speaker's event callbacks to a random high port, and the air conditioners' packets to UDP 30000, which nothing answers.

The measurements behind the list are in
[_2026-12-07: Home Assistant ports closed to IOT and Cameras_](history.md#2026-12-07-home-assistant-ports-closed-to-iot-and-cameras).

### Ports that IOT and Cameras reach on the gateway

The predefined matrix opens every port on the gateway to IOT and Cameras, including its admin
page and SSH. The IOT to Gateway and Cameras to Gateway policies leave open only what the devices
use, on every address the gateway has:

- **Discovery replies need their own policies.** The mDNS reflector and UniFi device discovery send their queries from a temporary high port, and a device replies straight to that port. The query went to a multicast or broadcast address, so the connection tracker treats the reply as a new connection. Without `IOT mDNS Replies to Gateway`, discovery of IOT devices breaks. Without `Camera Discovery Replies to Gateway`, the NVR could fail to find a camera whose address changes.
- **IOT has no DNS or NTP policy.** Both go to Home Assistant, and the [DNAT redirect](#dnat-redirect) rewrites any that are sent to the gateway before the firewall sees them. Cameras use the gateway's DNS.
- **Keep each block last in its zone pair.** A policy that is added later lands after it and never matches until you [move it](#rule-ordering).
- **Adding a camera or updating camera firmware might need another port,** because neither has been tried with the block on. If one fails, query `{log_type="firewall", rule="Block Cameras to Gateway"}` in Loki for the port, or disable the block until it finishes.
- **`Block IOT to Gateway` logs the kitchen vacuum's broadcasts** to UDP port 6667. They need no answer.

To test the block, join a laptop to the `iot` SSID and try the gateway's ports. Turn Tailscale off
first, or force the Wi-Fi interface with `nc -b en0` or `curl --interface en0`. Tailscale's route
to the Default network otherwise carries the test around the firewall, and the ports look open.

The measurements behind the lists are in
[_2026-12-22: Gateway admin ports closed to IOT and Cameras_](history.md#2026-12-22-gateway-admin-ports-closed-to-iot-and-cameras).

### Scan to the NAS

The HP OfficeJet Pro 9020 in Tom's Office scans to the `Scans` share on the Synology NAS
(`192.168.0.18`) over SMB, as the `scanner` account. The printer is on the IOT network, so the
scan crosses both the gateway's containment and the NAS's own firewall:

- **The printer's address is a DHCP reservation** (`192.168.2.12`, MAC `b0:5c:da:f8:07:67`), because the NAS firewall rule matches it by address.
- **`Printer to NAS SMB` allows only the printer, and only TCP 445, to the NAS.** It matches the printer by client MAC and must stay above `Block IOT to LAN`. The NAS's replies need no rule, because the block matches new connections only.
- **The NAS firewall allows `192.168.2.12` on TCP 445,** above its deny-all rule. The NAS's firewall otherwise allows only `192.168.0.0/24`, so any other IOT device that needs the NAS needs a rule there too. Change it in DSM under **Control Panel** > **Security** > **Firewall**. The rules are in `/usr/syno/etc/firewall.d/` on the NAS for reading.
- **The printer's scan profile names the NAS by address:** `\\192.168.0.18\Scans`. From the IOT network the printer cannot resolve `NAS`, because NetBIOS name broadcasts don't cross VLANs and AdGuard has no record for it. With the name, the printer reports "unable to connect" without sending a packet.

### Log every BLOCK policy

Keep `logging: true` on the BLOCK policies. The gateway only emits a firewall log line for a
policy with logging enabled, and the [audit](#audit-the-isolation), the Loki pipeline and the
[drift alert](#drift-detection) all depend on those lines.

### Containment blocks match new connections only

`Block IOT to LAN`, `Block Cameras to LAN`, `Block IOT to Gateway` and `Block Cameras to Gateway`
must use `connection_state_type: CUSTOM` with `connection_states: ["NEW","INVALID"]`, not `ALL`.

UniFi creates a block with `ALL`, which also drops the `ESTABLISHED` and `RELATED` return traffic
of connections that a LAN device started. That breaks Internal to IOT for every main-LAN host,
Home Assistant included. The symptom is that AirPrint, Cast
or an ESPHome web UI fails from any device other than Home Assistant.

To tell a forward drop from a return drop, read the UDM's connection tracker with
`ssh root@192.168.0.1 "conntrack -L -d IOT_IP"`. A flow stuck in `SYN_RECV` with a high
reply-packet count is the return being blocked.

### Rule ordering

Within a zone pair the first matching rule wins, and the lowest `index` is evaluated first. ZBF
evaluates the whole custom band (index 10000 to 29999) before the predefined band (30000 and
later).

In the IOT to External pair, the blocks must stay above `Log IOT to Internet (ALLOW)`, which
matches all IOT internet traffic, so any rule placed after it never matches.

A created custom rule lands last in its zone pair. To move it, read the pair's order with
`unifi_get_firewall_policy_order`, then pass every policy ID in the new order to
`unifi_set_firewall_policy_order`, which reads the result back. If that fails, delete and
re-create the rules that must sit below the new one, so that they land last again. The tool
notes are in [_Firewall tools_](access-home-assistant.md#firewall-tools).

## Same-VLAN isolation

Firewall policies do not stop two devices on the same VLAN talking to each other, because that
traffic is switched at layer 2 and does not reach the gateway. Two settings cover it:

- **Wireless devices:** Client Device Isolation (`l2_isolation`) on the `iot` WLAN (`f7610b69-4236-4656-8063-86109ece81b8`) and the `cameras` WLAN (`cfbe951f-fe70-4b01-93d1-eedb5610b84c`).
- **Wired devices:** switch-port isolation (`isolation: true` in the port override) on the following ports:

| Device | VLAN | Switch | Port |
|---|---|---|---|
| Norman Hub | IOT | `USW Pro Max 16 PoE` | 5 |
| Alarm module (i-on G2SM) | IOT | `Basement Switch` | 6 |
| Garage Door camera (G5 Turret Ultra) | Cameras | `Garage Switch` | 5 |
| Garage camera (AI Pro) | Cameras | `Garage Switch` | 7 |
| Back-garden camera (G5 Turret Ultra) | Cameras | `Basement Switch` | 3 |

Isolation breaks peer-to-peer features on that VLAN, such as multi-room audio grouping and local
device-to-device discovery, which we accept in exchange for containment.

Port isolation has two limits, and the firewall does not cover either, because same-VLAN traffic
never reaches the gateway:

- **It works per switch,** so it does not block same-VLAN traffic between devices on different switches.
- **On the `Basement Switch` and `Garage Switch` it works per port group.** These switches (model `USWED37`) isolate ports 1 to 4 from each other and ports 5 to 9 from each other, but not a port in one group from a port in the other. Put two devices that share a VLAN in the same group.

### Nursery network

The eufy baby camera and its monitor are the one pair of devices allowed to talk to each other.
They sit on their own network, Nursery (VLAN 5), whose SSID `nursery` has Client Device Isolation
off. Putting them on an unisolated SSID of the IOT VLAN was tried first and rejected: an
unisolated wireless client on that VLAN can reach every wired IOT device, because port isolation
only blocks traffic between isolated ports and lets traffic from the uplink through.

The network is in the IOT zone, so every IOT policy applies to it unchanged, and the predefined
intra-zone block plus `Block IOT Inter-Network` keep it off the IOT network. The two eufy devices
can reach each other at layer 2 and nothing else on the LAN. Don't add other devices to this
network. The WLAN is 2.4 GHz only, which matches the devices.

The camera is in the nursery and the monitor is in the living room, so the `nursery` WLAN
broadcasts only from the AP group "Nursery and Ground Floor". The camera
(`2c:8d:48:35:93:0a`) is locked to the Nursery AP (`fixed_ap_enabled` on its client record),
so that it stays on the AP in the same room. The MCP tool
`unifi_set_client_fixed_ap` fails to save the lock, so set it in the UniFi UI or with a `PUT` to
`/proxy/network/api/s/default/rest/user/<_id>`.

The network has no Home Assistant devices, so it does not need the mDNS reflector. Keep
`mdns_enabled` off on it. The field is read-only through the MCP server, so set it in the UniFi UI.

The move was made on 2026-10-17, as recorded in
[_Nursery network for the eufy baby camera_](history.md#2026-10-17-nursery-network-for-the-eufy-baby-camera).

## Wired port hardening

A camera's cable runs outside the house, so anybody who unplugs the camera has a live switch
port. The following rules limit what that port gives them:

- **A wired camera port carries the Cameras network only.** Its native network is Cameras and **Tagged VLAN Management** is **Block All** (`forward: native` and `tagged_vlan_mgmt: block_all` in the port override). UniFi's default, **Allow All**, accepts frames tagged for every other network, so a device on the cable could tag its way onto Default or IOT and bypass the Cameras zone. The camera ports are the ones listed in [_Same-VLAN isolation_](#same-vlan-isolation).
- **Unused ports on the `Garage Switch` are disabled.** A port with no override is on Default with every VLAN tagged. When a device is added there, set the port's **Port State** back to **Active**.
- **A port whose device is removed goes back to the default.** Delete its override rather than leaving a network and isolation set for a device that is gone.
- **The camera ports cannot be locked to their camera.** **Lock Port to UniFi Device** refuses any device other than the adopted one, and is the stronger control. The `USWED37` switches that carry the cameras offer neither it nor **MAC Address Filter**; under **Port Security** they offer only **Port Isolation**. The `USW Pro Max 16 PoE` offers both. To lock a camera port, move the camera to that switch or replace the switch.

A device on a camera cable can therefore still join the Cameras network, where the
[firewall policies](#firewall-policies) let it reach only the camera ports on the gateway. The
DHCP pool is left at its full size, because a static address sidesteps an exhausted pool and the
wireless doorbell shares the network.

To set these through the API, see
[_Switch port overrides_](access-home-assistant.md#switch-port-overrides). The changes were made
on 2026-12-06, as recorded in
[_2026-12-06: Camera port hardening_](history.md#2026-12-06-camera-port-hardening).

## Cross-VLAN discovery

Home Assistant is on a different VLAN from IOT, so multicast discovery (HomeKit, Cast, ESPHome,
Matter) needs the mDNS reflector: global Multicast DNS plus `mdns_enabled: true` on the IOT
network. Without it, devices that are already added keep working and discovery breaks. The
reflector runs on the gateway, so the IOT to Internal block does not affect it.

Broadcast discovery does not cross VLANs, and the reflector does not carry it. The Eufy Clean
integration (`jeppesens/eufy-clean`, domain `robovac_mqtt`) reaches `vacuum.kitchen_vacuum`
over local Tuya on TCP 6668, so the vacuum's address is set by hand instead:

- **`host` is `192.168.2.25` and the protocol version is `3.3`,** under **Configure**, **devices**, on the Eufy Clean entry. The map, rooms and camera need local transport. Without a host the integration falls back to 30-second cloud polling.
- **The address is a DHCP reservation and must stay pinned,** or the integration loses the vacuum.
Limit the reflector to the Default and IOT networks (`enabled_for: some` in
`GET /proxy/network/api/s/default/rest/setting/mdns`). Cameras, Nursery and 5G Internet hold no
device that Home Assistant discovers, and reflecting into them would only advertise main-LAN
services to untrusted devices. Neither the MCP server nor the raw API sets the scope, so set it in
the UniFi UI.

## DNS and NTP forcing

IOT devices resolve names and sync time against services on the Home Assistant host, whatever
resolver or time server they are configured with. Every lookup is then visible per device, and a
device that ignores DHCP still gets working DNS and time.

A packet meets the following layers in order:

1. **DHCP.** The IOT and Nursery networks hand out `192.168.0.12` as their DNS server and as their NTP server (option 42). Devices that honour DHCP go straight to the local services.
2. **Destination NAT (DNAT) redirect.** The gateway rewrites plain DNS (port 53) and NTP (udp port 123) from IOT to any other address so that it goes to `192.168.0.12`. This catches devices with a hardcoded resolver or time server.
3. **Local services.** AdGuard Home answers DNS and chrony answers NTP. IOT reaches both through `IOT to Home Assistant`.
4. **BLOCK policies.** The three DNS and NTP blocks are the fail-closed backstop for what the redirect cannot catch, and for everything if the redirect is removed.

Don't block NTP without a working local time server. A device with no clock fails TLS.

### AdGuard Home

AdGuard Home runs as the Home Assistant add-on `a0d7b954_adguard` and is the resolver for IOT
only. The main LAN uses the UDM resolver.

- **Listener:** `0.0.0.0:53`. The add-on default binds `127.0.0.1`, so `bind_hosts` under `dns` in `AdGuardHome.yaml` is changed. The admin UI stays on `127.0.0.1` behind Home Assistant Ingress.
- **Upstream:** Cloudflare and Google DNS over HTTPS (`https://dns.cloudflare.com/dns-query` and `https://dns.google/dns-query`), bootstrapped through `1.1.1.1:53`, with DNSSEC on.
- **Blocking:** the AdGuard DNS filter. AdGuard is the only ad blocker for IOT.
- **No UniFi content filtering on IOT-zone networks.** A UniFi content-filter profile, ad blocking included, adds its network to the gateway's `dnsfilter` ipset, and UniFi's `DNSFILTER` chain then DNATs that network's port 53 traffic to the gateway's own CoreDNS on `127.0.0.1:1053`. The redirect in [_DNAT redirect_](#dnat-redirect) skips traffic already addressed to `192.168.0.12`, so every device that uses the DHCP resolver gets answered by the gateway instead of AdGuard and vanishes from the query log. The `Default` profile covers only the main LAN and can stay. To check, run `ipset list dnsfilter` on the gateway: no `192.168.2.0/24` or `192.168.5.0/24` may appear. See [_2026-10-31: IOT DNS bypassed AdGuard_](history.md#2026-10-31-iot-dns-bypassed-adguard).
- **Query log:** 90 days, per client, filterable by IOT address in the AdGuard UI. Alloy also ships it to Loki, as described in [_AdGuard Home query log_](observability.md#adguard-home-query-log).

### chrony

chrony runs as the Home Assistant add-on `a0d7b954_chrony` on `192.168.0.12:123`, at stratum 2.

Keep the add-on's `set_system_clock` option `false`, so that `chronyd` runs with `-x` and serves
time without adjusting the host clock. The host's own `systemd-timesyncd` sets the clock, and
two clients steering it make chrony log `System clock interference detected` and distrust its
own offset tracking.

### Blocks

DNAT happens in `nat PREROUTING`, ahead of the ZBF forward chains, so a redirected packet's
destination is already `192.168.0.12` when the firewall evaluates it and it matches
`IOT to Home Assistant`. `Block IOT DNS to Internet` and `Block IOT NTP to Internet` therefore
stay at about zero hits while the redirect is in place. `Block IOT to Public DNS Providers`
catches DNS over HTTPS (DoH) on port 443 to the listed resolvers, which the redirect cannot
rewrite.

To check that the blocks fire, query `{log_type="firewall", rule=~"Block IOT.*"}` in Loki.

Two gaps remain:

- **DoH to a provider outside the address group** passes on port 443. Closing it needs filtering on the TLS server name.
- **IPv6 DoH is not covered**, because the address group is IPv4 only. The port rules have `ip_version: BOTH`, so they do cover IPv6 plain DNS and DNS over TLS.

### DNAT redirect

Three `nat PREROUTING` rules per IOT-zone interface on the UDM, `br2` (IOT) and `br5` (Nursery),
sit above UniFi's `UBIOS_PREROUTING_JUMP`. For `br2`:

```text
iptables -t nat -I PREROUTING -i br2 -p udp --dport 123 ! -d 192.168.0.12 -j DNAT --to-destination 192.168.0.12  # NTP -> chrony
iptables -t nat -I PREROUTING -i br2 -p udp --dport 53  ! -d 192.168.0.12 -j DNAT --to-destination 192.168.0.12  # DNS -> AdGuard
iptables -t nat -I PREROUTING -i br2 -p tcp --dport 53  ! -d 192.168.0.12 -j DNAT --to-destination 192.168.0.12  # DNS -> AdGuard
```

- **No source NAT is needed.** The target is on a different subnet, so replies route back through the UDM and the connection tracker reverses the DNAT. `rp_filter` is loose (`2`), so the return path is not dropped. Keeping the real source address preserves per-device visibility in the chrony and AdGuard logs.
- **Flush the connection tracker after inserting a rule.** Live UDP flows bypass a freshly inserted PREROUTING rule until they expire. `apply.sh` runs `conntrack -D -p udp --dport PORT` for the ports it changes.

### Persistence

The UDM (UniFi OS 6.0.17, which uses iptables-legacy) clears custom iptables rules on reboot.
The following files restore them at boot:

| Path | Purpose |
|---|---|
| `/persistent/iot-redirect/apply.sh` | Inserts the three DNAT rules for each interface in its `IFACES` list if they are missing, then flushes the connection tracker. `/persistent` survives reboot and firmware upgrade. A new IOT-zone network needs its bridge interface added to `IFACES`. |
| `/persistent/iot-redirect/install.sh` | Writes and enables the systemd unit. Run it again if the unit is missing. |
| `/etc/systemd/system/iot-redirect.service` | A `oneshot` unit that runs `apply.sh` after `network-online.target` and `udapi-server.service`, with a 30-second sleep so that udapi builds its ruleset first. |

The unit survives a firmware upgrade. The UDM's root filesystem is an overlay whose writable
layer persists across upgrades, so files written to `/etc` stay in place; the unit came through
the upgrade to UniFi OS 6.0.17 intact. After an upgrade, confirm it with
`systemctl is-enabled iot-redirect` and `journalctl -u iot-redirect -b`.

To re-apply the rules by hand, run `ssh root@192.168.0.1 '/persistent/iot-redirect/apply.sh'`
or `systemctl restart iot-redirect`. Don't use `systemctl start`: the unit is `RemainAfterExit`,
so `start` does nothing after the first run.

### Drift detection

If the redirect is removed, the port 53 and port 123 blocks start logging and the Grafana alert
in [_IOT DNAT redirect tripwire_](observability.md#iot-dnat-redirect-tripwire) fires. The
remediation is to run `apply.sh`.

## IOT internet destinations

`Log IOT to Internet (ALLOW)` makes the gateway emit one kernel firewall log line per IOT
internet connection. With the **firewall** category enabled in the UDM's remote logging, those
lines reach Loki over the syslog pipeline described in
[_UniFi firewall and DNS logs_](observability.md#unifi-firewall-and-dns-logs). To list a
device's destinations, query:

```text
{log_type="firewall", rule="Log IOT to Internet (ALLOW)"} |= "SRC=192.168.2.67"
```

The destinations are IP addresses, not domains. For the domains a device looks up, use the
AdGuard query log.

## Per-device internet block

Some IOT devices have a local-only Home Assistant integration and no need for the internet.
`Block IOT No-Internet Devices` cuts their WAN access, so a compromised device cannot exfiltrate
or phone home. The rule blocks WAN only: traffic to Home Assistant is untouched, and the DNS and
NTP redirects are LAN-local, so a blocked device keeps working time and resolution.

The rule is a custom ZBF policy that matches the source on client MAC
(`matching_target: CLIENT`, `matching_target_type: SPECIFIC`), so it needs no address group and
no DHCP reservations. A custom rule is required because an Object-Oriented Network (OON) policy
generates predefined rules, which sit in the predefined band and can never outrank the custom
catch-all ALLOW.

The rule's `source.client_macs` lists the following devices, each verified to have a local Home
Assistant path. The addresses are DHCP leases, not reservations, except the Dyson fan's, which
Home Assistant reaches by a fixed host (see [_Dyson fan_](maintenance.md#dyson-fan)):

| Device | IP | MAC | Local path |
|---|---|---|---|
| Master Bedroom - Norman Hub | .225 | `80:5e:4f:9d:da:a3` | norman_shutters |
| Master Bedroom - Clock | .42 | `c0:4e:30:13:33:d8` | esphome |
| Hallway - Doorbell | .49 | `d8:3b:da:45:62:b8` | esphome |
| Master Bedroom - Dyson Fan | .19 | `44:6f:f8:42:ba:f7` | dyson_local |
| Nursery - VELUX Gateway | .196 | `70:ee:50:6a:51:2d` | homekit_controller |
| Tom's Office - Aircon | .24 | `10:68:38:47:dc:b5` | daikin (local) |
| Master Bedroom - Aircon | .27 | `10:68:38:47:4c:7f` | daikin (local) |
| Living Room - Arylic LP10 | .237 | `00:22:6c:23:38:56` | linkplay |
| Tom's Office - Arylic LP10 | .245 | `00:22:6c:67:19:56` | linkplay |
| Master Bedroom - WiiM Sound | .10 | `40:fd:f3:66:ac:e4` | wiim |
| Basement - Dryer | .68 | `94:27:70:e6:c1:3d` | mqtt (hcpy local bridge) |

The block has the following effects:

- **Daikin, Dyson, VELUX and Norman** lose only the vendor cloud app (Onecta, MyDyson, VELUX Active), not Home Assistant control.
- **The dryer stays local** although it is a Home Connect appliance. The hcpy add-on bridges it to MQTT over the LAN, so the "Tumble Drier finished" notification still works.
- **The streamers keep working through Music Assistant**, which fetches the stream on the Home Assistant server and serves it over the LAN. Direct streaming on the device stops: Spotify Connect, the vendor app and on-device internet radio.

The following devices are deliberately left out of the rule:

- **The Everything Presence Lites and the Voice Assistants**, so that they can pull firmware.
- **Tom's Office - AirGradient**, which has a local API but keeps its internet access.
- **Cloud-dependent devices:** Nest Protect, the Eufy vacuum (its integration signs in to the Eufy cloud at every start), Netatmo, the Prusa cameras and the alarm module.

To change membership, edit the rule's `source.client_macs` in the UniFi UI (**Firewall**,
**Policies**, **Block IOT No-Internet Devices**) or through the firewall tools, then flush the
connection tracker for the affected address with `ssh root@192.168.0.1 conntrack -D -s IOT_IP`,
so that live flows are re-evaluated.

## Intrusion detection

The gateway's intrusion detection system (IDS) inspects the traffic of the IOT, Nursery and
Cameras networks against a set of threat signatures: exploit attempts, malware command-and-control
traffic, scans and known-bad addresses. The firewall policies decide which hosts may talk; IDS
looks inside the traffic they allow, such as an IOT device's internet connections.

The settings are in UniFi Network under **Settings** > **CyberSecure** > **Threat Management** >
**Intrusion Prevention**:

| Setting | Value | Reason |
|---|---|---|
| **Intrusion Prevention** | On | |
| **Selected Networks** | IOT, Nursery, Cameras | The untrusted networks. Default holds trusted hosts, and 5G Internet holds only the modem. |
| **Detection Mode** | **Notify** | Detects and logs without blocking, so a false positive cannot cut off a device. **Notify and Block** is intrusion prevention (IPS). |
| **Active Detections** | All categories, the default | |
| Protection level | Standard (Free) | The paid CyberSecure Enhanced adds signatures. |

- **Set it in the UniFi UI.** The `unifi-network` MCP server cannot set the protected networks, and refuses to enable IDS without a hand-picked category list. The raw settings API ignores the network scope.
- **Check the selected networks after turning it on.** UniFi selects every network when **Intrusion Prevention** is switched on.
- **To verify**, read `ips_mode` (`ids`) and `enabled_networks` from `GET /proxy/network/api/s/default/rest/setting/ips` with the API key, as in [_Firewall tools_](access-home-assistant.md#firewall-tools).

The change was made on 2026-11-11, as recorded in
[_2026-11-11: UniFi OS 6.0.17 and intrusion detection_](history.md#2026-11-11-unifi-os-6017-and-intrusion-detection).

## Protected management frames on the cameras WLAN

Protected management frames (PMF, 802.11w) are **required** on the `cameras` WLAN
(`pmf_mode: required`). Without PMF, anyone in radio range can forge deauthentication frames and
keep a wireless camera off the network, and the front-door doorbell is in range of the street.
The firewall and VLAN isolation don't help, because the attack never joins the network.

- **A new wireless camera must support PMF**, or it cannot join the WLAN. The G4 Doorbell Pro supports it, although Ubiquiti's specifications don't say so.
- **The WLAN stays WPA2.** PMF works with WPA2, so it doesn't need WPA3.
- **To verify**, check that the AP's config has `ieee80211w=2` and that the camera's station flags include `[MFP]`. The `cameras` WLAN is `wifi1ap5` on the Ground Floor AP:

  ```sh
  scripts/unifi-ssh device 192.168.0.205 'grep ieee80211w /etc/hostapd/wifi1ap5.cfg; hostapd_cli -p /var/run/hostapd -i wifi1ap5 all_sta | grep -E "^[0-9a-f]{2}:|flags"'
  ```

  The interface name can change when WLANs are added or removed, so find it with `grep -l "ssid=cameras" /etc/hostapd/*.cfg` if the command returns nothing.

The test that confirmed doorbell support is in
[_2026-11-12: PMF on the cameras WLAN_](history.md#2026-11-12-pmf-on-the-cameras-wlan).

## Audit the isolation

To audit without the UI, query Traffic Flows by source network through the `unifi-network` MCP
server:

```text
unifi_get_traffic_flows(source_network_id="63ae39d7-c21f-4d0e-9503-e5418d0e0600", within_hours=168)   # IOT
unifi_get_traffic_flows(source_network_id="f8fe2d4e-4046-4c3c-a4cf-346211bfbda1", within_hours=168)   # Cameras
unifi_get_traffic_flows(source_network_id="b4cf0b75-0452-4bfb-9f86-b04bd5dae468", within_hours=168)   # Nursery
```

Each flow carries an `action` (`allowed` or `blocked`), a `direction` and the policies it
matched. A healthy result has the following properties:

- **IOT and Nursery:** the only allowed `local` destinations are `192.168.0.12`, on a port in `Home Assistant IOT Ports`, and the network's own gateway address (`192.168.2.1` or `192.168.5.1`). An allowed `local` DNS or NTP flow to a public address is the DNAT redirect at work. Any other allowed local destination is a rule gap.
- **Cameras:** the only allowed local destination is the gateway, which hosts the NVR. Any allowed internet flow is a breach.
- **All three, to the gateway:** allowed flows use only the ports in [_Ports that IOT and Cameras reach on the gateway_](#ports-that-iot-and-cameras-reach-on-the-gateway).
- **Both:** blocked flows to other LAN hosts show the containment policies doing their job.

`unifi_get_traffic_flow_statistics` gives a top-talkers and top-blocked overview. Loki keeps the
firewall log lines of every logged policy for 30 days.

Traffic Flows lists finished connections only. To see the connections that are open, run
`conntrack -L -d 192.168.0.12` on the gateway. An entry whose source port is a service port, such
as 443, is a connection that Home Assistant started and the tracker picked up in the middle.

## Known gaps

- **UDP ports 32768 to 60999 on the gateway stay open** to an IOT device that sends from port 5353, and to a camera that sends from port 10001, because discovery replies need them.
- **Persistence is boot-only.** A controller provision can flush the DNAT rules, and nothing restores them until the next reboot or a manual `apply.sh`. The drift alert reports it. If it recurs, add a self-healing timer.
- **The audit is manual.** Run the Traffic Flows queries periodically.
- **The camera ports are not locked to their cameras,** as described in [_Wired port hardening_](#wired-port-hardening).
- **Port isolation does not separate the two port groups** on the `Basement Switch` and `Garage Switch`, as described in [_Same-VLAN isolation_](#same-vlan-isolation).
