# Access Home Assistant

This document covers each way to reach Home Assistant, the UniFi gateway and Grafana Cloud, and
the operating quirks of each tool.

## Home Assistant MCP server

To read and write live Home Assistant configuration, use the
`mcp__claude_ai_Home__home-assistant_*` tools.
The server is [`ha-mcp`](https://github.com/homeassistant-ai/ha-mcp), the unofficial Home
Assistant MCP server, and its tools are the `ha_*` family (`ha_get_state`, `ha_set_entity`,
`ha_get_integration`, `ha_search`, `ha_config_get_dashboard`).

### Setup

ha-mcp runs inside Home Assistant as the `ha_mcp_tools` custom component from HACS, and reaches
Claude Code through the [_Cloudflare MCP portal_](#cloudflare-mcp-portal) rather than as a local
MCP server. The portal is one claude.ai connector, which serves terminal sessions, claude.ai and
Claude Code cloud environments, with nothing to configure per machine.

- **Listener:** the **HA-MCP Server** entry serves MCP on port 9584 of the Home Assistant host (its `server_port` option), under a secret path that begins `private_`. The path is the only credential and the listener binds every address, so the LAN can reach it too. Don't commit the path: write `<secret-path>` instead (see the [PII and secrets policy](CLAUDE.md#pii-and-secrets-policy)).
- **Webhook:** the entry's `enable_webhook` option is off, so Home Assistant's public URL doesn't serve MCP. Leave it off, because the webhook endpoint is internet-facing and the portal doesn't need it.
- **Connector:** the portal's connector on claude.ai is named `Home`, and the portal's server ID is `home-assistant`. Together they set the tool prefix. To re-authorise, reconnect the connector on claude.ai, not with `/mcp`.
- **Startup:** terminal sessions fetch connectors at startup, so restart Claude Code after you add or re-authorise the connector. Connectors only load when Claude Code is logged in with a claude.ai subscription, not when `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN` or `apiKeyHelper` is in use.
- **No `.mcp.json`:** don't add Home Assistant to a project `.mcp.json`. It duplicates every tool under a second prefix, and the secret path must not be committed.

### Operating notes

- **Write tools need a rotating acknowledgement key.** `ha_config_set_automation`, `_script`, `_scene`, `_helper` and `_dashboard` refuse with `BPS_ACKNOWLEDGMENT_REQUIRED` until you read the server's best-practices skill and pass the key it prints as `BestPracticeKey`. The key rotates hourly, so re-read the skill when a key from earlier in the session is rejected.
- **Pass `MandatoryBPS=false` on later writes.** Without it, each write echoes the full reference files back, which can push the tool result past its size limit and hide the `success` and `entity_id` fields.
- **`python_transform` needs a `config_hash`** from a preceding `ha_config_get_automation`. It is the cheapest way to make a small edit without re-sending a large config.
- **The REST config API is not gated.** `./scripts/ha-api /api/config/automation/config/<id> -X POST -d @file.json`, followed by `POST /api/services/automation/reload`, runs the same validation with no skill round trip.
- **`ha_get_logs` searches a bounded window** of a buffer that holds about four hours. For anything older, query Loki as described in [_Home Assistant's own logs_](observability.md#home-assistants-own-logs).

## Music Assistant MCP server

Music Assistant's [FastMCP server plugin](https://www.music-assistant.io/plugins/fastmcp-server/)
serves an MCP server from inside the add-on, and its tools are the `mcp__ma__*` family, in
categories such as `players_`, `playback_`, `queue_`, `config_` and `debug_`. Use it to read
players and to change player settings such as `tts_pre_announce`.

### Setup

- **Endpoint:** `http://192.168.0.12:8095/mcp/v1` on the Music Assistant add-on's public port. It is reachable directly only from the LAN. Cloud environments and claude.ai reach it through the [_Cloudflare MCP portal_](#cloudflare-mcp-portal).
- **Auth:** a bearer token from Music Assistant, sent as an `Authorization` header. The Music Assistant config entry's token in Home Assistant is rejected on port 8095.
- **Scope:** add the server at local scope, so that the token stays in `~/.claude.json` and out of the repo's `.mcp.json`. Name it `ma`, which sets the tool prefix:

  ```sh
  claude mcp add --scope local --transport http ma http://192.168.0.12:8095/mcp/v1 \
    --header "Authorization: Bearer MA_TOKEN"
  ```

  Replace `MA_TOKEN` with the token. After you add the server, run `/reload-plugins` or restart Claude Code.

### Operating notes

- **Players are addressed by `player_id`,** which is the `unique_id` of the Home Assistant proxy entity. `players_list_players` hides disabled and unavailable players unless you pass `include_disabled` and `include_unavailable`.
- **`config_get_entries` lists the keys a player accepts.** `config_set_player_value` and `config_save_player` reject any other key, and take `dry_run: true` to return a diff without saving.
- **The player name is not a config key,** so the MCP server cannot rename a player, and it cannot enable or disable one either. Rename a player in the Music Assistant web UI, or use the internal WebSocket described in [_Remove a Music Assistant player_](dashboards.md#remove-a-music-assistant-player).

## Zigbee2MQTT MCP server

The [Zigbee2MQTT MCP app](https://github.com/alexpfau/zigbee2mqtt-mcp/tree/main/homeassistant-app)
on Home Assistant reads and administers the Zigbee network over MQTT. Sessions reach it through
the [_Cloudflare MCP portal_](#cloudflare-mcp-portal), where its server ID is `zigbee2mqtt`, which
sets the tool prefix.

- **Listener:** port 9584 inside the app's container, at `http://b73f18b2-zigbee2mqtt-mcp:9584/mcp`. The port is not published on the Home Assistant host, so only other containers reach it, and every request needs the app's `http_auth_token` as a bearer token.
- **Write mode:** `write_mode` is `safe`, which limits the tools the app exposes. Leave it there unless a task needs more, and set it back afterwards.
- **Broker:** `mqtt_url` is `mqtt://core-mosquitto:1883`, with `mqtt_username` and `mqtt_password` set to the `homeconnect` login described in [zigbee2mqtt-sync.md](zigbee2mqtt-sync.md). Set them explicitly. With them empty, the app asks the Supervisor for its MQTT service, and exits with `No MQTT broker found` whenever the Supervisor has lost Mosquitto's registration, which Mosquitto renews only when it starts.
- **To check it,** read the app's log: a healthy start ends with `MQTT broker: connected` and the number of devices that Zigbee2MQTT reports.

## Cloudflare MCP portal

A Cloudflare MCP server portal serves the Home Assistant, Music Assistant, UniFi and Zigbee2MQTT MCP servers
to claude.ai connectors, terminal sessions and Claude Code cloud environments, without publishing
any of them on the internet. Its parts are the following:

- **Tunnel:** a remotely managed Cloudflare Tunnel named `home-assistant`, run by the [Cloudflared app](https://github.com/homeassistant-apps/app-cloudflared) with only its `tunnel_token` option set. With a token, the app ignores every other option, so it publishes nothing on its own. The token is in the tunnel's page in the Cloudflare dashboard.
- **Routes:** private routes only for the portal. The tunnel's one published route is Home Assistant's own web UI, described in [_Remote access_](#remote-access). The private routes are the following:
  - A CIDR route for `172.30.32.1/32`, the Supervisor bridge address of the Home Assistant host, for Home Assistant and Music Assistant. Use an IP route here rather than a hostname route, because Gateway can filter a hostname only on port 443 and the port filter in the next item needs an IP.
  - A hostname route for `local.hass.io`, which covers the container hostname of every app, for the UniFi MCP and Zigbee2MQTT MCP apps. A new MCP app needs no route of its own, but it does need its address in the Gateway allow policy of the next item. The route itself resolves every app's hostname, so the Gateway policies are what stop the portal's servers and devices enrolled in the Zero Trust organisation from reaching the other apps.
- **Gateway network policies:** `Allow MA MCP` and `Allow HA MCP` allow `172.30.32.1` on ports 8095 and 9584, and `Block rest of HA host` blocks every other port on that address. Keep the block after the two allows. The host route reaches the whole host, so without the block policy the portal could also reach Home Assistant on 80, the Music Assistant panel on 8094 and AdGuard. `Allow app MCP servers` allows the UniFi MCP container (`172.30.33.7`, ports 3000 and 3001) and the Zigbee2MQTT MCP container (`172.30.33.9`, port 9584), and `Default deny for private traffic` comes last and blocks every other private address, which covers the other app containers that the hostname route reaches. Gateway matches the container's address, not its hostname, so when an MCP app is added or reinstalled, read its `ip_address` from the Supervisor's app info and update the allow policy. A server that the default deny blocks fails its sync in the portal.
- **MCP servers:** each has **Route traffic through Cloudflare Gateway** on, and its credential is stored only in the Cloudflare dashboard:

  | Server | URL | Credential |
  |---|---|---|
  | Home Assistant | `http://172.30.32.1:9584/<secret-path>` | The secret path of the **HA-MCP Server** entry, in the URL |
  | Music Assistant | `http://172.30.32.1:8095/mcp/v1` | A Music Assistant long-lived token named `Cloudflare MCP portal` |
  | UniFi Network | `http://39e0dbb4-unifi-mcp.local.hass.io:3000/mcp` | The UniFi MCP app's `http_auth_token` option |
  | UniFi Protect | `http://39e0dbb4-unifi-mcp.local.hass.io:3001/mcp` | The same `http_auth_token` |
  | Zigbee2MQTT | `http://b73f18b2-zigbee2mqtt-mcp.local.hass.io:9584/mcp` | The Zigbee2MQTT MCP app's `http_auth_token` option |

  To rotate a token, create the new one, paste it into each server that uses it in Cloudflare, then revoke the old one. A new `http_auth_token` takes effect when the UniFi MCP app restarts, so update both UniFi servers straight after.
- **Portal:** on a custom domain in the Zero Trust dashboard (**Access controls** → **MCP Portals**), with managed OAuth and `https://claude.ai/api/mcp/auth_callback` in **Allowed redirect URIs**. Connect a client to the portal URL with `/mcp` on the end.
- **Access policies:** the portal and every server share one reusable policy, `Personal Email`, which allows only Tom's email. Attach it to each new server rather than creating another, so that a change to who can sign in is made in one place. A server with no policy fails sign-in with "No allowed servers available, check your Zero Trust policies".

Leave Music Assistant's web server listening on all addresses (`bind_ip` `0.0.0.0`). Binding it to
one address makes Music Assistant advertise that address to speakers, which breaks artwork and the
Sendspin web player. Keep `require_auth` on in Music Assistant's MCP plugin, because port 8095
stays reachable from the LAN.

The UniFi servers include write tools for the firewall, WLANs and Protect, and the portal offers
them to every claude.ai chat and cloud session. Turn off tools that no session needs in the
portal's tool list.

## Remote access

Home Assistant's web UI and API are public at `https://<your-ha-external-host>`, a hostname in a
Cloudflare zone. Cloudflare's web application firewall (WAF) filters each request, and the
`home-assistant` tunnel of the [_Cloudflare MCP portal_](#cloudflare-mcp-portal) carries it to
Home Assistant, so the gateway forwards no port. Don't write the hostname in this repo (see the
[PII and secrets policy](CLAUDE.md#pii-and-secrets-policy)). Its parts are the following:

- **Published route:** the tunnel has one published application route, from the hostname to `http://homeassistant:80`. Cloudflare creates the proxied DNS record with the route. To move a hostname onto the tunnel, delete its existing DNS record first, because the route cannot be added while a record of that name exists.
- **Trusted proxy:** Home Assistant trusts `172.30.33.0/24`, the network that the Cloudflared app runs on, and reads the client address from `X-Forwarded-For`. Without it, Home Assistant answers every tunnelled request with `400: Bad Request`. With it, sign-in records and IP bans see the client's address rather than the app's. Set it in the Home Assistant UI, not in an `http:` block in `configuration.yaml`, and the Home Assistant MCP server refuses to write that key.
- **External URL:** Home Assistant's external URL (**Settings** → **System** → **Network**) is the hostname, and each mobile app uses it as its explicit external URL.
- **Country rule:** the WAF custom rule `Block Home Assistant outside GB` blocks every request to the hostname from outside the United Kingdom, with no exceptions. Before you use Home Assistant from another country, add that country to the rule, or connect through Tailscale.
- **Login rate limit:** the rate limiting rule `Rate limit Home Assistant login` blocks an address for 10 seconds after five requests in 10 seconds to a path that starts with `/auth/login_flow`. The free plan allows one rate limiting rule, and only a 10-second period and duration.
- **TLS:** on the zone's **SSL/TLS** → **Edge Certificates** page, **Always Use HTTPS** is on and **Minimum TLS Version** is TLS 1.2. Cloudflare redirects a plain HTTP request to HTTPS before it can carry a sign-in, and refuses TLS 1.0 and 1.1. Both settings apply to every proxied hostname in the zone. The zone's encryption mode (**SSL/TLS** → **Overview**) is Full (strict), so Cloudflare reaches an ordinary origin only over HTTPS with a valid certificate. The tunnel carries its own encryption and ignores the mode, which is there so that a proxied DNS record added to the zone can't send traffic to its origin in plain HTTP. HTTP Strict Transport Security (HSTS) is off, and [issue 50](https://github.com/tomwilkie/home/issues/50) tracks enabling it.
- **Bot Fight Mode:** don't turn it on. It applies to the whole zone, a custom rule cannot skip it, and it challenges clients that are not browsers, such as the mobile app.
- **Home Assistant Cloud:** Remote UI is off, so the `ui.nabu.casa` address does not serve Home Assistant and cannot bypass the WAF. Don't turn it back on. Cloud webhooks don't use Remote UI, so they are unaffected.

Cloudflare terminates TLS for the hostname, so it can read the traffic. The free plan refuses a
request body over 100 MB, so upload a larger backup from the LAN. To see what the WAF blocked and
why, open **Security** → **Analytics** → **Events** for the zone.

## Home Assistant CLI

`hass-cli` downloads and uploads dashboards, and sends raw WebSocket commands
(`hass-cli raw ws`) for registry updates that the MCP server cannot make. The dashboard commands
are in [_Workflow_](dashboards.md#workflow).

The `dashboard` subcommands are not in upstream
[`home-assistant/home-assistant-cli`](https://github.com/home-assistant/home-assistant-cli).
They live on the `add-dashboard-commands` branch of the fork
[`tomwilkie/home-assistant-cli`](https://github.com/tomwilkie/home-assistant-cli/tree/add-dashboard-commands).
Install from the fork:

```sh
pipx install git+https://github.com/tomwilkie/home-assistant-cli.git@add-dashboard-commands
```

`hass-cli` reads the connection from the environment. The token is a long-lived access token,
separate from the MCP portal's sign-in, and stays out of files:

```sh
export HASS_SERVER=http://homeassistant.local
export HASS_TOKEN=<your-long-lived-token>
```

## SSH

SSH is a last resort for information that the MCP server and API don't expose. Before you reach
for it, try `ha_get_integration(domain="<domain>")`, which returns config entries and their
option values: the `suggested_value` of each field in `options_schema` is the live value. For
the full options flow schema of one entry, use
`ha_get_integration(entry_id="...", include_schema=True)`.

To run a command, use `ssh root@homeassistant.local -C "<command>"`. Host key verification fails
with any other username or hostname.

The registry files live in `/config/.storage/` on the Home Assistant host:

| File | Contents |
|---|---|
| `core.entity_registry` | `.data.entities[]` (active) and `.data.deleted_entities[]` (orphaned, with `orphaned_timestamp`, `platform` and `entity_id`) |
| `core.device_registry` | `.data.devices[]` (active) and `.data.deleted_devices[]` (removed, with `identifiers` as `[integration, id]` pairs and `orphaned_timestamp`) |
| `core.config_entries` | `.data.entries[]` (active only) |

Inspect these files only. Don't edit them while Home Assistant is running, because it overwrites
the changes.

The following `jq` query counts deleted entities by platform, and the same shape works for the
other registries:

```bash
jq '[.data.deleted_entities[] | .platform] | group_by(.) | map({platform: .[0], count: length}) | sort_by(-.count)' /config/.storage/core.entity_registry
```

## UniFi MCP servers

The home network and cameras run on a UniFi Dream Machine Pro Max (UDM), which hosts UniFi
Network and UniFi Protect. Two MCP plugin servers from the
[`sirkirby/unifi-mcp`](https://github.com/sirkirby/unifi-mcp) marketplace expose it:

- **`unifi-protect`** covers cameras, the network video recorder (NVR), events and Alarm Manager rules.
- **`unifi-network`** covers clients, devices, firewall and DHCP reservations.

### Setup

- **Remote access:** the [UniFi MCP app](https://github.com/tomwilkie/home-assistant-addons/tree/main/unifi_mcp) on Home Assistant runs the Network and Protect servers for claude.ai and cloud sessions, through the [_Cloudflare MCP portal_](#cloudflare-mcp-portal). The rest of this section covers the local plugins.
- **Install** through the Claude Code plugin marketplace: `/plugin marketplace add sirkirby/unifi-mcp`, then `/plugin install unifi-protect@unifi-plugins` and `unifi-network@unifi-plugins`.
- **Auth** uses a dedicated local admin account on the UDM (**Admins & Users**, **Restrict to Local Access Only**, no MFA), not a Ubiquiti cloud account.
- **Credentials** live in the plugin options, not the shell environment. From plugin 1.0.0 the launcher sets every `UNIFI_NETWORK_*` and `UNIFI_PROTECT_*` variable from the saved options, so an exported variable is overridden with an empty value and the server starts in setup mode with only a setup-status tool. Review or change the options with `/plugin`, then the plugin name, then **Configure options**: host `192.168.0.1`, the local admin username, and the password and API key in masked fields that go to the macOS keychain. Keep `UNIFI_API_KEY` exported for the raw API `curl` commands in this document. After an options change, run `/reload-plugins`; `/mcp reconnect` keeps the options the session started with.
- **The setup skills can fail on this project.** `/unifi-network:unifi-network-setup` and its Protect twin stop with a generic "could not validate or save configuration" error, because their checker reads an `env` block from `.claude/settings.local.json` that this project's file does not have. To save options without the dialog, pipe a JSON object to `claude plugin configure unifi-network@unifi-plugins --values-stdin`, built with `jq --arg` from the shell so that no secret appears on a command line.
- **Tool loading is lazy.** Call `protect_tool_index` or `unifi_tool_index` to discover tools, then `protect_execute` or `unifi_execute` to run them. Write tools take `confirm: false`, which returns a preview, then `confirm: true`, which applies the change.
- **The UniFi site name is the home street address**, so `unifi_get_site_settings` and some device payloads return it. Don't echo it into repo files or commit messages.

### Useful operations

- **Reserve a DHCP address** with `unifi_set_client_ip_settings(mac_address, use_fixedip=true, fixed_ip=...)`. The server matches clients by lowercase MAC. If a MAC lookup returns "not found", find the record with `unifi_lookup_by_ip`.
- **Read and write Protect alarm rules** with `protect_alarm_list_rules`, `protect_alarm_get_rule` and `protect_alarm_update_rule`. Each rule's ID is a UUID (for example `01a18319-106f-7ce0-8948-bc394d9a7a89`, the "Ring" rule), and a rule lists its triggers, its actions and the cameras in its scope. Take the ID from `protect_alarm_list_rules` rather than from an older note, because the console replaced the legacy automation IDs, which ended in `_new`.
- **Find a wired device's switch and port** with `unifi_get_client_details(mac_address, summary=false)`, which returns `sw_mac`, `sw_port` and `last_uplink_name`. Read port isolation from `unifi_get_switch_ports(device_mac)` in `port_overrides[].isolation`.
- **Update a WLAN or network** with `unifi_update_wlan` or `unifi_update_network`. Both take the changed fields inside an `update_data` object, for example `update_data: {l2_isolation: true}`.

### Switch port overrides

A switch's per-port settings are its `port_overrides` array, and a port with no entry uses the
defaults. The following notes cover reading and writing it:

- **`unifi_set_switch_port_profile` replaces the whole array.** Read the current overrides with `unifi_get_switch_ports`, change the entries you need, and send every entry back. A port you leave out reverts to the defaults, which is also how to reset one port.
- **The tool passes fields through unchecked,** and the controller drops or rewrites what it does not accept without an error. After a write, wait for the switch to finish provisioning (`state` `1`), then read `port_overrides` and `port_table` back from `GET /proxy/network/api/s/default/stat/device/SWITCH_MAC` with the API key.
- **To block tagged VLANs,** set `forward: native` and `tagged_vlan_mgmt: block_all`.
- **To disable a port,** set `port_security_enabled: true` with an empty `port_security_mac_address`. The controller then stores `forward: disabled`, and `port_table` shows `enable: false`. Sending `forward: disabled` on its own does nothing: the controller rewrites it to `all`.
- **To lock a port to a UniFi device,** set `trusted_port_mac` to the device's MAC address. The UI offers the setting only on a switch whose `switch_caps.feature_caps2` advertises it.
- **For any other field name, read the Network web app** on the gateway, under `/usr/lib/unifi/webapps/ROOT/app-unifi/react/js`. The UI's labels are in `data/locales/en`, and the code that builds a port override names each field.

### Firewall tools

The VLAN and firewall design is in [network-security.md](network-security.md). The following
notes cover the tools:

- **The firewall tools need `UNIFI_API_KEY` and Zone-Based Firewall enabled on the UDM.** If either is missing, the reads return `success: true` with an empty list, not an auth error. To tell the two apart, call `unifi_get_firewall_policy_ordering`: a `401` means the key is missing or wrong, and a `400` means the key works and the gap is elsewhere.
- **The MCP server creates, updates and deletes policies and groups, but not zones.** Create zones and assign networks in the UniFi UI, then reference their IDs.
- **`unifi_create_firewall_policy` takes a `policy_data` object.** The `source` and `destination` fields are each `{zone_id, matching_target}`, where `matching_target` is one of the following:
  - `ANY`
  - `IP` with `matching_target_type: SPECIFIC` and `ips: [...]`
  - `NETWORK` with `matching_target_type: OBJECT` and `network_ids: [...]`
  - `CLIENT` with `matching_target_type: SPECIFIC` and `client_macs: [...]`
- **Set `create_allow_respond: false` on an ALLOW policy whose destination is the Gateway zone.** The controller otherwise refuses it with `FirewallPolicyCreateRespondTrafficPolicyNotAllowed`.
- **Set `logging: true` on BLOCK rules**, so the audit and the Loki pipeline see them.
- **A created custom rule lands last in its zone pair.** Move it with the V2 pair `unifi_get_firewall_policy_order` and `unifi_set_firewall_policy_order`, whose IDs are V2 policy IDs. `unifi_reorder_firewall_policies` returned HTTP 500 and `index` edits through `unifi_update_firewall_policy` had no effect. The steps are in [_Rule ordering_](network-security.md#rule-ordering).
- **`unifi_get_traffic_flows` is read-only and lags real time.** It returns allowed and blocked flows, one page per call, and each flow names the policies it matched.

If an MCP write tool fails, the UniFi API key also authenticates the raw v2 API. `GET` and
`POST` the collection, and `PUT` or `DELETE` a single policy by `_id`:

```sh
curl -sk -H "X-API-KEY: $UNIFI_API_KEY" \
  https://192.168.0.1/proxy/network/v2/api/site/default/firewall-policies[/POLICY_ID]
```

## UniFi SSH

`scripts/unifi-ssh` logs in to the UniFi gateway or to an adopted UniFi device, with the
credentials read from 1Password by the `op` CLI. Both sets live on the
`House Stuff/Unifi Ubiquiti Account` item:

| Target | User | 1Password fields |
|---|---|---|
| Gateway (UDM, `192.168.0.1`) | `root` | `Gateway SSH Password` |
| Adopted devices (access points, switches, U5G Max) | `Device SSH User` | `Device SSH Password` |

```sh
scripts/unifi-ssh gateway                                   # interactive shell on the UDM
scripts/unifi-ssh gateway 'conntrack -L -d 192.168.2.10'    # one command
scripts/unifi-ssh device 192.168.4.34                       # shell on the U5G Max
scripts/unifi-ssh device 192.168.4.34 "uiwwand-chat -t 5 'AT!GSTATUS?'"
```

Arguments after the target pass straight to `ssh`. For the `ssh root@192.168.0.1 …` commands in
[network-security.md](network-security.md), substitute `scripts/unifi-ssh gateway`.

- **The two sets of credentials are not interchangeable.** The gateway takes its own root password. Every adopted device takes the site-wide **Device SSH Settings** credentials (UniFi Network → Devices → **Device Updates and Settings**), so a change there must be copied to 1Password.
- **The script is its own askpass helper.** `ssh` reads a password only from a terminal or from an `SSH_ASKPASS` program. The script sets `SSH_ASKPASS` to itself with `SSH_ASKPASS_REQUIRE=force`, and when `ssh` calls it back it prints the `op read` result. Only the 1Password _reference_ is passed in the environment, so the password never reaches the command line, the environment or a file, and `sshpass` is not needed.
- **`op` must be signed in.** If 1Password is locked, the desktop app prompts to unlock it. If `op read` fails, `ssh` gets no password and reports `Permission denied`, so run the `op read` on its own to see the real error.
- **New host keys are accepted automatically** (`StrictHostKeyChecking=accept-new`). With askpass forced, a host-key yes/no prompt would be answered with the password and fail. A _changed_ key still fails, as it should: after a reinstall, remove the old entry with `ssh-keygen -R HOST`.
- **The script requires OpenSSH 10.1 or later.** It passes `WarnWeakCrypto=no-pq-kex`, because UniFi devices offer no post-quantum key exchange and OpenSSH 10 otherwise warns on every connection. Older clients reject the option.
- **The devices run BusyBox `ash`, not bash**, with a reduced command set (the U5G Max has no `hostname`, for example).

## Grafana

Home Assistant logs and metrics go to Grafana Cloud. To query them, use the `gcx` skills and
CLI. `gcx` is the [Grafana Cloud CLI](https://github.com/grafana/gcx), and the Claude skills are
a thin layer over it, so you install the two separately:

1. Install the CLI with Homebrew, then check it with `gcx version`:

   ```sh
   brew install grafana/grafana/gcx
   ```

   An older build under `~/go/bin` shadows the Homebrew binary on `PATH`, so remove it.

2. Install the skills through the Claude Code plugin marketplace, then run `gcx:setup-gcx` to authenticate:

   ```sh
   claude plugin marketplace add grafana/gcx
   claude plugin install gcx@gcx-marketplace
   ```

`gcx` stores its config and credentials under `~/.config/gcx`. Don't commit them.
