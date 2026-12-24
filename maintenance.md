# Device maintenance

This document covers three schemes. The scheduled restart sweep restarts devices that degrade with
uptime, driven by labels on devices rather than a hardcoded entity list. The
[integration watchdogs](#integration-watchdogs) are its reactive counterpart: they reload a
config entry that has wedged. [App updates](#app-updates) installs new versions of third-party
apps after a three-day cooldown. It also covers why the [Dyson fan](#dyson-fan) has a fixed host,
and the manual cleanup of [UniFi ghost trackers](#unifi-ghost-trackers).

## Scheduled restarts

ESPHome voice assistants develop choppy, delayed audio after long uptimes: the response is
computed quickly, but playback stutters, arrives late, or the device stays in `responding` with
no audio. The cause is
[ESP32 heap fragmentation](https://hubble.com/community/guides/esp32-memory-fragmentation-why-your-device-crashes-after-running-for-days/),
where free heap remains but no contiguous block is large enough for an audio buffer. Upstream
reports include [Voice PE stuck in `responding`](https://github.com/esphome/home-assistant-voice-pe/issues/382)
and [20-second delays before playback](https://github.com/esphome/home-assistant-voice-pe/issues/257).

A periodic reboot treats the symptom and hides a diagnosable fault. The cadences are judgement
calls, not measurements, as [_Known gaps_](#known-gaps) explains.

### How it works

`automation.scheduled_device_restarts` (Maintenance category) fires at 04:30 and presses the
restart button on every device labelled for that day's cadence. To add a device to the schedule,
apply one of the following labels to the device, not to an entity. The automation needs no edit:

| Label | `label_id` | Fires |
|---|---|---|
| `restart-daily` | `restart_daily` | Every day |
| `restart-weekly` | `restart_weekly` | Mondays |
| `restart-monthly` | `restart_monthly` | The first Monday of the month |

- **Target:** for each labelled device, the automation selects the button whose `device_class` is `restart`. Every ESPHome reboot button carries that class, and `factory_reset_mmwave_sensor`, `reboot_mmwave_sensor`, `apply_update` and `sync_time` carry none, so the automation cannot select them.
- **Guard:** the automation skips a device if any entity on it is in use: a `media_player` that is `playing`, a `vacuum` that is `cleaning` or a `fan` that is `on`. The guard entity lives on the same device as the restart button, so there is no per-device configuration. A skipped device waits for its next scheduled night.
- **Stagger:** presses are 20 seconds apart, so the fleet does not drop off WiFi at once.

Don't use `target: {label_id: …}`. A device label passed to a `button.press` target expands to
every button on that device, which on an Everything Presence Lite includes
`factory_reset_mmwave_sensor`. The automation iterates devices in a template and selects the
button instead.

### Assignment

| Cadence | Devices | Rationale |
|---|---|---|
| Daily | The Voice Assistants, Hallway - Doorbell, and the Living Room and Tom's Office Arylic LP10s | The reported audio fault. The doorbell must not be wedged. |
| Weekly | Kitchen - Boiler Monitor | The weakest WiFi link in the fleet (−76 dBm) |
| Monthly | Master Bedroom - Clock and the Everything Presence Lites | No known fault. The presence sensors drive occupancy and lighting, so churn is worth minimising. |

### Timing

Other Maintenance automations box the 04:30 slot in on both sides. Check the following before
you move it:

| Time | Automation | Interaction |
|---|---|---|
| 02:00 | `automation.update_apps` | Installs due [app updates](#app-updates), well before the 04:00 restart that would interrupt one |
| 04:00 | `automation.restart_home_assistant_at_4am_every_day` | Bounces every ESPHome connection. The sweep needs it finished first. It also strands Netatmo, as described in [_Integration watchdogs_](#integration-watchdogs). |
| 04:30 | `automation.scheduled_device_restarts` | Takes about five minutes with every device due |
| 05:00 | `automation.update_zigbee2mqtt_devices` | Installs pending Zigbee firmware one device at a time through `script.update_integration_devices`, which the 05:30 run shares and queues behind. A Hue lamp takes up to an hour, so a long backlog runs past 06:00 and the 04:00 restart ends whatever is left. The script skips a device whose update does not start within 2 minutes, stops before it finishes, or does not finish within 2 hours, and reports it as a persistent notification. |
| 05:30 | `automation.update_esphome_devices` | Flashes firmware with three-minute waits per device, and must not be interrupted |
| 06:00 | `automation.set_assistant_volumes` | Runs after the sweep, so it re-applies any volume that a restart disturbs |

### Related automations

- **`automation.power_cycle_dyson_fan` is separate from this scheme.** It cuts mains power at `switch.master_bedroom_switch_dyson_fan`, a Z-Wave metering plug, and its guards read `fan.master_bedroom_dyson_fan`, which is a different device. No label can express "this plug powers that fan". Why it exists is in [_Dyson fan_](#dyson-fan).
- **Master Bedroom - WiiM Sound has no restart button.** The `wiim` integration exposes only a `media_player`, and the speaker's firmware does not implement the `reboot` command that the `linkplay` integration sends. The only reboot from Home Assistant is the undocumented HTTP command `curl -sk "https://192.168.2.10/httpapi.asp?command=StartRebootTime:1"`, which would need a `rest_command` automation rather than a label.
- **A `linkplay` config entry for the WiiM is parked as ignored.** Zeroconf rediscovers the speaker within seconds, and deleting the ignored entry brings back a duplicate device alongside the `wiim` one.

### Add a device

1. Confirm that the device has exactly one entity with `device_class: restart`. If the following template returns more than one entity, this scheme cannot choose between them:

   ```jinja
   {{ device_entities(device_id('button.your_device_restart'))
      | select('match','button\.')
      | select('is_state_attr','device_class','restart') | list }}
   ```

2. Apply one cadence label to the device: **Settings**, **Devices**, the device, **Add label**, or `ha_set_device(device_id=…, labels=["restart_weekly"])`. `ha_set_device` replaces the label list, so read the existing labels first.
3. Confirm that it appears in the bucket with `{{ label_devices('restart_weekly') }}`.

A Voice PE restart button can ship `disabled_by: integration`. Enable it and reload the config
entry before the entity appears in the state machine.

### Verify

Run these checks after you change labels, the automation or the fleet.

**The buckets resolve to the right buttons.** A label attached to an entity rather than a device
makes `label_devices()` return nothing, and the sweep does nothing, with no error. Compare the
output of the following template with the assignment table, and confirm that no
`factory_reset_mmwave_sensor`, `sync_time` or `apply_update` button appears:

```jinja
{% macro targets(label) %}
{%- set ns = namespace(t=[]) -%}
{%- for d in label_devices(label) -%}
  {%- if device_entities(d) | select('match','media_player\.|vacuum\.|fan\.')
         | select('is_state',['playing','cleaning','on']) | list | count == 0 -%}
    {%- set ns.t = ns.t + (device_entities(d) | select('match','button\.')
         | select('is_state_attr','device_class','restart')
         | reject('is_state','unavailable') | list) -%}
  {%- endif -%}
{%- endfor -%}
{{ ns.t | count }} -> {{ ns.t }}
{% endmacro %}
DAILY:   {{ targets('restart_daily') }}
WEEKLY:  {{ targets('restart_weekly') }}
MONTHLY: {{ targets('restart_monthly') }}
```

**The guard discriminates.** A busy filter can match nothing without any error. The following
template lists everything in the house that matches it, and must be non-empty while the buckets
are full:

```jinja
{{ states | map(attribute='entity_id') | select('match','media_player\.|vacuum\.|fan\.')
   | select('is_state',['playing','cleaning','on']) | list }}
```

**A press reaches the device.** The button's state is a timestamp that updates even when the
underlying call fails. Check an uptime sensor instead, such as `sensor.hallway_doorbell_uptime`,
or watch the device's `media_player` blip `unavailable` in `ha_get_history`.

**The cadence branches gate correctly.** Trigger the automation by hand and read the trace with
`ha_get_automation_traces("automation.scheduled_device_restarts")`. On a day other than Monday,
the weekly and monthly `if` blocks show `result: false`.

### Accepted deviations

`ha_config_set_automation` raises two warnings against this automation. Both are deliberate:

- **Templated `target.entity_id`** (`{{ repeat.item }}`). This is the `repeat.for_each` idiom, and hardcoded literals would defeat a label-driven list. The list comes from the live registry, the template rejects `unavailable` entities, and `continue_on_error: true` contains a failed press.
- **`{{ now().day <= 7 }}` date condition.** A state condition is equality-based and cannot express "day of month at most 7", and Home Assistant has no native day-of-month condition. The step carries an inline `alias` that says so.

The automation uses `label_devices()`, `device_entities()` and `device_id()`, which resolve at
render time and hardcode no IDs. That is the Jinja exception in the
[entity ID rule](CLAUDE.md#entity-ids-not-device-ids).

Deliberate reboots do not trip ESPHome's [`safe_mode`](https://esphome.io/components/safe_mode/),
because its failure counter resets after `boot_is_good_after: 1min`.

### Known gaps

- **No telemetry backs the cadences.** The ESPHome [`debug` component](https://esphome.io/components/debug/) exposes free heap, largest contiguous block and fragmentation, which would show when a device needs a restart. It needs device YAML edits and reflashing. This repo manages the YAML only for the custom devices in [esphome.md](esphome.md), not for the Voice Assistants or the Everything Presence Lites.
- **No symptom-driven restart.** A watchdog on an `assist_satellite` stuck in `responding`, or on a device unavailable for some minutes, would catch a hang the same day. Add one if the schedule does not settle the audio.
- **Upstream might fix the fault.** ESPHome has been [rewriting its audio stack](https://esphome.io/changelog/2026.6.0/). After a major ESPHome release, re-evaluate whether the sweep is still needed.
- **Tom's Office - Elgato Key Light is not covered.** It has no known fault.

## App updates

`automation.update_apps` (Maintenance category) updates third-party apps, three days after each
version first appears. The wait matches the `minimumReleaseAge` that Renovate uses in the repos,
and gives a bad release time to be found and withdrawn. The app's own **Auto update** switch
can't do this: the Supervisor installs a version one day after it first sees it, and that delay
is fixed.

To include an app, do both of the following:

1. Apply the label `auto-update` (`label_id` `auto_update`) to the app's update entity, not to its device.
2. Turn off **Auto update** on the app's page. If it stays on, the Supervisor installs each version after one day.

### How the cooldown works

`sensor.app_update_cooldown`, a trigger-based template sensor in `configuration.yaml`, checks the
labelled apps every 15 minutes. Its `first_seen` attribute records when each app first offered
its latest version, and its state is the number of updates waiting. At 02:00 the automation
installs each version that has been available for three days.

- **The sensor exists because of the 04:00 restart.** A restart resets the `for:` of a state trigger and the `last_changed` of an update entity, so neither can measure three days. Home Assistant restores the attributes of a trigger-based sensor.
- **A newer version restarts the three days,** so an app that releases every day or two waits until its releases pause.
- **Major versions are not installed.** A version is major when the part before its first dot changes. The Supervisor skips versions that an app marks as breaking, but the update entity doesn't expose that mark.
- **Each app is backed up before its update,** as the Supervisor's own auto-update does.
- **One silent notification, `App updates`, lists what needs attention:** a major version to install by hand, or an update that did not finish within 10 minutes. The automation tries a failed update again the next night, and dismisses the notification when nothing is left to report.
- **A security fix waits three days too.** To install one sooner, use **Update** on the app's page.

### Which apps

The following table lists the apps that have a decision recorded. The automation ignores any app
without the label:

| Apps | Updated by | Why |
|---|---|---|
| AdGuard Home, Advanced SSH & Web Terminal, chrony, Cloudflared, HomeConnect2MQTT, Mosquitto broker, Studio Code Server, Tailscale | `automation.update_apps` | An update stops each for about 30 seconds, and what depends on it reconnects. |
| Everything Presence Zone Configurator | `automation.update_apps` | It is only the setup page for the presence sensors, which keep working while it is stopped. |
| Music Assistant | Hand | It releases almost weekly, an update can re-create players, and it plays the nursery heartbeat. |
| Zigbee2MQTT MCP | Hand | It is a young project with one main developer, and it can control the Zigbee network. |
| Zigbee2MQTT (Prometheus), Z-Wave JS UI | Hand | An update takes every Zigbee or Z-Wave device offline, and a bad one keeps them offline. |

### Verify the app updates

Render the following template after you change a label. Every labelled app must have a
`first_seen` record, and its own auto-update must be `False`. Both can take 15 minutes to catch up:

```jinja
{% for e in label_entities('auto_update') %}
{{ e }}: own auto-update {{ state_attr(e, 'auto_update') }}, {{ state_attr('sensor.app_update_cooldown', 'first_seen').get(e) }}
{% endfor %}
```

Running the automation by hand is a real run: it installs every update that is due.

`ha_config_set_automation` warns about the templated target, the template condition and the
`wait_template`. All three are deliberate, because the list of apps comes from the label at run
time.

## Integration watchdogs

A watchdog reloads a config entry that has wedged. Watchdogs are reactive, not scheduled, and
they carry no label, because the unit of recovery is an integration, not a device.

Every watchdog follows the following design:

| Decision | Why |
|---|---|
| `time_pattern` every 15 minutes, not a `state` trigger with `for:` | The retry matters as much as the detection. A reload only helps if the cloud API answers that time, and the entities don't change state while stranded, so a one-shot trigger fires once. |
| Every watched entity must be `unavailable` for 15 minutes | The dwell keeps the watchdog quiet during the 04:00 restart. Requiring every entity separates an entry-level failure from one device dropping out. |
| The reload passes `entry_id: "{{ config_entry_id('<entity>') }}"`, not a `target` | Reloading by target is deprecated and stops working in 2027.4. Resolving the entry from an entity keeps the [entity ID rule](CLAUDE.md#entity-ids-not-device-ids). The registry keeps `config_entry_id` on an unavailable restored stub, so the entry resolves when nothing was set up. |
| A failed reload announces with `speak: false` | A diagnostic is recorded, not announced (see [_Which callers speak_](notifications.md#which-callers-speak)). The title is fixed, so repeated failures overwrite one notification. |
| A separate trigger dismisses the notification on recovery, and watches one entity | The entities come back together, so watching them all would queue identical dismiss runs. |
| `mode: queued, max: 10` | The reload branch holds a run open for two minutes while triggers are 15 minutes apart, so nothing stacks, and a recovery that lands mid-reload is not dropped. |

Don't add a watchdog by reflex. `roomba`, `norman_shutters` and `music_assistant` go through
`not ready yet` retries every night and recover without help. Netatmo needs one because it fails
in a way that Home Assistant does not retry.

### Netatmo

After a restart, every Netatmo sensor can come back `unavailable` and stay that way until the
next reload or restart, while the config entry reports `loaded` with no error. The integration
fetches the account topology once at setup, swallows a failure, and never fetches it again, so
only a reload repairs it. The root cause and the outage record are in
[_Netatmo outages_](history.md#netatmo-outages).

`automation.netatmo_watchdog` watches the temperature sensors of the indoor and outdoor modules
and `sensor.toms_office_netatmo_pressure` on the base station. When they are all stranded, it
calls `homeassistant.reload_config_entry`, checks again two minutes later, and writes a
persistent notification if the reload did not bring them back.

- **Every module must be down.** An unreachable module makes its own entities `unavailable`, so watching one sensor would reload the integration for a flat battery.
- **A missing entity counts as not stuck.** The failure leaves entities present and `unavailable`. An entity that has vanished means the watch list is wrong, and a reload loop would not fix that.
- **The reload targets `sensor.toms_office_netatmo_pressure`,** because only the base station exposes pressure.

While Netatmo is down, the watchdog costs about four reloads and 13 API calls an hour, against
the limit of 150 an hour for an entry linked through Home Assistant Cloud.

To verify the templates, render them against the live instance. Both take the same `watched`
prelude:

```bash
W="{% set watched = ['sensor.toms_office_netatmo_pressure','sensor.kitchen_netatmo_temperature','sensor.master_bedroom_netatmo_temperature','sensor.nursery_netatmo_temperature','sensor.garage_netatmo_temperature'] %}"

render() {
  curl -s -X POST -H "Authorization: Bearer $HASS_TOKEN" -H "Content-Type: application/json" \
    -d "$(python3 -c 'import json,sys; print(json.dumps({"template": sys.argv[1]}))' "$1")" \
    "$HASS_SERVER/api/template"; echo
}

# "stuck": expect False while Netatmo is healthy
render "$W{% set ns = namespace(stuck = true) %}{% for e in watched %}{% if states[e] is none or states(e) not in ['unavailable','unknown'] or (now() - states[e].last_changed).total_seconds() < 900 %}{% set ns.stuck = false %}{% endif %}{% endfor %}{{ ns.stuck }}"

# "every watched sensor is back": expect True while Netatmo is healthy
render "$W{{ (watched | reject('is_state', ['unavailable','unknown']) | list | count) == (watched | count) }}"
```

To exercise the positive path without an outage, swap `watched` for entities that are already
long `unavailable` and confirm that `stuck` renders `True`. A template that renders `False`
whatever happens looks the same as a working watchdog.

`automation.trigger` is a safe smoke test. A manual trigger carries no `trigger.id`, so both
`choose` branches evaluate `false` and nothing is reloaded. Confirm in the trace that `action/0`
resolved `choice: null`.

The following gaps remain:

- **The fix belongs upstream.** The setup needs to raise `ConfigEntryNotReady` when the topology fetch fails, so that Home Assistant retries. After each core upgrade, check whether the watchdog still earns its place.
- **If the nightly restart moves, measure again.** The failure rides on one API call landing at 04:00.

## Dyson fan

The `dyson_local` entry for Master Bedroom - Dyson Fan stores a fixed host, `192.168.2.19`,
backed by a DHCP reservation in UniFi. Keep both. Without a host, the integration finds the fan
only through its mDNS announcement, which has to cross from the IOT VLAN through the gateway's
mDNS reflector. After some restarts the announcement never arrived, and the fan stayed
`unavailable` for up to a day with the entry still `loaded`, so nothing retried. The record is
in [_Dyson fan stranded after restarts_](history.md#2026-11-09-dyson-fan-stranded-after-restarts).

- **With a host, a failed connect is retried.** Setup raises `ConfigEntryNotReady`, so Home Assistant retries with backoff. In discovery mode the library forgets the fan before it connects, and a failure is never retried.
- **The entry has no reconfigure step.** To change the host, delete the device's entry, reload the `MyDyson` account entry, and enter the host in the discovery form that it opens. The fan's credential comes from the account, so you never type it. The entity IDs, names, area and exposure settings come back with the same serial.
- **If the fan moves VLAN or address, update the reservation and the entry together.**

### Power cycle

The fan runs its own MQTT broker, which has a connection limit, and its firmware keeps dead
connections open. Every 04:00 restart of Home Assistant leaves one behind, so after about a week
the pool is full, every connection is refused, and only a loss of power clears it. The
[`libdyson-wg/ha-dyson` README](https://github.com/libdyson-wg/ha-dyson/) describes the bug for
the TP07, TP09, HP07 and HP09. This fan is a Purifier Big+Quiet (type 664), which the README
does not list, but it failed the same way before the automation existed. Reports from other
owners are in [ha-dyson #263](https://github.com/libdyson-wg/ha-dyson/issues/263) and
[ha-dyson #310](https://github.com/libdyson-wg/ha-dyson/issues/310).

`automation.power_cycle_dyson_fan` cuts the power for 10 seconds on two paths:

| Path | When | Guard |
|---|---|---|
| Nightly | 00:00 | Skips only a fan that is `on`. It runs when the fan is `unavailable`, because that is when the pool is full. |
| Watchdog | Every 15 minutes | The fan has been `unavailable` for 15 minutes, and the plug has been `on` for an hour. |

- **The plug's one-hour `on` is the rate limit.** Each cycle turns the plug back on, so the watchdog cycles at most once an hour. The same condition skips a plug that is `off` or `unavailable`, which a power cycle cannot fix. A restart re-stamps the plug's `last_changed`, so the first watchdog cycle after a restart comes an hour later, and the integration's own setup retries go first.
- **A cycle that does not help is recorded, not announced.** If the fan is still `unavailable` 10 minutes after a watchdog cycle, the automation calls `script.annouce` with `speak: false` and the title `Dyson fan`, so repeated failures overwrite one notification. When the fan returns, a third trigger dismisses it.
- **The automation keeps 100 traces.** The 15-minute poll would otherwise push the midnight run out of the default five within an hour.
- **To smoke-test it, run it by hand.** A manual run carries no trigger ID, so no branch runs and the plug is not touched. Confirm in the trace that the run finished without a `choose` branch.

## UniFi ghost trackers

The UniFi integration accumulates throwaway `device_tracker.unifi_default_<mac>` entities. Every
few days a phantom client appears on a camera PoE port (seen on `Garage Switch` port 5 and
`Basement Switch` port 3), on the Cameras VLAN, with no OUI and no hostname. It lives for
about four minutes and never returns. Home Assistant creates a tracker that sits at `not_home`,
then turns `unavailable` when the controller ages the client out.

- **`ignore_local_mac` does not stop them.** The filter applies only to wireless clients, and UniFi reports the ghosts as wired. About half of them use globally administered vendor MACs, so no MAC filter would catch them.
- **Don't sweep on the `unifi_default_` prefix alone.** Real network clients with no area carry it too.
- **Delete a tracker only if it matches the ghost signature or has aged out.** The signature is a UniFi client that is wired, named `Unknown`, offline, and lived less than 600 seconds between `first_seen` and `last_seen`. A tracker whose MAC returns `client not found` from the controller has aged out and is also safe to delete.

The first cleanup is in [_UniFi tracker cleanup_](history.md#2026-08-22-unifi-tracker-cleanup).
