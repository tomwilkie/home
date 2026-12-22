# Notifications

This document covers the announce scripts, how they choose speakers, what the voice assistants can
control, the automations that notify for the front door, the washing machine, the tumble dryer, the
vacuums and the house alarm, and the automation that prepares the house for the cleaner.

## Announce scripts

### `script.annouce`

`script.annouce` delivers a message to the house. It accepts `title` and `message`, and the
optional `important`, `persistent` and `speak` fields. It takes the following actions:

1. If Tom's office speaker is playing, it lowers the volume for the duration of the announcement.
2. Unless `speak: false`, it speaks the message through ChimeTTS on the selected notification players. Speech runs only between 07:00 and 22:00, unless `important: true`.
3. Unless `persistent: false`, it creates a persistent notification in the Home Assistant UI. The `notification_id` is `title | slugify`, so a later call can dismiss it.

`speak: false` makes the call UI-only. It suppresses the ChimeTTS step and the volume duck and
restore either side of it. The two flags are independent, so `speak: false, persistent: false`
does nothing.

### `script.cancel_announce`

`script.cancel_announce` dismisses a persistent notification that `script.annouce` created. It
accepts a `title` and calls `persistent_notification.dismiss` with the same `title | slugify`
ID. Automations call it on their dismiss trigger rather than calling the service directly.

### `script.broadcast`

`script.broadcast` backs the Broadcast view on the Settings dashboard. It guards against an
empty `input_text.broadcast_message`, calls `script.annouce` with the contents of the box
(`title: Broadcast`, `important: true`, `persistent: false`), then clears the box.

### Which callers speak

Speak for something a person in the house must act on at that moment. Stay silent for something
that only needs a record: the persistent notification is the log.

| Caller | Speaks | Why |
|---|---|---|
| `automation.front_door_notification` | yes | Someone is at the door. |
| `automation.notify_on_moisture_detected` | yes, `important: true` | A water leak must interrupt, day or night. |
| `automation.notify_on_tumble_drier_finished` | yes | A chore prompt for whoever is in. |
| `automation.notify_when_washing_machine_has_finished` | yes | A chore prompt for whoever is in. |
| `script.broadcast` | yes, `important: true` | Speech is the feature. |
| `automation.notify_on_automation_failure` | no | The message carries raw error text, a source path and exception details. The automation is `mode: queued, max: 20`, so one bad deploy could queue twenty of them. |
| `automation.notify_on_app_stopped` | no | Add-ons with `device_class: running` bounce nightly around 03:00, and a daytime blip would announce a container name to the house. |
| `automation.vacuum_bin_full` | no | Low urgency, and several Roombas can report at once. |
| `automation.early_flight_hot_water` | no | It fires the evening before. See [wake-routines.md](wake-routines.md). |
| `automation.netatmo_watchdog` | no | Diagnostics. See [maintenance.md](maintenance.md). |
| `automation.power_cycle_dyson_fan` | no | Diagnostics. See [_Power cycle_](maintenance.md#power-cycle). |
| `automation.update_apps` | no | It runs at 02:00, and an update can wait. See [_App updates_](maintenance.md#app-updates). |

Each silenced call carries an inline `note:` that explains why, so that nobody restores the
speech.

### Wait before notifying that an add-on stopped

`automation.notify_on_app_stopped` waits up to five minutes for the running sensor to come back
before it notifies, and stays silent if it does. An add-on update or restart stops the container
for about 30 seconds, and without the wait every update raised a notification. The automation
runs in `mode: parallel`, because it triggers on every `state_changed` event and a queued run
holding a five-minute wait would block the rest.

### Enable `system_log` events for `automation.notify_on_automation_failure`

`automation.notify_on_automation_failure` triggers on the `system_log_event` event, which
`system_log` does not fire by default. Without the following block in `configuration.yaml` the
automation looks healthy and never runs: its only symptom is a `last_triggered` that does not
advance. `system_log` reads its config at setup, so a change needs a restart.

```yaml
system_log:
  fire_event: true
```

To test the automation, fire a synthetic event and watch `last_triggered` move:

```sh
./scripts/ha-api /api/events/system_log_event -X POST -d '{
  "level":"ERROR","name":"homeassistant.components.automation.some_automation",
  "message":["synthetic"],"source":["x.py",1],"exception":"","timestamp":0,"count":1}'
```

The test passes even while `fire_event` is false, because firing the event by hand bypasses
`system_log`. A passing test shows that the automation is wired correctly, not that real errors
reach it.

The automation matches any logger that contains `automation.` or `script.`, which includes
itself and the script it announces through. Its exclusion list breaks that loop: `script.annouce`
and `automation.notify_on_automation_failure` must stay in it, or an error while announcing
triggers another announcement. The `.automation_script_fail_detector` entry comes from the
original blueprint and matches nothing in this instance. Don't list entity IDs that don't exist,
because Spook raises a repair for each one.

## Voice assistants

The voice assistants are used for announcements only, so no entity is exposed to Assist and
**Expose new entities** is off (**Settings** > **Voice assistants** > **Expose**). Anyone within
earshot can give a voice command, and Home Assistant's defaults expose switches such as the alarm
siren and the ones that stop apps.

- **Announcements don't need exposure.** Playing to `media_player` and `assist_satellite` entities works without it.
- **To control something by voice,** expose that entity only, and leave **Expose new entities** off.

## Notification players

`media_player.notification_players`, a media player group helper, is the list of candidate
speakers. Each member has a toggle named `input_boolean.{player_slug}_notifications`, where the
slug comes from the entity that is in the group: `media_player.living_room_arylic_lp10_ma_player`
pairs with `input_boolean.living_room_arylic_lp10_ma_player_notifications`. The script's
`notification_targets` variable is the group members whose toggle is on, and the script skips
the speech step when there are none. The toggles are on the Broadcast view of the Settings
dashboard.

### Choose the entity that supports announce

For each speaker, put the entity that advertises `MEDIA_ANNOUNCE` in the group. That is usually
the Music Assistant proxy. Fall back to the native integration entity only where no Music
Assistant equivalent exists. To check, test bit `1048576` of `supported_features`.

A native entity without `MEDIA_ANNOUNCE` replaces playback instead of overlaying it. On the
master bedroom HomePod that seized the AirPlay output from Music Assistant's stream and left a
silent room that Home Assistant still reported as `playing`. Announcing through the proxy keeps
the stream and the interruption under one component, so Music Assistant pauses its queue,
announces and resumes.

The group has the following members:

| Member | Why |
|---|---|
| `hallway_doorbell_speaker` and the `*_voice_assistant*` players | Native ESPHome entities, which support announce |
| `nursery_homepod_mini_ma_player` | Music Assistant proxy. The native `apple_tv` entity cannot announce. The [nursery sleep routine](wake-routines.md#bedtime-and-wake-branches) turns its toggle off while `input_boolean.kiran_asleep` is on and back on when he wakes, so announcements don't wake Kiran. |
| `living_room_arylic_lp10_ma_player` | Music Assistant proxy. The native `linkplay` entity cannot announce. |
| `garage_ai_pro_speaker` | Native `unifiprotect` entity with no Music Assistant equivalent, so it stays on the replace path |

### Turn off Music Assistant's pre-announce chime

Music Assistant plays its own chime before an announcement on any of its players, so the room
hears that chime and then the `computerbeep_3.mp3` chime that `script.annouce` passes to
ChimeTTS. Turn off `tts_pre_announce` in the Music Assistant config of every `*_ma_player`
member of the group, including members whose toggle is off.

The setting lives in Music Assistant, not Home Assistant, so a player that Music Assistant
re-creates gets the chime back. Set it with `config_set_player_value` on the
[Music Assistant MCP server](access-home-assistant.md#music-assistant-mcp-server), or in the
Music Assistant web UI under **Settings**, **Players**. Find the player by its ID, which is the
`unique_id` of the Home Assistant proxy entity. Player names follow
[_Music Assistant players_](naming-conventions.md#music-assistant-players), but a re-created
player comes back with its default name.

### Why the speech step is split in two

`announce` is a single flag on a `chime_tts.say` call, and Home Assistant rejects
`announce: true` against a player that lacks the feature. Mixed-capability targets therefore
cannot share one call. `script.annouce` partitions `notification_targets` by the
`supported_features` bit and calls `chime_tts.say` twice:

| Variable | Players | `announce` | Behaviour |
|---|---|---|---|
| `announce_targets` | Those with `MEDIA_ANNOUNCE` | `true` | Overlays, and the player resumes afterwards |
| `replace_targets` | The rest | `false` | Replaces playback |

The split follows capability, not a hardcoded list, so a member swapped for an announce-capable
entity moves to the right branch with no script edit. Both branches carry the same time,
`important` and `speak` guards, and each step has an inline `note:` so that nobody merges them.

### Add or swap a player

To add a player to the group, also create its `input_boolean.{player_slug}_notifications` toggle
(display name `Notifications`, assigned to the player's area, turned on) and add it to the
Notification Players card on the Broadcast view. A member without a toggle is silently mute,
because its toggle lookup resolves to an entity that does not exist. If the player is a Music
Assistant proxy, also [turn off its pre-announce chime](#turn-off-music-assistants-pre-announce-chime).

To swap a member, also delete the outgoing toggle. A toggle whose player has left the group is
not read, but it still looks live in the entity list.

The following template audits both directions. `missing` lists members without a toggle, and
`orphans` lists toggles without a member:

```jinja
{% set m = state_attr('media_player.notification_players','entity_id') %}
missing: {{ m | map('replace','media_player.','input_boolean.')
               | map('regex_replace','$','_notifications')
               | reject('in', states | map(attribute='entity_id') | list) | list }}
orphans: {{ states.input_boolean | map(attribute='entity_id')
            | select('search','_notifications$')
            | reject('in', m | map('replace','media_player.','input_boolean.')
                             | map('regex_replace','$','_notifications') | list) | list }}
```

## Appliance pattern

Each appliance uses an `input_select` state helper to decouple device events from notification.
One automation manages the state transitions, and a second reacts to state changes to deliver or
dismiss the alert. Each branch of a state automation guards on the helper's state, so spurious
triggers are ignored. The state automations run in `restart` mode, so a trigger interrupts any
run in progress.

Each notification automation has the same three triggers, branched by `trigger.id`:

| Trigger ID | Condition | Action |
|---|---|---|
| `create` | The helper moves from its active state to its finished state | Announce through `script.annouce` |
| `dismiss` | The helper leaves its finished state | Dismiss through `script.cancel_announce` |
| `restore` | Home Assistant starts while the helper is in its finished state | Announce through `script.annouce` with `speak: false` |

The `from` guard on the `create` trigger prevents a fire on restart or from an unknown state.

The `restore` trigger exists because Home Assistant keeps persistent notifications in memory, so
a restart discards them while the helper restores as finished. The call is silent because the
house heard the announcement when the cycle finished.

### Don't set `initial` on the appliance helpers

`initial` on an `input_select` disables last-state restore and forces that value on every
restart: `InputSelect.async_added_to_hass` returns before the `RestoreEntity` lookup when an
initial value is present. With `initial: idle`, the nightly 04:00 restart reset any cycle in
flight and its "finished" notification was lost. `initial` is unset on
`input_select.washing_machine_state` and `input_select.tumble_dryer_state`, so they restore
across a restart.

`ha_config_set_helper` cannot clear `initial`, because it merges and preserves fields that are
not passed. Use the WebSocket API, which replaces the record. `name` and `options` are required,
and `icon` is lost unless it is sent again:

```sh
hass-cli raw ws input_select/update --json='{
  "input_select_id": "washing_machine_state",
  "name": "Washing Machine State",
  "icon": "mdi:washing-machine",
  "options": ["idle", "running", "finished"]
}'
```

`input_select.front_door_state` deliberately keeps `initial: Absent`. Its two-minute auto-reset
is a `delay` inside `automation.front_door_state`, which a restart destroys, so restoring
`Someone at the Door` would leave it stuck there.

## Tumble dryer

`input_select.tumble_dryer_state` has the options `idle`, `active` and `finished`.

`automation.tumble_dryer_state` manages the helper from the following triggers:

| Trigger ID | Source | Event | Guard | Transition |
|---|---|---|---|---|
| `start` | `sensor.basement_dryer_bsh_common_status_operationstate` | State becomes `Run` | `idle` | to `active` |
| `finished` | `event.basement_dryer_laundrycare_dryer_event_dryingprocessfinished` | `event_type` attribute becomes `Present` | `active` | to `finished` |
| `finished` | `sensor.basement_dryer_bsh_common_status_operationstate` | State becomes `Finished` | `active` | to `finished` |
| `door_open` | `sensor.basement_dryer_bsh_common_status_doorstate` | `Closed` to `Open` | `finished` | to `idle` |

Two triggers share the `finished` ID, because Home Connect doesn't always deliver the
drying-process-finished event, and without the operation state the helper stays at `active`
until the next load finishes (see
[_2026-11-30: tumble dryer finished event not delivered_](history.md#2026-11-30-tumble-dryer-finished-event-not-delivered)).
Whichever arrives second finds the helper at `finished` and does nothing.

The guards also stop the anti-wrinkle tumble, a second run after the main cycle, from
triggering the notification again.

`automation.notify_on_tumble_drier_finished` announces with the title "Tumble Drier" on `active`
to `finished`, dismisses when the door opens, and restores the notification after a restart.

## Front door

`input_select.front_door_state` has the options `Absent` and `Someone at the Door`.

`automation.front_door_state` manages the helper from the following triggers:

| Trigger ID | Source | Event | Guard | Transition |
|---|---|---|---|---|
| `knocking` | `binary_sensor.front_door_vibration_vibration` | `off` to `on` | `Absent`, and `binary_sensor.front_door_contact_contact` has been `off` for at least one minute | to `Someone at the Door` |
| `doorbell` | `event.front_door_doorbell` (UniFi Protect) | A new ring timestamp, not from `unavailable` and not to `unavailable` or `unknown` | `Absent` | to `Someone at the Door` |
| `door_open` | `binary_sensor.front_door_contact_contact` | State becomes `on` | `Someone at the Door` | to `Absent` |

- **The automation has no webhook trigger.** The `doorbell` trigger covers every press, and a webhook answers anybody who learns its ID, from the internet as well as the LAN. The removal is recorded in [_2026-12-07: Doorbell webhook removed_](history.md#2026-12-07-doorbell-webhook-removed).
- **The `doorbell` trigger is the event entity, not `binary_sensor.front_door_doorbell`.** UniFi Protect deprecated the binary sensor, which stops working in 2027.1.
- **The `doorbell` trigger uses `not_from: unavailable`.** When Protect reconnects, the event entity can come back from `unavailable` with the previous ring's timestamp, which would otherwise read as a new press.
- **The `doorbell` trigger allows `from: unknown`.** The entity comes back as `unknown` after each nightly restart, so the first ring of the day starts from `unknown`.
- **The state resets after two minutes.** After the choose block, if the state is `Someone at the Door`, the automation waits two minutes and sets `Absent`. A door-open trigger during the wait restarts the run and resets at once.

### `automation.front_door_notification`

On `create` (`Absent` to `Someone at the Door`) the automation takes the following actions in
parallel:

- It announces "Someone is at the front door." through `script.annouce`.
- If Tom is in his office (`sensor.toms_iphone_area` is `Tom's Office`), it takes a snapshot from the front door camera and sends a push notification to Tom's iPhone with the image and a "Tell them I'm coming!" action button.

On `dismiss`, which follows the door opening or the two-minute reset, it clears the persistent
notification.

The snapshot is saved to `/media/snapshots/frontdoor.jpg`, and the push notification attaches it
as `image: /media/local/snapshots/frontdoor.jpg`. Don't save it under `/config/www`: Home
Assistant serves that folder at `/local/` without a login, on the public hostname too. The mobile
app fetches a `/media/local/` path with its own sign-in, and through whichever URL it is using,
so the path needs no host or port.

## Washing machine

`input_select.washing_machine_state` has the options `idle`, `running` and `finished`.

`automation.washing_machine_state` manages the helper from the following triggers:

| Trigger ID | Source | Event | Guard | Transition |
|---|---|---|---|---|
| `power_change` | `sensor.basement_washing_machine_smart_switch_power` | Power above 1 W | `idle` | to `running` |
| `power_change` | `sensor.basement_washing_machine_smart_switch_power` | Power at or below 1 W | `running` | Wait 10 minutes, then to `finished` |
| `door_open` | `binary_sensor.basement_washing_machine_door_contact` | State becomes `on` | `running` or `finished` | to `idle` |
| `catchup` | `homeassistant` start | Home Assistant starts | `running`, and power at or below 1 W | Wait 10 minutes, then to `finished` |

In `restart` mode, power fluctuations during the wait restart the clock, so the machine must
hold low power for an uninterrupted 10 minutes.

The `catchup` trigger exists because the wait is a `delay`, which a restart destroys, and at a
flat 0 W the power sensor produces no further state change. Without it, a wash that ends in the
04:00 restart window restores as `running` and stays there. The tumble dryer needs no
equivalent, because its transitions are event-driven with no `delay`.

`automation.notify_when_washing_machine_has_finished` announces with the title "Washing Machine"
on `running` to `finished`, dismisses when the door opens, and restores the notification after a
restart.

## Vacuum bin full

`automation.vacuum_bin_full` announces when a Roomba's dust bin needs emptying. It needs no
state helper, because `bin_full` is already a two-state attribute on the vacuum entity. Both
triggers watch `attribute: bin_full` on `vacuum.basement_roomba`, `vacuum.living_room_roomba`
and `vacuum.toms_office_roomba`:

| Trigger ID | Condition | Action |
|---|---|---|
| `create` | `bin_full` becomes `true` | Announce through `script.annouce` with `speak: false` |
| `dismiss` | `bin_full` becomes `false` | Dismiss through `script.cancel_announce` |

The title is `{{ trigger.to_state.attributes.friendly_name }} Bin Full`. Because the
`notification_id` comes from the title, each vacuum gets its own persistent notification from
one shared automation.

A Roomba with a full bin still accepts a start command. It drives off the dock and returns
within about 30 seconds with `cleaning_time: 0`, so the morning routine appears to run and
nothing is cleaned. This automation and the bin-full styling in
[dashboards.md](dashboards.md#vacuum-bin-full-tiles) surface the cause.

`vacuum.kitchen_vacuum` is a Eufy S1 Pro with no `bin_full` attribute, so the automation and the
dashboard styling leave it out.

## House alarm

These automations act on the House Alarm,
`alarm_control_panel.basement_alarm_panel_house_alarm`. Its zones, exit and entry delays and
siren are set in the panel's ESPHome config, as described in
[_Config rules_](esphome.md#config-rules).

### `automation.notify_on_house_alarm`

Every House Alarm notification comes from this one automation, so that what each state change
sends is in one place. Add any new alarm notification to it as another named trigger, not as a
separate automation. The triggers are the following:

| Trigger ID | Alarm state | Notification |
|---|---|---|
| `armed` | Any `armed_*` state | Normal push: "The house alarm is armed." |
| `disarmed` | `disarmed` | Normal push: "The house alarm is disarmed." |
| `pending` | `pending`, after a zone trips | Critical alert naming the tripped zones, with 30 seconds left to disarm |
| `triggered` | `triggered`, when the siren sounds | Critical alert naming the tripped zones |
| `offline_armed` | `unavailable` for two minutes, from any state except `disarmed` | Critical alert to check the panel's power and network cable |
| `offline_disarmed` | `unavailable` for two minutes, from `disarmed` | Normal push to check the panel's power and network cable |

- **Every notification goes to Tom's and Rachana's iPhones at the same time,** through `notify.mobile_app_catch23` and `notify.mobile_app_rachanas_iphone` in a `parallel` block, each with `continue_on_error`, so that a phone that can't be reached doesn't hold up the other.
- **Every trigger on an alarm state has `not_from: [unavailable, unknown]`.** The panel goes `unavailable` for about a second at each Home Assistant restart and comes back in the state it had, so without the guard both phones would get an "armed" or "disarmed" push every night.
- **The offline triggers wait two minutes,** because a Home Assistant restart or a firmware flash makes the panel `unavailable` for up to about 75 seconds.
- **There are two offline triggers because an `unavailable` panel can't report its state.** Each names the states that the panel can come from, which is what makes the alert critical only when the alarm was set.
- **The offline alerts need Home Assistant and the internet connection.** If Home Assistant stops as well, [_Exporter down_](observability.md#exporter-down) sends an email instead.
- **The critical alerts set `push.interruption-level: critical` and a `sound` with `critical: 1` and `volume: 1.0`.** iOS plays them through Focus and silent mode, at full volume. Each phone must allow it under **Settings** → **Notifications** → **Home Assistant** → **Critical Alerts**. To check a phone, send it a critical push with the same `data`.
- **The `zones` variable lists the panel's zone sensors,** and the alerts name the ones that are `on`. When a zone is added to the panel, add its binary sensor to the list as well.
- **The vacuums don't trip the motion sensors,** so scheduled vacuum runs need no exception while the alarm is armed. The test runs are in [_2026-12-20: House alarm notifications and the vacuum test_](history.md#2026-12-20-house-alarm-notifications-and-the-vacuum-test).

### `automation.prepare_house_for_the_cleaner`

On the cleaner's day, while `input_boolean.cleaner_coming` is on, the automation gets the house
ready in two steps, each with its own trigger:

| Trigger ID | When | Action |
|---|---|---|
| `warm_up` | Before the disarm, only if `input_select.house_state` is Away | Sets `climate.house_thermostat` to `input_number.house_comfort_temperature` and boosts the hot water for 60 minutes |
| `disarm` | Before the cleaner arrives, unless the alarm is already disarmed | Disarms the House Alarm |

- **Turn `input_boolean.cleaner_coming` off when the cleaner isn't coming.** The toggle is on the Settings view of the Settings dashboard, and it skips both steps. It stays as you set it, so turn it back on for the next visit.
- **The day and times are in the automation's triggers, and only there.** This repo is public, and with the rules that follow they would tell a reader when the house is empty and disarmed.
- **The warm-up sets the thermostat, not the house state.** `automation.update_house_state` would set the house state back to Away within 15 minutes. If nobody comes, the thermostat returns to away at the 04:00 restart, as described in [_Thermostat automation_](heating.md#thermostat-automation).
- **The warm-up skips a house that is not Away,** because the heating and [_Morning hot water_](wake-routines.md#morning-hot-water) already run there.
- **The alarm code is in the automation's action, in Home Assistant only.** The panel requires a code to disarm. Don't copy the code into this repo, and when the codes in the panel's `secrets.yaml` change, update the automation too.
- **The automation sends no notification of its own.** The `disarmed` push from `automation.notify_on_house_alarm` confirms the disarm, so no push shortly after the scheduled time means the alarm is still armed.
- **Nothing re-arms the alarm after the cleaner leaves.** Arm it from the Home Assistant app or the Alarm tile on the Home dashboard.
