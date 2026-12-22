# Observability

[Grafana Alloy](https://grafana.com/docs/alloy/latest/) ships Home Assistant metrics and logs,
and continuous profiles of itself and of Home Assistant Core, to Grafana Cloud. It runs as a plain Docker container on the Home Assistant OS (HAOS) host, with
`network_mode: host` so that it reaches Home Assistant on `localhost:80`. A second Alloy
runs on the Synology NAS, as described in [_Synology NAS_](#synology-nas).

## Why Alloy is not an add-on

Add-ons run inside the Supervisor's managed Docker environment, which does not let a container
mount the host's `/proc` or `/sys`, and node exporter metrics need those mounts. The restriction
is deliberate, as the
[community thread](https://community.home-assistant.io/t/mount-hosts-proc-sys-into-add-on-container/848705/3)
and [discussion #3203](https://github.com/orgs/home-assistant/discussions/3203) explain, so
Alloy runs under Docker Compose outside the Supervisor.

## Why Alloy runs without AppArmor

`docker-compose.yml` runs Alloy with `apparmor=unconfined`, next to `seccomp:unconfined`. Alloy
shares the host's process namespace and reads other processes' `/proc` entries on every scrape.
Docker's default AppArmor profile, `docker-default`, denies those reads, and the kernel logs each
denial as an audit record, enough to overflow the kernel's audit backlog. The
[_AppArmor audit flood_](history.md#2026-10-30-apparmor-audit-flood) entry in history.md has the
measurements.

## Metrics

The following table lists the scrape jobs:

| Source | Job label | Notes |
|---|---|---|
| Alloy | `integrations/alloy` | Health and pipeline metrics |
| Node | `integrations/node_exporter` | CPU, memory, disk and network from `/proc` and `/sys` |
| Docker containers | `integrations/docker` | Per-container resource usage from cAdvisor |
| Home Assistant | `integrations/homeassistant` | All entity states from `/api/prometheus` |
| zigbee2mqtt | `integrations/zigbee2mqtt` | Link quality, availability, message and join counters, adapter queues, retries, data confirms and route indications, from the z2m exporter on `localhost:9142` |
| Unpoller | `integrations/unpoller` | UniFi device metrics, found through Docker service discovery because add-on DNS is unreachable from the host network. Includes the U5G Max's cellular metrics (`type="umbb"`, `unpoller_device_mbb_*`) from 2026-10-03. See [_Unpoller add-on_](#unpoller-add-on). |

### Match add-on containers on the slug

Add-on containers are named `<kind>_<repo>_<slug>`, where `<repo>` is `core`, `local` or an
eight-character repository hash, and the Supervisor has renamed `<kind>` before (`addon` to
`app`). Match the stable parts, not the prefix: the unpoller scrape keeps `/.+_unpoller`, and
the Docker log pipeline strips any `[a-z]+_(core|local|<8 hex>)_` prefix. `hassio_*` and compose
containers have no `<repo>` segment, so they pass through unchanged. A prefix match fails
silently, with no error and no `up == 0`, and the [_Exporter down_](#exporter-down) alert is the
backstop because it fires on a job that has vanished.

### Unpoller add-on

The UnPoller add-on comes from
[tomwilkie/home-assistant-addons](https://github.com/tomwilkie/home-assistant-addons), a copy
of [bluemaex's add-on](https://github.com/bluemaex/home-assistant-addons/tree/main/unpoller)
that bumps unpoller to v5.5.0, the first release with U5G Max (`umbb`) support. bluemaex's
Renovate holds major bumps for approval, so that add-on stayed on v3.5.0. The bump is proposed
upstream as
[bluemaex/home-assistant-addons#612](https://github.com/bluemaex/home-assistant-addons/pull/612).

- **Installed slug `39e0dbb4_unpoller`.** It has no prebuilt image, so the Supervisor builds it from the Dockerfile. To move to a newer unpoller, bump the tag in the Dockerfile and the add-on `version`, then update the add-on.
- **bluemaex's `71dadad1_unpoller` is stopped with `boot: manual`.** Both publish host port 9130, so only one can run, and both read `/config/addons/unpoller/up.conf`.

The UniFi-Poller dashboards in the Grafana `Unifi` folder come from
[unpoller/dashboards](https://github.com/unpoller/dashboards/tree/master/v2.0.0), which this
repo pins as a submodule at `observability/dashboards/unpoller`. Run `make unpoller-dashboards`
from `observability/` to deploy them. The target uploads every `* - Prometheus.json` file in
`v2.0.0` to the `Unifi` folder (UID `fwvr7h`, `UNPOLLER_FOLDER` in the `Makefile`) under its
upstream UID, so a dashboard that upstream adds is deployed with no change here. The InfluxDB
dashboards are skipped, because Alloy scrapes unpoller into Prometheus.
`UniFi-Poller: UMBB Insights - Prometheus` (`unpoller-umbb`) covers the U5G Max.

- **Don't edit these dashboards in Grafana.** The next deploy overwrites them with the upstream files. Propose a change upstream instead.
- **The target fills in the datasource.** Upstream files are import templates, so the target replaces every `${DS_…}` input with `grafanacloud-prom`, which also covers the USG dashboard's `${DS_UNIFI_POLLER}`, and drops the `__inputs` and `__requires` blocks. It also rewrites the `uid` of every `prometheus` datasource reference, because the Country Insights dashboard hard-codes upstream's UID instead of using an input.
- **Renovate opens a PR for every upstream commit.** Upstream has no releases or tags, so the submodule tracks `master`. A PR that touches only the InfluxDB dashboards can be merged without a deploy. After you merge one that changes a Prometheus dashboard, run `git submodule update` and then the target.

## Logs

Alloy gives every log stream an explicit `service_name` label, and the stream's `job` is
`integrations/<name>`. The explicit label overrides Loki's `discover_service_name`, which
otherwise picks the raw container name for Docker and the per-event CEF `name` label (`motion`,
`Ring`) for UniFi.

| Source | `service_name` | `job` | `instance` | Other labels |
|---|---|---|---|---|
| Alloy's own logs | `alloy` | `integrations/alloy` | hostname | |
| Docker container logs | container name with the add-on prefix stripped | `integrations/docker` | hostname | `container`, `stream`, `compose_service` |
| Systemd journal | `linux` | `integrations/linux` | hostname | `unit`, `level` |
| UniFi syslog | `unifi` | `integrations/unifi` | `udm` | `log_type`, plus the labels in [_UniFi syslog_](#unifi-syslog) |
| AdGuard Home query log | `adguard` | `integrations/adguard` | hostname | |
| ESPHome device logs | `esphome` | `integrations/esphome` | device name | `component`, `level`, `source` |

HAOS sends container output to journald as well as to Docker. The journal pipeline drops any
entry with a container name, because the Docker pipeline already ships it, and keeps Docker's
own `docker.service` lines, which have none. The cost is that container logs have no second
path: if the Docker pipeline stops matching a container, its logs are lost rather than still
arriving through the journal.

The AdGuard add-on's container stdout also arrives as `service_name=adguard` with
`job=integrations/docker`. That is AdGuard's operational log, not the query log, so select on
`job`.

Loki keeps logs for 30 days and rejects a longer query range.

### Home Assistant's own logs

Home Assistant Core's container log arrives as `service_name="homeassistant"`. Loki is the only
copy older than about four hours: `ha core logs`, the `error_log` API and the MCP `ha_get_logs`
tool all read a rolling in-memory buffer.

```sh
gcx logs query '{job="integrations/docker", service_name="homeassistant"}' \
  --from "2026-09-20T02:55:00Z" --to "2026-09-20T03:45:00Z" \
  --limit 5000 --jq '[.data.result[].values[].line] | .[]'
```

- **`--from` and `--to` are UTC, and the timestamps inside each line are local.** In British Summer Time a window aimed at the 04:00 restart by its log timestamps returns 05:00 instead.
- **The result shape is `.data.result[].values[].line`**, an object per entry, not the `[ts, line]` tuple of the raw Loki HTTP API.
- **A multi-line traceback arrives as separate log lines**, so a line filter that matches the exception misses the `Traceback` line and the frames. Pull the whole window and read around the match.

### UniFi syslog

The UDM's remote logging sends Common Event Format (CEF) over UDP, with no `<PRI>` prefix and
with the site name in the hostname position:

```text
Jun 17 12:42:00 <site name> CEF:0|Ubiquiti|UniFi Protect|7.1.83|2159|motion|3|UNIFIcategory=detection ... msg="..."
```

The RFC 3164 and RFC 5424 parsers reject this, so `loki.source.syslog "unifi"` listens with
`syslog_format = "raw"`, which passes each datagram through unparsed. `raw` is experimental, so
`docker-compose.yml` starts Alloy with `--stability.level=experimental`. The listener binds
`0.0.0.0:514`, reachable on the LAN at `192.168.0.12`.

One UDP stream carries four unrelated kinds of line, and without a split the sporadic camera
events are buried under firewall flow logs. `loki.process "unifi"` sets a `log_type` label from
`stage.match` blocks with `|=` line filters:

| `log_type` | Matches lines containing | Extra labels |
|---|---|---|
| `firewall` | `[CUSTOM` (the iptables policy log prefix) | `rule`, the policy name from `DESCR` |
| `dns` | `coredns[` | none |
| `cef` | `CEF:` | `product`, `name`, `severity` from the CEF header |
| `system` | anything else (UniFi OS daemons such as `mcad`, `earlyoom`, `wevent`) | none |

Only bounded fields become labels. Addresses, ports and DNS domains stay in the log body, and you
query them with `|=` or `|~`.

The site name in the hostname position is the home address. Alloy does not strip it, because the
logs go to a private Grafana Cloud stack. If that changes, add a `stage.regex` that keeps only
the part from `CEF:` onwards, plus a `stage.output`.

Configure the UDM side in the UniFi UI, not through the MCP server, because the site-settings
payload echoes the home address: enable remote logging, set **Server Address** to `192.168.0.12`
and **Port** to `514` (UDP), and select the categories. No firewall rule is needed, because the
ZBF predefined matrix allows gateway to Internal traffic.

### UniFi firewall and DNS logs

With the UDM's **firewall** logging category enabled, the stream carries two kinds of non-CEF
line.

**Firewall lines** (`log_type=firewall`) come from any policy with `logging: true`, and the
policy name is the `rule` label:

```text
Jun 19 10:14:06 <host> [CUSTOM1_WAN-A-10003] DESCR="Log IOT to Internet (ALLOW)"
IN=br2 OUT=eth8 SRC=192.168.2.67 DST=203.0.113.52 PROTO=TCP SPT=... DPT=443 ...
```

To narrow to one device, add a line filter:
`{log_type="firewall", rule="Log IOT to Internet (ALLOW)"} |= "SRC=192.168.2.67"`. The policies
are in [network-security.md](network-security.md).

**CoreDNS lines** (`log_type=dns`) are JSON and cover only the queries that the UDM's ad blocking
stopped (`"type":"dnsAdBlock"`). IOT resolution goes through AdGuard Home instead.

### Verify syslog ingestion

To tell "the UDM isn't sending" from "Alloy is dropping", capture on the host, which sees
packets before Alloy does, then read Alloy's own counters:

```sh
tcpdump -ni any udp port 514 -A
curl -s localhost:12345/metrics | grep -E 'loki_source_syslog_entries_total|loki_write_(dropped|sent)_entries_total'
```

Firewall lines are high-volume, and CEF events arrive a few per minute, so a short quiet capture
is normal for CEF alone.

### ESPHome device logs

Every ESPHome device's log lands in one stream, `job="integrations/esphome"`, by one of two
paths. The `source` label says which:

| `source` | Devices | Path |
|---|---|---|
| `syslog` | The custom devices in [esphome.md](esphome.md) | The device sends it straight to Alloy |
| `homeassistant` | The Voice Assistants and the Everything Presence Lites, which run vendor firmware | Home Assistant subscribes to the device's log and writes it into its own log, and Alloy moves the lines out of the Docker stream |

The custom devices send their log with the ESPHome
`syslog` component, as RFC 5424 over UDP, to `loki.source.syslog "esphome"` on
`192.168.0.12:5140`. The listener needs its own port, because the UniFi listener on 514 uses the
`raw` format. The devices are on the IOT VLAN, so port 5140 is in the firewall group that
`IOT to Home Assistant` allows, as described in
[_Ports that IOT reaches on Home Assistant_](network-security.md#ports-that-iot-reaches-on-home-assistant).

- **Labels come from the syslog header.** ESPHome puts the device name in the hostname field and the logging component (`wifi`, `api.connection`, `sensor` and so on) in the app name, so `loki.relabel "esphome"` maps them to `instance` and `component`, and the severity to `level`. All three are bounded.
- **`loki.process "esphome"` strips ANSI escape sequences.** ESPHome wraps some values, such as the SSID in the Wi-Fi config dump, in conceal codes meant for a serial console.
- **The log arrives while Home Assistant's API connection is down,** which is when it matters most, but not while the device is off Wi-Fi, and UDP drops packets under load.
- **Select on `job`, not `service_name`.** The removed ESPHome Device Builder add-on also logged as `service_name="esphome"`, under `job="integrations/docker"`, and that history stays in Loki until it ages out.

The vendor devices have **Subscribe to logs from the device** (`subscribe_logs`) on in their
ESPHome config entry options. Home Assistant writes each device line with the
`homeassistant.components.esphome.manager` logger as `<entry title>: [W][component:313]: ...`,
and `loki.process "docker"` matches that shape:

- **The labels match the syslog path.** `instance` is the config entry title in lower case with spaces as hyphens, which equals the ESPHome device name. `level` uses the syslog severity names, mapped from ESPHome's level letter. The line keeps only the device's message.
- **Only lines with the `[X][component]` prefix move.** The same logger writes Home Assistant's own warnings about the integration, and those stay in the `homeassistant` stream.
- **Home Assistant's `logger` level sets the detail.** At `default: info`, Home Assistant subscribes at ESPHome's CONFIG level, so DEBUG lines never leave the device. Raising `homeassistant.components.esphome.manager` to `debug` subscribes every device at ESPHome's most verbose level.
- **Nothing arrives while the API connection is down,** unlike the syslog path.
- **Keep `subscribe_logs` off for the custom devices,** or their lines arrive twice.

To read one device's API connection log, query:

```text
{job="integrations/esphome", instance="clock", component=~"api.*"}
```

To check that packets reach the host before Alloy parses them, capture on the port:

```sh
tcpdump -ni any udp port 5140 -A
```

### AdGuard Home query log

AdGuard Home is the IOT resolver, as described in
[_DNS and NTP forcing_](network-security.md#dns-and-ntp-forcing). Alloy ships its query log to
Loki so that DNS lookups can be queried with LogQL next to the firewall log. AdGuard keeps its
own copy for 90 days.

AdGuard has no log export, so Alloy reads the file:

- **Mount:** the add-on's data directory, `/mnt/data/supervisor/apps/data/a0d7b954_adguard/adguard/data`, is bind-mounted read-only at `/adguard`. Mounting the directory rather than the file means the tail survives rotation, which re-creates `querylog.json` with a different inode.
- **Tail:** `local.file_match` and `loki.source.file` tail only `querylog.json`, not the rotated `querylog.json.1`, so a rotation does not re-send a whole file.
- **Timestamp:** each line is one JSON object and becomes the log body. `stage.json` and `stage.timestamp` take the Loki timestamp from AdGuard's `T` field, so a catch-up after Alloy downtime keeps the real query times.

A line has the following shape, and the domain (`QH`) and client (`IP`) are parsed at query
time:

```text
{"T":"…","QH":"connect.prusa3d.com","QT":"AAAA","IP":"192.168.2.67",
 "Upstream":"https://dns.google:443/dns-query","Result":{},"Cached":true,…}
```

```text
{job="integrations/adguard"} | json | IP="192.168.2.67"
```

Only devices that resolve through AdGuard appear. A device that uses DoH shows up only as
destination addresses in the firewall log.

#### Flush every query to disk

`size_memory: 0` is set in `AdGuardHome.yaml`. AdGuard writes `querylog.json` only when its
in-memory buffer of `size_memory` queries fills, with no timer, so at the default of 1000 Loki
received the log in roughly hourly batches. `0` means a buffer of one, so Alloy ships each line
within seconds, at the cost of one small file append per DNS query.

The setting is not in the AdGuard UI or API, and AdGuard rewrites `AdGuardHome.yaml`. To change
it, stop the add-on (slug `a0d7b954_adguard`), edit
`/mnt/data/supervisor/apps/data/a0d7b954_adguard/adguard/AdGuardHome.yaml`, then start the
add-on.

## Profiles

`pyroscope.scrape "alloy"` scrapes Alloy's own pprof endpoints on `localhost:12345` and
`pyroscope.write` sends the profiles to Grafana Cloud Profiles, so you can see where Alloy spends
CPU and memory without capturing a profile by hand. The profiles carry `service_name="alloy"`,
`job="integrations/alloy"` and the host as `instance`. The endpoint comes from the stack lookup,
like the metrics and logs endpoints. The following command shows the CPU flame graph for the last
hour:

```sh
gcx profiles query -d grafanacloud-profiles '{service_name="alloy"}' \
  --profile-type process_cpu:cpu:nanoseconds:cpu:nanoseconds --since 1h
```

### Home Assistant profiles

The [`ha-pyroscope`](https://github.com/tomwilkie/ha-pyroscope) integration, installed through
HACS, runs the Pyroscope Python SDK inside Home Assistant Core. It pushes to
`pyroscope.receive_http "homeassistant"` on `http://localhost:4040` with no credentials, and
Alloy forwards the profiles through `pyroscope.write`, so the Grafana Cloud token stays in
`.env` and Home Assistant holds none. The profiles carry `service_name="homeassistant"` and an
`ha_version` tag. To see them, run the command above with `{service_name="homeassistant"}`.

- **Both receiver listeners bind to `127.0.0.1`.** The receiver has no auth, and Alloy runs on the host network, so a wildcard bind would let any LAN client push profiles. The `grpc` block is there because the gRPC listener otherwise binds `[::]` on a random port.
- **Change the sample rate under the integration's Configure.** Saving restarts the profiler. It defaults to 100 Hz.
- **Profiling is in-process, not eBPF.** `pyroscope.ebpf` cannot start on HAOS, because the kernel is built without syscall tracepoints (`CONFIG_FTRACE_SYSCALLS`). The [2026-10-29 entry](history.md#2026-10-29-ebpf-profiling-ruled-out) in history.md records the attempt.

The cAdvisor exporter has `disk` in `disabled_metrics`. cAdvisor collects disk usage by walking
every container's filesystem once a minute, which took about half of Alloy's CPU, and Alloy
exposes no setting for that interval. Without it, the `Disk usage`, `Filesystem Utilisation` and
`Inode Utilisation` panels on `docker-container-overview` are empty. The read and write panels
come from `diskIO`, which stays on.

## Environment variables

`make .env` writes `observability/.env` from a 1Password Environment with `op environment read`,
so the [1Password CLI](https://developer.1password.com/docs/cli/) must be signed in. `make up`
runs it when `.env` is missing, but never refreshes an existing file, so after you rotate a
secret, delete `.env` and run `make up` again. To set the values by hand instead, copy
`observability/.env.example` to `observability/.env` and set the following:

| Variable | Description |
|---|---|
| `STACK_NAME` | Grafana Cloud stack slug |
| `ACCESS_TOKEN` | `glc_…` token that can write metrics, logs and profiles |
| `HASS_METRICS_TOKEN` | Long-lived Home Assistant token for scraping `/api/prometheus`. It belongs to the `Alloy` user, which is not an administrator and is local-only, so the token is no use from the internet |

## Deployment

Run the following targets from the `observability/` directory. They act on the HAOS host over
SSH as `root@homeassistant.local`:

| Target | Action |
|---|---|
| `make deploy` | `push` then `up` |
| `make push` | Create `/homeassistant/alloy/` on the host and upload `alloy/config.alloy` |
| `make up` | `docker compose up -d`, after `make .env` if `.env` is missing |
| `make .env` | Write `.env` from the 1Password Environment |
| `make down` | `docker compose down` |
| `make restart` | `docker compose restart alloy` |
| `make logs` | Tail the last 100 lines of Alloy logs |
| `make ps` | Show container status |
| `make shell` | Open a shell inside the Alloy container |

`/homeassistant/alloy/config.alloy` is `/mnt/data/supervisor/homeassistant/alloy/config.alloy`
to the Supervisor. Alloy's persistent state is the Docker volume `alloy-data`.

Alloy's HTTP server listens on `127.0.0.1:12345` only. The UI and API have no auth, and with host
networking any other address puts them on the LAN. Query the API on the host itself, for example
`ssh root@homeassistant.local curl -s localhost:12345/-/ready`.

### Upgrading Alloy

Renovate watches the `image:` tag in `docker-compose.yml` and opens a pull request when Grafana
releases a new Alloy, with the release notes in the PR body. Its config is `renovate.json` at the
repo root. Check the breaking changes against the components in `alloy/config.alloy`, merge, then
run `make up` to pull the new image, because merging alone changes nothing on the host. The
container runs at `--stability.level=experimental`, so changes to experimental features apply
too. After the restart, confirm the container is `healthy` with `make ps` and look for `level=warn`
in `make logs`: a deprecation warning there means the config needs a change before the function
is removed. The NAS's `observability/nas/docker-compose.yml` pins the same image, so run
`make up` from `observability/nas/` as well.

## Synology NAS

A second Alloy runs on the Synology NAS (`NAS.local`, `192.168.0.18`, DSM 7.4, x86_64) under
DSM's Container Manager. Its config is in `observability/nas/` and follows the HAOS config, with
the Home Assistant, zigbee2mqtt, Unpoller, UniFi, ESPHome and AdGuard sources left out. Every
series and stream carries `instance="NAS"`.

| Source | Job label | Notes |
|---|---|---|
| Alloy | `integrations/alloy` | Health metrics and Alloy's own logs |
| Node | `integrations/node_exporter` | Reads the host's `/proc`, `/sys` and `/` from `/host/…`. The btrfs collector stays on, because the volumes are btrfs |
| Docker containers | `integrations/docker` | cAdvisor metrics and container logs |
| DSM SNMP | `integrations/snmp` | The Synology MIBs (disks, RAID, SMART, temperatures, fans, services) plus the standard interface, host-resources and UCD tables |
| DSM log files | `integrations/synology` | `/var/log/messages` and `/var/log/*.log`, with `source="file"` and a `filename` label |
| DSM Log Center | `integrations/synology` | Connection, file transfer and general logs, with `source="logcenter"`, `app` and `level` labels |
| Plex logs | `integrations/plex` | The Plex Media Server, scanner and plugin logs, with `service_name="plex"`, a `filename` label and, except on plugin logs, a `level` label |

### NAS container

- **The Docker root is `/volume3/@docker`,** on the volume Container Manager was installed on, and the compose file mounts it for cAdvisor. The `docker` shared folder is `/volume3/docker`, and the deployment lives in `/volume3/docker/alloy`.
- **No `rslave` on the bind mounts.** DSM's mounts are private, and Docker refuses to start a container that asks for slave propagation of a private mount.
- **No `/proc:/proc` mount, unlike HAOS.** With it, runc cannot write `/proc/self/attr/exec` to apply the AppArmor profile and the container fails to start. `pid: host` already gives the container the host's `/proc`.
- **The node exporter ignores DSM's `@` system folders.** DSM mounts `@docker` and, under `@appdata/ContainerManager/all_shares`, every shared folder a second time, so `mount_points_exclude` drops `/volume<n>/@…` to keep one `node_filesystem_*` series per volume.
- **The systemd journal is not read.** DSM runs syslog-ng, which writes the same lines to `/var/log`, and the journal is volatile. `bash_*.log` is excluded, because `bash_history.log` records every user's shell commands.
- **The file tail starts at the end of each file** (`tail_from_end`), so a first start does not ship each file's history.
- **Plex logs come from a file tail, not the Docker pipeline.** Plex runs as a DSM package and writes to `/volume3/PlexMediaServer/AppData/Plex Media Server/Logs`, which the compose file mounts at `/plex/logs`. The tail leaves out the rotated copies and `Plex Transcoder Statistics.log`, which holds XML session reports rather than log lines.
- **Alloy's HTTP server listens on `127.0.0.1:12345` only.** The UI and API have no auth, and with host networking any other address puts them on the LAN. SSH port forwarding is off for `twilkie` on DSM, so query the API on the NAS itself, for example `ssh twilkie@NAS.local curl -s localhost:12345/-/ready`.
- **The container mounts `/var/run/docker.sock` and `/run/udev`, and nothing else from `/var/run`.** cAdvisor, Docker discovery and the container log source need only the socket, and the node exporter's diskstats collector reads device properties from `/run/udev/data`. The socket still gives the container control of Docker, whatever the mount mode, which is one more reason the HTTP server stays on localhost.

### DSM SNMP

Alloy's embedded `snmp_exporter` config already has the `synology` module, and
`config_merge_strategy = "merge"` adds only an SNMPv3 auth built from `SNMP_USERNAME` and
`SNMP_PASSWORD`. Alloy queries `127.0.0.1`, so the credentials never cross the network. A missing
variable fails the whole config load, not only the SNMP scrape.

- **Check the scrape in Grafana Cloud, not through Alloy's component API.** `/api/v0/component/prometheus.exporter.snmp.synology/metrics?target=nas` ignores the target's `module` and `auth` and walks `if_mib` with the default `public_v2` community, which DSM drops, so it times out while the real scrape works. Query `up{instance="NAS", job="integrations/snmp"}` and `snmp_scrape_duration_seconds` instead.
- **The Network Interfaces panels on the Synology dashboards are empty.** The interface tables arrive (`ifHCInOctets`), but the panels' interface filters match nothing.

To configure DSM, open **Control Panel**, **Terminal & SNMP**, **SNMP**:

1. Select **Enable SNMP service** and **SNMPv3 service**. Clear **SNMPv1, SNMPv2c service**.
2. Set **Username** to `SNMP_USERNAME`, **Protocol** to **SHA** and **Password** to `SNMP_PASSWORD`.
3. Select **Enable SNMP privacy**, set **Protocol** to **AES** and the privacy **Password** to the same `SNMP_PASSWORD`.
4. Apply, then run `make restart` from `observability/nas/`.

### DSM Log Center

Log Center keeps its logs in its own database rather than in `/var/log`, so Alloy receives them
on `loki.source.syslog "logcenter"`, which listens on `127.0.0.1:5514` (TCP, RFC 5424). The
listener binds to localhost because it has no auth. To configure DSM, open **Log Center**,
**Log Sending**, set the server to `127.0.0.1`, the port to `5514`, the transfer protocol to
**TCP** and the log format to **IETF (RFC 5424)**, and apply.

### NAS deployment

Run the following targets from `observability/nas/`. They act on the NAS over SSH as `twilkie`
and run Docker with `sudo -n /usr/local/bin/docker`, which `/etc/sudoers.d/alloy` on the NAS
allows without a password:

| Target | Action |
|---|---|
| `make deploy` | `push` then `up` |
| `make push` | Upload `docker-compose.yml`, `config.alloy` and `.env` to `/volume3/docker/alloy` |
| `make up` | `docker compose up -d` |
| `make down`, `make restart`, `make logs`, `make ps` | As on the HAOS host |
| `make .env` | Write `.env` from the HAOS host's 1Password Environment, keeping only `STACK_NAME`, `ACCESS_TOKEN`, `SNMP_USERNAME` and `SNMP_PASSWORD` |

The full path to `docker` matters: the sudoers rule names `/usr/local/bin/docker`, and `sudo`'s
`PATH` does not include `/usr/local/bin`. `make push` creates the deployment folder with mode
`700` and `.env` with mode `600`, because `/volume3/docker` is writable by everyone.

The Synology dashboards are in [_Grafana dashboards_](#grafana-dashboards).

## Grafana dashboards

Dashboard JSON files live in `observability/dashboards/`. This repo is the source of truth, so
edit the file here and upload it to Grafana. Each dashboard sits in the Grafana folder of its
area, next to that area's alert rules, and the file records the folder.

| File | UID | Folder | Description |
|---|---|---|---|
| `docker-cluster-overview.json` | `docker-cluster-overview` | Observability | One row per Docker host |
| `docker-container-overview.json` | `docker-container-overview` | Observability | Per-container drill-down |
| `docker-host-overview.json` | `docker-host-overview` | Observability | Aggregate resource usage for one host |
| `zigbee2mqtt-overview.json` | `zigbee2mqtt-overview` | zigbee2mqtt | Fleet summary stats, a per-device table with availability, last-seen age, link quality and message sparklines, and a table of devices with failed sends, radio failures or retries in the selected range |
| `zigbee2mqtt-coordinator.json` | `zigbee2mqtt-coordinator` | zigbee2mqtt | Coordinator and adapter health: version, network status, MQTT throughput, queue and retries. A **Z-Stack adapter** row adds data confirms by status and their failure ratio, send queue depth, route indications, source route relays and route discoveries |
| `zigbee2mqtt-device.json` | `zigbee2mqtt-device` | zigbee2mqtt | Per-device drill-down, where `device` is the IEEE address: availability, link quality, messages with sends split by success and failure, and the device's data confirms and retries |
| `batteries.json` | `1cd4cd88-fa62-4059-9848-f6f6fdbe0ef9` | Home Assistant | Replaceable batteries: device count, how many are below 20%, low-battery warnings, offline battery sensors, the lowest level, and the ten lowest batteries. A regular expression on `entity` leaves out rechargeable devices (phones, tablets, the robot vacuums) |
| `synology-nas-details.json` | `i55CRAlMk` | Synology | [Grafana.com dashboard 14284](https://grafana.com/grafana/dashboards/14284): system, disks, SMART, RAID, network and resources for one NAS, from the `integrations/snmp` job |
| `synology-nas-overview.json` | `ZDXCZYrMk` | Synology | [Grafana.com dashboard 14364](https://grafana.com/grafana/dashboards/14364): one row of status per NAS |
| `central-heating.json` | `eeasfye26sge8c` | Home Assistant | Two tabs. **Heating**: house thermostat, hot water and boiler status, with boiler runtime and radiator, boiler and outside temperatures. **Rooms**: one row per area, each with a time series of that area's temperature entities |
| `cars.json` | `cars` | Home Assistant | A table with one row per car: registration styled as a number plate, tax due date and MOT expiry date, from the days-until sensors in Prometheus. See [_Cars dashboard_](#cars-dashboard) |
| `presence.json` | `presence` | Home Assistant | State timelines of who is home and what is occupied: **House State** (`input_select.house_state`), **House** (House Occupancy and its raw group), **People** (Tom's and Rachana's person entities and phone trackers), **Areas** (each area's occupancy group), then a collapsed row per area with the presence entities Home Assistant assigns to it, and a **No area** row for the rest. See [_Presence dashboard_](#presence-dashboard) |

Select a single entity's series with `entity`, and aggregate `friendly_name` away with
`max by (__name__, entity)`. The exporter puts `friendly_name` in the labels, so a rename starts
a new series, and a stat or gauge panel shows the old and new series side by side until the old
one leaves the time range.

The Synology dashboards were imported from grafana.com with `${DS_PROMETHEUS}` set to
`grafanacloud-prom` and the `NASDevices` constant, the number of NAS devices expected, set to
`1`. Grafana.com dashboards 22265 and 22266 are Chinese translations of the same two
dashboards, with the same queries. From the import on, the files here are the source of truth.

The zigbee2mqtt dashboards are tagged `zigbee2mqtt-integration` and link to each other. The
overview's device table links to `/d/zigbee2mqtt-device?var-device=<ieee_address>` by IEEE
address, not friendly name, so the link survives a device rename.

### Workflow

`central-heating.json` is a schema v2 dashboard, because tabs need v2, so it follows
[_Workflow for a v2 dashboard_](#workflow-for-a-v2-dashboard). The other dashboards are v1 and
follow these steps:

1. Diff the local file against Grafana, and fetch the live version first if they differ. Fetch with `jq .` and not `jq -S`, to keep the original key order and small diffs:

   ```bash
   diff <(jq -S . observability/dashboards/SLUG.json) <(gcx api /api/dashboards/uid/UID | jq -S .)
   gcx api /api/dashboards/uid/UID | jq . > observability/dashboards/SLUG.json
   ```

2. Edit `observability/dashboards/SLUG.json`.
3. Upload it. The stored file has `dashboard` and `meta` keys, and the upload endpoint wants `dashboard`, `folderUid` and `overwrite`. Pass `folderUid` from `meta`, because without it Grafana moves the dashboard to **General**:

   ```bash
   jq '{dashboard: .dashboard, folderUid: .meta.folderUid, overwrite: true}' observability/dashboards/SLUG.json \
     | gcx api /api/dashboards/db -d @-
   ```

4. Snapshot the changed panels, as described in [_Verify a dashboard visually_](#verify-a-dashboard-visually).
5. Commit.

### Workflow for a v2 dashboard

A v2 dashboard goes through the Kubernetes-style API, not `/api/dashboards/db`, which can't
express tabs. The stored file is the resource with only `apiVersion`, `kind`, `metadata.name`,
the `grafana.app/folder` annotation and `spec`. Strip the rest of `metadata`, because it holds
the stack namespace and server bookkeeping. Keep the folder annotation, because without it
Grafana moves the dashboard to **General**.

1. Look up the stack namespace. `gcx resources get` returns v0alpha1 whatever version you ask for, so use it only for the namespace:

   ```bash
   NS=$(gcx resources get dashboards/UID -o json | jq -r .metadata.namespace)
   ```

2. Diff the local file against Grafana, and fetch the live version first if they differ:

   ```bash
   gcx api /apis/dashboard.grafana.app/v2/namespaces/$NS/dashboards/UID \
     | jq '{apiVersion, kind, metadata: {name: .metadata.name,
         annotations: {"grafana.app/folder": .metadata.annotations["grafana.app/folder"]}}, spec}' \
     > /tmp/live.json
   diff <(jq -S . observability/dashboards/SLUG.json) <(jq -S . /tmp/live.json)
   ```

3. Edit `observability/dashboards/SLUG.json`.
4. Upload it with `PUT`:

   ```bash
   gcx api /apis/dashboard.grafana.app/v2/namespaces/$NS/dashboards/UID -X PUT \
     -d @observability/dashboards/SLUG.json
   ```

5. Snapshot the changed panels, as described in [_Verify a dashboard visually_](#verify-a-dashboard-visually). `--panel` finds a panel on any tab.
6. Commit.

### Verify a dashboard visually

Valid JSON can still render wrong, so render the dashboard after every upload and read the PNG.
`gcx dashboards snapshot` uses the Grafana Image Renderer:

```bash
gcx dashboards snapshot UID --since 24h --output-dir .
gcx dashboards snapshot UID --panel PANEL_ID --var area=toms_office \
  --since 24h --width 1100 --height 500 --output-dir .
```

- **A single-panel snapshot is the real check.** Pass `--panel` and a `--var` override, because a repeating panel renders empty at the dashboard level.
- **Each call overwrites `<uid>-panel-<id>.png`,** so rename the file between renders when you compare two.
- **Don't commit or share a full-dashboard snapshot.** It renders the datasource picker, which shows the stack slug, and the slug contains the street name. A single-panel snapshot does not show the picker.

### Cars dashboard

`cars` reads the metrics that Alloy scrapes from Home Assistant, like every other dashboard, so
Grafana Cloud never connects to Home Assistant. Don't add a datasource that queries Home
Assistant's API: it needs a long-lived token held outside the house and an exception in the
[_Remote access_](access-home-assistant.md#remote-access) country rule.

- **The dates come from the days-until sensors.** Home Assistant exports only numeric states to Prometheus, so the DVLA date sensors never arrive. Each query adds a car's `days_until_tax_due` or `days_until_mot_expires` value, described in [vehicles.md](vehicles.md#reminders), to the start of the current UTC day, and Grafana formats the result with the unit `time:D MMM YYYY`. Between midnight and 01:00 in British Summer Time the UTC day is still the day before, so the dates read one day early for that hour.
- **The registration comes from the `entity` label.** `label_replace` takes it from the entity ID and wraps it in the HTML of a yellow rear plate with a UK band, with a space before the last three characters, and the cell type is **Markdown + HTML**. The CSS upper-cases it, because PromQL can't. That split is right for current, prefix and dateless plates but not for pre-1983 suffix plates such as `ABC 123D`.
- **The table lists the cars at render time,** so the file holds no registration numbers and a car appears when its days-until sensors do.
- **The two queries are joined on the registration** with an outer join, so a car with no MOT sensor keeps its row, and a value mapping shows `No MOT yet`.
- **The make is not shown.** It is text, so it is not in Prometheus.
- **A render shows the registration numbers,** so don't commit or share a snapshot of this dashboard.

The move from an Infinity datasource is recorded in
[_2026-12-07: Cars dashboard stopped pulling from Home Assistant_](history.md#2026-12-07-cars-dashboard-stopped-pulling-from-home-assistant).

### Presence dashboard

`presence` reads the `homeassistant_binary_sensor_state`, `homeassistant_person_state` and
`homeassistant_device_tracker_state` series, where `1` is occupied or home, and the
`homeassistant_input_select_state` series. Each panel matches
entities by regular expression at render time, so a new area or sensor appears without an edit.

- **Each state timeline needs a threshold step at `1`.** With **Merge equal consecutive values** on, the panel merges and colours by threshold bucket, not by value mapping, so with only the base step every row draws as one grey block. The value mappings supply only the text.
- **House State needs the [`ha-prometheus`](https://github.com/tomwilkie/ha-prometheus) custom integration,** installed from HACS in place of the built-in Prometheus integration. The built-in one exports no `input_select` states. The fork exports one series per option, labelled `state`, with `1` for the selected option. The panel keeps the series equal to `1`, then the **Series to rows** and **Organize fields** transformations turn them into one text field, so the panel draws one row coloured by option. The [_Prometheus integration replaced by ha-prometheus_](history.md#2026-12-21-prometheus-integration-replaced-by-ha-prometheus) entry in history.md has the install and the rollback.
- **Each query takes `max_over_time` over `$__interval`,** so a motion pulse shorter than the step still shows.
- **The rows are named from the `entity` label,** with the domain stripped, and `friendly_name` is aggregated away, so a rename doesn't split a row.
- **The person entities match `person\..*`,** which keeps their IDs, and the surnames in them, out of the committed JSON.
- **Areas come from Home Assistant's registries, not entity IDs.** The exporter's `homeassistant_entity_info` series carries each entity's `area`, and `homeassistant_area_info` maps the area to its `area_name`. An entity goes into the area Home Assistant assigns it to, whatever its ID.
- **The `area` variable lists the areas with a presence entity in the time range,** through `query_result`, with the area ID as its value and the area name as its text. A collapsed row with `repeat: area` is cloned once per area and titled `${area:text}`.
- **An area row holds the area's occupancy groups, motion sensors, presence sensors and TV playing helpers.** It leaves out the Everything Presence zone entities, which the overall occupancy covers, and the house groups. A row is named from the entity ID, with the domain and any area prefix stripped.
- **No area holds the presence entities with no area.** Assign one in Home Assistant to move an entity into its area's row.
- **The Areas panel picks the `binary_sensor.<area>_occupancy` groups** by ID, leaving out the sensor-level `everything_presence` and `bed_sensor` occupancy entities, and names each by its registry area. A group with no area keeps its row, named from its entity ID.
- **Each join looks back an hour with `last_over_time`.** The info series drop out for a step now and then, and at that step an instant `unless` let every entity through to No area.

### How the Rooms tab derives the area

The **Rooms** tab of `central-heating` groups by the area-first `entity` ID prefix from
[naming-conventions.md](naming-conventions.md). It predates the use of the exporter's
`homeassistant_entity_info` area label, which the [_Presence dashboard_](#presence-dashboard)
joins on instead.

- **A custom `area` variable lists `Display : <slug-regex>` pairs.** One repeating row (`repeat: {mode: "variable", value: "area"}`) clones panel 12 per area. To add a room, add one entry to the variable.
- **The `area` and `prometheus_datasource` variables belong to the Rooms tab**, in the tab's `spec.variables` rather than the dashboard's, so the Heating tab shows no variable bar.
- **The value is a regular expression fragment.** Hallway is `(hallway|front_door)`, and full slugs avoid the `master_bedroom` and `master_bathroom` prefix collision.
- **Interpolate with `${area:raw}`.** Grafana escapes a multi-value variable inside `=~`, which breaks the Hallway alternation.
- **A grey band shows the minimum-to-maximum range.** Two extra queries (`Min` and `Max`) and a `Max` field override of `custom.fillBelowTo: "Min"` draw it. Per-line `fillOpacity` is 0, because stacked line fills otherwise hide the band.
- **Only rooms appear.** Entities match by prefix at render time, which keeps the Server Rack entity, whose ID contains the street address, out of the committed JSON.

The queries exclude the following series:

| Excluded from | Series | Reason |
|---|---|---|
| Lines and band | `target_temperature` | A setpoint, not a reading |
| Lines and band | `boiler_monitor_temperature_[0-9]` | Boiler pipe probes |
| Lines and band | `device_temperature`, `internal_temperature`, `battery_temperature`, `door_temperature` | A device's self-heat, which reads far above room temperature and compresses the axis |
| Band only | `outside` | The aircon outdoor probe, a real reading that distorts the room range |

The Norman shutter-motor temperatures stay in, because they track room temperature and give
per-window coverage. Radiators and towel heaters stay in the band, so radiator-only rooms get
one.

## Grafana alerting

Alert and recording rules are Grafana-managed and provisioned through
`/api/v1/provisioning/alert-rules`. Rules with a JSON file in `observability/alerts/` are
file-managed, and this section records the intent of the rest. Reference datasources by the
generic UIDs `grafanacloud-logs` and `grafanacloud-prom`, not by the datasource names, which
embed the stack slug. `X-Disable-Provenance` keeps a provisioned rule editable in the UI:

```bash
gcx alert rules list
gcx api /api/v1/provisioning/alert-rules
gcx api /api/v1/provisioning/alert-rules -X POST -H "X-Disable-Provenance: true" -d @rule.json
```

A log-derived alert is a recording rule, then a metric, then an alert: the recording rule runs a
LogQL metric query and writes the result to Prometheus, and the alert thresholds the metric.
`zigbee2mqtt_errors:rate15m` is an example.

Alerts reach a person through the `email receiver` contact point, which the default
notification policy routes to. The following rules keep delivery working:

- **Don't route to `grafana-default-email`.** Grafana ships it with the placeholder address `<example@email.com>`, so an alert sent there reaches nobody. It has an empty `uid`, so it cannot be updated in place: to change delivery, create a contact point and repoint the policy.
- **Change contact points and policies through the provisioning API** (`/api/v1/provisioning/contact-points` and `/api/v1/provisioning/policies`). Writing the whole Alertmanager config to `/api/alertmanager/grafana/config/api/v1/alerts` through `gcx` returns `404 data source not found`.
- **Test a contact point in the Grafana UI** (**Contact points**, **Test**). The legacy test endpoint returns `410`, and the replacement under `/apis/notifications.alerting.grafana.app/` rejects every request body tried.

The incident that found the placeholder is in [_Alerts never delivered_](history.md#2026-06-25-alerts-never-delivered).

### Exporter down

`observability/alerts/exporter-down.json` defines one rule in folder `Observability`, group
`exporters`, with a one-minute interval and `for: 5m`. The default notification policy routes it
to email. It produces one alert instance per `job` and fires when the value is less than 1:

```promql
min by (job) (up)
or label_replace(vector(0), "job", "integrations/alloy", "", "")
or label_replace(vector(0), "job", "integrations/unpoller", "", "")
# … one line per expected job
```

- **`up == 0` alone is not enough.** A target that was never discovered has no `up` series. Each `label_replace(vector(0), …)` line supplies a `0` for an expected job, and `or` keeps it only when the job has no real series.
- **`min`, not `sum`,** so one failing target in a multi-target job still fires.
- **To add an exporter, add its line** and send the JSON again. The expected jobs are `alloy`, `docker`, `homeassistant`, `node_exporter`, `zigbee2mqtt`, `unpoller` and `snmp`.
- **If Alloy stops, every instance fires together.** That is intended.
- **`noDataState` is `Alerting`.** The fallbacks mean the query always returns data, so no data means the datasource is broken.
- **Late delivery looks like an outage.** If Alloy's pushes to Grafana Cloud stall for longer than five minutes, the series go stale and the fallbacks report the jobs as missing. Alloy sends the samples when the link recovers, so the history afterwards shows no gap. The jobs that only the HAOS host reports fire together, and the jobs that the NAS also reports stay quiet. The usual cause is the uplink, as in [_Backup upload delayed metrics_](history.md#2026-12-07-backup-upload-delayed-metrics).

To test the absence path, evaluate the expression with a made-up job, which must return `0`:

```sh
gcx metrics query -d grafanacloud-prom \
  'min by (job) (up) or label_replace(vector(0), "job", "integrations/does_not_exist", "", "")'
```

After you edit the file, update the rule:

```sh
gcx api /api/v1/provisioning/alert-rules/exporter-down -X PUT \
  -H "X-Disable-Provenance: true" -d @observability/alerts/exporter-down.json
```

### U5G Max modem reset

`observability/alerts/u5g-modem-reset.json` defines one rule in folder `Unifi`, group `u5g-max`,
with a one-minute interval and `for: 0s`. It fires on any match in the UniFi syslog in the last
10 minutes, so one reset produces one notification that resolves about 10 minutes later:

```logql
sum(count_over_time({job="integrations/unifi"}
  |~ "U5G-Max.*(schedule syserr_worker|Modem disconnect detected)|wf-interface-gre1 .* is down"
  [10m])) or vector(0)
```

The U5G Max's cellular modem (a Sierra Wireless EM9291) hangs and reboots itself and keeps no
crash dump. The rule counts those resets while firmware fixes are tried, from two independent
signatures:

- **The U5G's own log lines.** `schedule syserr_worker` is the kernel seeing the modem reset, and `Modem disconnect detected` is the U5G's modem daemon losing it. Both carry the `U5G-Max-<version>` hostname, so the match survived the 7.5.3 to 8.0.2 upgrade and survives the next unless the messages change.
- **The UDM's failover monitor marking the 5G WAN (`gre1`) down.** It does not depend on the U5G's firmware or logging, and it also catches 5G outages that are not modem resets.

To read the reset history further back than Loki's 30 days, copy the U5G's own logs with
`scripts/unifi-ssh device 192.168.4.34` (see [access-home-assistant.md](access-home-assistant.md#unifi-ssh)):
`/var/log/uiwwand-atd.log*` records every reset as `active AT device removed`, and
`/var/log/uiwwand-signal.log*` records serving-cell changes and signal samples, for about the
last five days.

The investigation into the resets is in
[_U5G Max modem resets_](history.md#2026-10-01-u5g-max-modem-resets) in `history.md`.

### Music Assistant provider signed out

`observability/alerts/music-assistant-login-failed.json` defines one rule in folder
`Home Assistant`, group `music-assistant`, with a one-minute interval and `for: 0s`. It fires
when the Music Assistant add-on logged a `LoginFailed` exception in the last hour:

```logql
sum(count_over_time({job="integrations/docker", service_name="music_assistant"}
  |= "LoginFailed" [1h])) or vector(0)
```

- **It covers every provider, not only Apple Music.** Each provider raises the same `LoginFailed` exception when its sign-in expires, and the fix is the same: sign in to the provider again in Music Assistant settings.
- **The one-hour window suits sparse errors.** An expired provider fails only when Music Assistant loads it or syncs the library, a few times a day, so each burst sends one notification and resolves an hour later. While the sign-in stays expired, the next sync fires it again.

The Apple Music sign-in that motivated the rule expired on 24 October 2026, as recorded in
[issue #21](https://github.com/tomwilkie/home/issues/21).

After you edit the file, update the rule:

```sh
gcx api /api/v1/provisioning/alert-rules/music-assistant-login-failed -X PUT \
  -H "X-Disable-Provenance: true" -d @observability/alerts/music-assistant-login-failed.json
```

### Vehicle tax or MOT due

`observability/alerts/vehicle-tax-mot-due.json` defines one rule in folder `Home Assistant`,
group `vehicles`, with a one-minute interval and `for: 10m`. It produces one alert instance per
sensor and fires when a car's tax or MOT is due in fewer than 30 days:

```promql
min by (entity, friendly_name) (
  min_over_time(homeassistant_sensor_duration_d{entity=~"sensor\\..*days_until_(tax_due|mot_expires)"}[3h])
)
```

- **It takes the lowest value of the last three hours,** so a gap in the series doesn't resolve it. Without the window, a Home Assistant restart or delayed metrics resolved the alert every morning and it fired again 10 minutes later. The cost is that the alert stays firing for up to three hours after a renewal. The incident is in [_Vehicle alert resolved every morning_](history.md#2026-12-08-vehicle-alert-resolved-every-morning).
- **It emails once a day.** The rule's own `notification_settings` send it to `email receiver` with a `repeat_interval` of `24h`, in place of the default policy's four hours. A due date is weeks away, so a daily reminder is enough, and the other alerts keep the default.

- **It reads the days-until template sensors, not the DVLA date sensors.** Home Assistant exports only numeric states to Prometheus, so the dates never arrive. The template sensors are described in [vehicles.md](vehicles.md#reminders).
- **The pattern matches every car,** so adding a car needs no change to the rule, and the file contains no registration numbers.
- **`noDataState` is `OK`,** so removing every car doesn't fire it.

After you edit the file, update the rule:

```sh
gcx api /api/v1/provisioning/alert-rules/vehicle-tax-mot-due -X PUT \
  -H "X-Disable-Provenance: true" -d @observability/alerts/vehicle-tax-mot-due.json
```

### Backup too large

`observability/alerts/backup-size.json` defines one rule in folder `Home Assistant`, group
`backups`, with a one-minute interval and `for: 5m`. It fires when the last successful automatic
backup is larger than 500 MiB:

```promql
max by (entity) (homeassistant_sensor_data_size_mib{entity="sensor.backup_last_successful_automatic_backup_size"})
```

- **The limit protects the uplink.** A large backup fills the uplink while it uploads to Home Assistant Cloud. What makes a backup large, and how to shrink it, is in [recorder.md](recorder.md).
- **It stays firing until a smaller backup succeeds,** because the sensor holds the size of the last successful backup.
- **`noDataState` is `OK`,** so a restart of Home Assistant, when the sensor is briefly unavailable, doesn't fire it.

After you edit the file, update the rule:

```sh
gcx api /api/v1/provisioning/alert-rules/backup-size -X PUT \
  -H "X-Disable-Provenance: true" -d @observability/alerts/backup-size.json
```

### NAS volumes and disks

The `nas-*.json` files in `observability/alerts/` define one rule each in folder `Synology`,
with a one-minute interval. The rules in group `nas-volumes` read the node exporter's filesystem
metrics for `/volume<n>` and produce one alert instance per volume:

| File | Fires when | `for` |
|---|---|---|
| `nas-volume-full-30d.json` | `predict_linear(node_filesystem_avail_bytes[7d], 30 * 86400)` is less than 0 | `1h` |
| `nas-volume-full-2d.json` | `predict_linear(node_filesystem_avail_bytes[6h], 2 * 86400)` is less than 0 | `30m` |
| `nas-volume-low-space.json` | Less than 10% of the volume is free | `15m` |

The rules in group `nas-disks` read the Synology MIBs from the `integrations/snmp` job:

| File | Fires when | `for` |
|---|---|---|
| `nas-disk-unhealthy.json` | A disk's `diskStatus` or `diskHealthStatus` is not 1 (normal) | `5m` |
| `nas-raid-degraded.json` | A storage pool's or volume's `raidStatus` is 11 (degraded) or 12 (crashed) | `5m` |
| `nas-smart-attribute.json` | A `diskSMARTAttrStatus` series has a status other than `OK` | `15m` |
| `nas-ssd-wear.json` | A disk's `diskRemainLife` is less than 20% | `1h` |
| `nas-disk-io-errors.json` | `diskRetry` or `diskIdentifyFail` rose in the last day | `0s` |

- **The two-day rule catches what the 30-day rule smooths out.** A runaway writer barely moves a seven-day trend. A large one-off copy can trip the two-day rule, and the `30m` hold absorbs most of them.
- **The 10% floor covers a volume that is nearly full but flat,** which `predict_linear` never reports.
- **`raidStatus` is matched on 11 and 12 only.** The other values are routine work such as scrubbing, syncing and parity checks.
- **`diskHealthStatus` is DSM's own verdict on the disk,** so no rule picks SMART attributes by hand. The raw attribute values carry no attribute name, and `nas-smart-attribute.json` joins `diskSMARTAttrName` and `diskSMARTInfoDevName` on `diskSMARTInfoIndex` to name the attribute and the device in the alert.
- **No rule reads `diskBadSector`.** The NAS's disks report `-1`, which means unsupported.
- **The `disk` label is derived.** The `diskID` label is the hex encoding of `Disk <n>`, so the queries use `label_replace` to add `disk="Disk <n>"` from its last digit.
- **`noDataState` is `OK`.** If SNMP or the NAS stops, [_Exporter down_](#exporter-down) fires for `integrations/snmp` or `integrations/node_exporter`, and these rules stay quiet.

To create a rule, `POST` its file as shown in [_Grafana alerting_](#grafana-alerting). After you
edit a file, update the rule, with `RULE` as the filename without `.json`:

```sh
gcx api /api/v1/provisioning/alert-rules/RULE -X PUT \
  -H "X-Disable-Provenance: true" -d @observability/alerts/RULE.json
```

### Zigbee coordinator channel access failures

Two file-managed rules in folder `zigbee2mqtt`, group `coordinator`, with a one-minute interval,
catch bursts of `MAC_CHANNEL_ACCESS_FAILURE` from the Zigbee coordinator, described in
[_Channel access failures_](zigbee.md#channel-access-failures):

| File | Type | Definition |
|---|---|---|
| `zigbee-mac-failures-count.json` | Recording rule, writes `zigbee2mqtt_mac_channel_access_failures:count5m` | `sum(count_over_time({job="integrations/docker", service_name="zigbee2mqtt_prometheus"} \|= "MAC_CHANNEL_ACCESS_FAILURE" != "attempt 1/2" [5m])) or vector(0)` |
| `zigbee-mac-failures.json` | Alert, `Zigbee coordinator channel access failures` | The recorded value is greater than 0, `for: 0s`, to the default policy |

- **It counts log lines, not a metric.** `zigbee2mqtt_adapter_retries_total{reason="MAC_CHANNEL_ACCESS_FAILURE"}` rose in only two of the bursts between 28 November and 8 December 2026, while the log count found every one.
- **It leaves out the first of two pings** (`attempt 1/2`). Zigbee2MQTT retries a command up to four times, but it sends a ping once, then tries a second ping, so one busy moment on the channel fails a first ping and harms nothing. A burst still fires the alert, because commands and second pings fail in it too. The measurements are in [_One lost ping fired the channel access alert_](history.md#2026-12-21-one-lost-ping-fired-the-channel-access-alert).
- **It doesn't alert on the coordinator receiving nothing.** With a 60-second scrape, a two-minute silence still leaves messages in any three-minute window of `zigbee2mqtt_adapter_receive_zcl_payload_total`: on 6 December the count fell only to 21.
- **`for: 0s` sends one email per burst.** A burst lasts two to seven minutes, so the alert resolves about five minutes after its last failure.
- **`noDataState` is `OK`.** `or vector(0)` keeps the recorded series at 0, and if Zigbee2MQTT stops, [_Exporter down_](#exporter-down) fires for `integrations/zigbee2mqtt`.
- **The `service_name` label is the add-on's container name.** If the Zigbee2MQTT add-on is replaced by one with another slug, change the selector.

To create the rules, `POST` both files as shown in [_Grafana alerting_](#grafana-alerting). After
you edit a file, update its rule, with `RULE` as the filename without `.json`:

```sh
gcx api /api/v1/provisioning/alert-rules/RULE -X PUT \
  -H "X-Disable-Provenance: true" -d @observability/alerts/RULE.json
```

### IOT DNAT redirect tripwire

The tripwire detects the removal of the UDM's DNS and NTP redirects described in
[_DNAT redirect_](network-security.md#dnat-redirect). Without the redirect, IOT port 53 and port
123 traffic hits the logged BLOCK rules, which otherwise stay at zero.

| Rule (folder `Unifi`) | Type | Definition |
|---|---|---|
| `iot_dnat_tripwire` | Recording rule, writes `iot_dnat_block_hits:count5m` | `sum(count_over_time({log_type="firewall", rule=~"Block IOT (DNS\|NTP) to Internet"} \|~ "DPT=(53\|123) " [5m])) or vector(0)` |
| `IOT DNAT redirect removed` | Alert | `iot_dnat_block_hits:count5m > 0`, `for: 5m`, to the email contact point |

- **The `DPT=(53|123)` line filter is required.** `Block IOT DNS to Internet` also matches DNS over TLS on port 853, which the redirect cannot rewrite, so port 853 hits are not drift.
- **`or vector(0)` keeps the series present at 0,** so the alert always has data.
- **The remediation is in the alert annotation:** run `apply.sh`, as described in [_Persistence_](network-security.md#persistence).
