# Wake routines

This document covers how the morning is scheduled: one wake-time helper, the automations that
read and write it, Kiran's nursery sleep routine, the evening hot water for Kiran's bath, and a
separate path for mornings when a flight forces a much earlier shower.

## The wake time

`input_datetime.wake_up_time` holds the time to get up tomorrow. The following automations read
or write it:

| Automation | Direction | Behaviour |
|---|---|---|
| `automation.reset_wake_up_time` | Writes | At 17:00 daily, sets `wake_up_time` from `input_datetime.weekday_wakeup_time` (07:00) on Sunday to Thursday evenings, or `input_datetime.weekend_wakeup_time` (07:30) on Friday and Saturday evenings. A manual override therefore lasts one morning. |
| `automation.synchronise_alarm_time` | Both | Mirrors `wake_up_time` and `time.master_bedroom_clock_alarm_time`, the ESPHome bedside clock. Setting either sets the other, and context guards on both branches stop a loop. |
| `automation.morning_hot_water` | Reads | Calls `script.boost_hot_water` at `wake_up_time` minus 60 minutes. |
| `automation.master_bedroom_sunrise` | Reads | Fades the master bedroom lamps up over the 15 minutes before `wake_up_time`, as described in [_Master bedroom sunrise_](#master-bedroom-sunrise). |
| `automation.wake_up_routine` | Reads | At `wake_up_time`: runs the air purifier for one hour, opens the shutters, and from Monday to Thursday starts every Roomba in an unoccupied area. |

`wake_up_time` is the whole morning, not an alarm. Moving it moves the bedside alarm, opens the
shutters and starts the vacuums, which is why the early-flight routine does not touch it.

## Master bedroom sunrise

`automation.master_bedroom_sunrise` takes `light.master_bedroom_lamp_toms` and
`light.master_bedroom_lamp_rachanas` from 10% in deep orange to 70% at 4340 K, and reaches that
level at `wake_up_time`. The lamps stay there until `automation.wake_up_routine` turns them
off, two hours after the wake time or at 10:00, whichever is earlier.

- **It sends one step every 30 seconds, not one long transition.** Zigbee2MQTT reports the target brightness as soon as a transition starts, so a lamp that stalls partway looks the same as one that finished. Steps also let the fade resume after a restart.
- **It starts at 10%, in orange.** A start of 1% at 2000 K looked dim and white. 2000 K is the lamps' warmest colour temperature, so the first five minutes use `xy` colour, from (0.6, 0.38) to the `xy` of 2000 K. The rest use colour temperature.
- **It stops at 70%,** because 100% looked too bright at the end of a 60-second trial run.
- **Brightness and colour temperature follow curves.** Brightness is `10 + 60 * progress ^ 1.7`, and colour temperature rises as the 1.3 power of progress through the last 10 minutes, because the eye notices a small change more in a dim room.
- **`timer.master_bedroom_sunrise` holds the progress.** Its **Restore** option is on, so after a restart the automation reads the time left and carries on from the right step.
- **Each step puts the lamps under manual control in adaptive lighting.** A restart clears manual control, and adaptive lighting would otherwise pull the lamps to its own level.
- **It starts only when both lamps are off.** Turning both lamps off during the sunrise cancels it. A brightness set by hand lasts only until the next step.
- **A wake time set less than 15 minutes ahead gets no sunrise,** because the start has already passed.
- **Turn the lamps off before you clear manual control, and wait for them to report `off`.** Adaptive lighting adapts a lamp that is still on, which turns it back on.

The **Run Wake Up Routine Now** button on the Settings dashboard starts the sunrise from that
moment, along with the rest of the routine.

## Hot water boost

The hot water heats only during a boost. `climate.basement_boiler_receiver_water`, the
hot-water channel of the boiler receiver described in
[_Boiler receiver_](heating.md#boiler-receiver), stays `off` the rest of the time, and reads
`heat` while a boost runs. Every caller boosts through `script.boost_hot_water`, which takes a
`minutes` field:

| `minutes` | Effect |
|---|---|
| 1 to 360 | Boosts for that many minutes, after which the channel returns to `off` by itself |
| 0 | Cancels a running boost within about five seconds |

The script publishes one message to `zigbee2mqtt/Basement - Boiler Receiver/set`:

```json
{"system_mode_water": "emergency_heating", "temperature_setpoint_hold_duration_water": 60, "temperature_setpoint_hold_water": 1}
```

- **Send the mode, duration and hold in one message.** The receiver ignores them when they arrive one at a time.
- **Cancel with a zero-minute boost, not by setting the mode to `off`.** Setting the mode to `off` changes the reported mode but leaves the boiler running until the boost would have ended.
- **The topic uses the receiver's Zigbee2MQTT friendly name.** If you rename the device, update the topic in the script.
- **`mqtt.publish` succeeds whether or not the receiver hears it,** so callers check the receiver is reachable before they boost, as described in [_Catch-up triggers_](#catch-up-triggers).

`script.toggle_hot_water_boost`, behind the Hot Water card on the home dashboard, cancels a
running boost or starts a 60-minute one.

## Morning hot water

`automation.morning_hot_water` boosts for the 60 minutes before `wake_up_time`, which covers
the morning showers when there are guests in the house. The boost length is the time left until `wake_up_time`, so a late catch-up still
ends on time. Saturdays get the same boost as every other day, because the evening boost
reheats the tank for the bath, as described in [_Evening hot water_](#evening-hot-water).

It boosts only while `input_select.house_state` is Day, Night or Guest, as the evening boost
does, so an empty house is not heated. On the cleaner's day,
[`automation.prepare_house_for_the_cleaner`](notifications.md#automationprepare_house_for_the_cleaner)
boosts the hot water in an Away house instead.

### Catch-up triggers

The boost is a one-shot command at one instant, so anything that swallows that instant loses the
boost: a Home Assistant restart, or the receiver being off the Zigbee mesh.

Every trigger is gated on the same window (`wake - 60 min <= now < wake`), so a late recovery
cannot boost for a shower that has already happened:

| Trigger | ID | Covers |
|---|---|---|
| `time` at `wake_up_time` minus 60 minutes | `scheduled` | The normal path |
| `state` on `wake_up_time` | `wake_changed` | A late override into a window that has already started |
| `state` on `climate.basement_boiler_receiver_water` from `unavailable` | `receiver_recovered` | The receiver was unreachable at the scheduled instant and has come back |
| `homeassistant` start | `ha_start` | A restart inside the window |

One guard makes the retries safe: **`climate.basement_boiler_receiver_water` must be `off`.**
It reads `heat` during a boost, so a catch-up cannot boost twice, and `unavailable` while the
receiver is unreachable, so the automation skips rather than sends a command nobody hears, and
`receiver_recovered` retries.

`automation.trigger` with `skip_condition: false` is a dry run only outside the boost window.
Inside the window, with the hot water `off`, the conditions pass and a real boost starts.
Check `wake_up_time` first, because a manual override moves the window.

## Evening hot water

`automation.evening_hot_water` boosts the hot water from 18:30 to 19:15 every evening, ending
when Kiran's 19:15 bath starts so the tank has not cooled. It copies the morning boost's guard
and its `receiver_recovered` and `ha_start` catch-up triggers, as described in
[_Catch-up triggers_](#catch-up-triggers), with the window fixed at 18:30 to 19:15 by a native
`condition: time`. The boost length is the time left until 19:15, so a late catch-up still ends
on time.

It boosts only while `input_select.house_state` is Day, Night or Guest, so an empty house is not
heated for a bath. The condition lists those states rather than negating Away, so an unavailable
house state skips the boost. House state is described in [_House state_](heating.md#house-state).

## Nursery sleep routine

Kiran sleeps in the Nursery from 19:00 to 07:00, and naps during the day. The schedule puts the
room to sleep overnight, and the bed sensor under his mattress puts it to sleep for naps.
`input_boolean.kiran_asleep` is the sleep state, and the following helpers and automations read
or write it:

| Entity | Behaviour |
|---|---|
| `schedule.kiran_sleep` | On from 19:00 to 07:00 every day. |
| `automation.kiran_sleep_schedule` | Sets the boolean, as described in [_What sets the sleep state_](#what-sets-the-sleep-state). |
| `automation.nursery_sleep_routine` | Runs the bedtime branch when the boolean turns on and the wake branch when it turns off, turns the Hue Go off at 21:00, and plays the heartbeat track at night, as described in [_Heartbeat track_](#heartbeat-track). |

The boolean, not the schedule, drives the routine. Both helpers are on the Settings view of the
Settings dashboard, and toggling the boolean by hand still runs the routine, heartbeat included.

### What sets the sleep state

`automation.kiran_sleep_schedule` sets the boolean from four triggers:

| Trigger | Action |
|---|---|
| `schedule.kiran_sleep` turns on at 19:00 | Turns the boolean on |
| `schedule.kiran_sleep` turns off at 07:00 | Turns the boolean off, even if he is still in the cot |
| `binary_sensor.nursery_bed_sensor_occupancy` stays on for a minute (`occupancy.detected`) | Turns the boolean on, but only while the schedule is off |
| The bed sensor stays `off` for 15 minutes | Turns the boolean off, but only while the schedule is off |

- **The 15 minutes debounce a nap's end.** Lifting him out and putting him back within 15 minutes does not wake the room.
- **The one minute filters out movement.** Lifting him out makes the sensor read occupied for a few seconds, which would otherwise put the room back to sleep after somebody turned the boolean off by hand.
- **Overnight, the sensor is ignored.** A night feed longer than 15 minutes would otherwise wake the room at 02:00, and lifting him out before 07:00 would restart the bedtime branch and the heartbeat. Only the 07:00 schedule, or turning the boolean off by hand, ends the night. To put the room back to sleep after that, turn the boolean on by hand.
- **A false trigger puts an empty room to sleep.** The sensor sometimes reports occupied with nobody in the cot, and it can then latch for hours, so the room stays in sleep mode until it clears. The household accepted this rather than lose sensor-driven naps.

The bed sensor is a Tuya TS0601 strap under the mattress. Its occupancy state tracks the cot
well, but its "illuminance" entity, `sensor.nursery_bed_sensor_illuminance`, is not a weight
reading: it is a raw pressure value that peaks when occupancy turns on and otherwise reads about
the same whether the cot is full or empty, so don't threshold it. The measurements are in
[_2026-11-13: naps driven by the bed sensor_](history.md#2026-11-13-naps-driven-by-the-bed-sensor).

### Bedtime and wake branches

The bedtime branch does the following, in order:

1. Turns off `input_boolean.nursery_homepod_mini_ma_player_notifications`, so house announcements don't play in the Nursery while he sleeps.
2. Turns off `automation.nursery_lights`, so motion cannot switch the lamps on.
3. Turns on `switch.nursery_adaptive_lighting_sleep_mode`, then turns on `light.nursery_hue_go`, which adaptive lighting intercepts and sets to its sleep brightness and colour.
4. Turns off `light.nursery_rocket_lamp`.

The wake branch turns sleep mode off and turns `automation.nursery_lights` back on. Between
05:00 and 09:00 it turns both lamps on for the morning, and the blueprint's `daylight` trigger
turns them off at sunrise plus one hour. At any other time it is the end of a nap, and it turns
both lamps off. Last, it turns the Nursery notifications toggle back on and stops the heartbeat
track.

At 21:00 the routine turns `light.nursery_hue_go` off, so the sleep-level night light lasts only
the first two hours of the night.

- **The rocket lamp is not in the Nursery adaptive lighting instance.** It is an on/off plug, and sleep mode would switch it on.

### Heartbeat track

`automation.nursery_sleep_routine` plays `library://track/129` ("Baby Sleep Heartbeat") on
`media_player.nursery_homepod_mini_ma_player` at volume 0.39 with `repeat: one`. The monthly
[`heartbeat-volume` skill](.claude/skills/heartbeat-volume/SKILL.md) lowers the volume by 10% each
time. The following rules decide when the track plays:

- **It starts when the boolean turns on between 18:00 and 07:00,** whether the schedule, the bed sensor or a person turned it on. Outside those hours it is a nap, and naps get no heartbeat. The window opens an hour before the schedule, to cover an early bedtime.
- **It also starts when `schedule.kiran_sleep` turns on, if the boolean was already on** and the track is not playing. Without this, a late nap that runs into the night would get no heartbeat, because the boolean never changes. The boolean must have been on for a minute, so that a normal 19:00 bedtime doesn't start the track twice.
- **It stops whenever the boolean turns off,** which also stops anything else playing on the HomePod at the end of a nap.

The following rules cover the player:

- **Set the volume after `music_assistant.play_media`, on the Music Assistant proxy entity.** Music Assistant applies its own stored player volume about a second into playback, so a `media_player.volume_set` before the play call, or on the native `apple_tv` entity, is overwritten with no error. The step sits after the play call with a three-second delay.
- **Don't announce through the HomePod's native `apple_tv` entity.** A replace-mode announcement takes the HomePod's AirPlay output away from Music Assistant, which keeps reporting `playing` into a silent room. Only a fresh `music_assistant.play_media` rebuilds the session. The notification players group therefore uses the proxy, as described in [_Choose the entity that supports announce_](notifications.md#choose-the-entity-that-supports-announce).

## Early flight hot water

`automation.early_flight_hot_water` turns the hot water on an hour before an early,
flight-driven shower, and does nothing else. The alarm, the shutters and the vacuums stay on
their schedule, because on a 04:00 start the rest of the routine is unwanted.

### Flight events

`calendar.tom_wilkie_s_personal_calendar` receives flight events that Gmail creates from booking
confirmations:

```text
summary:  "Flight to Stockholm (BA 770)"
start:    2026-08-17T07:05:00+01:00
location: "London LHR"
```

The `location` is the departure airport, which separates a flight that leaves home from one that
returns. A flight event typed by hand needs a London airport code in its `location`.
`calendar.tom_grafana_com` returns events with blank summaries, so only the personal calendar
works.

### Triggers

| ID | Trigger | Purpose |
|---|---|---|
| `schedule` | `calendar` event start with offset `-12:00:00` | Fires 12 hours before every event on the calendar. The filter narrows it to early flights, and the branch writes the boost time to `input_datetime.flight_hot_water_time`. |
| `boost` | `time` at `input_datetime.flight_hot_water_time` | Calls `script.boost_hot_water` for 60 minutes |
| `catchup` | `homeassistant` start | Runs the boost if `flight_hot_water_time` fell in the previous 20 minutes, which covers a boost time inside the 04:00 restart |

The automation writes the boost time to a helper rather than boosting from the calendar trigger
for two reasons. A calendar `offset` is a static string and cannot follow the configurable lead
time. A `delay` or `wait_for_trigger` left running overnight does not survive the 04:00 restart.
The helper holds a date and a time, so it fires once and a stale value cannot fire again.

### Filter

No native condition reads `trigger.calendar_event`, so the filter is one template condition. It
requires all of the following:

- `flight` in the summary, case-insensitive
- A `location` that matches `LHR|LGW|STN|LTN|LCY`
- A timed event, not an all-day one (`':' in start`)
- A shower time earlier than the normal wake time
- A computed boost time in the future

A second template condition makes the earliest flight win: the branch writes the helper only
when the stored boost time has passed or the new boost time is earlier. The `schedule` trigger
fires 12 hours before each event, so on a day with two flights the later flight's run comes
last and would otherwise overwrite the earlier boost with a later one.

Use the result of `regex_search` as the boolean it is. In Home Assistant the filter returns
`True` or `False`, never a match object, so `regex_search(...) is not none` is always true and
the airport check disappears. That is how an onward flight from Paris CDG replaced a 06:15
Heathrow departure's boost, as recorded in
[_2026-10-12: onward flight overwrote the early boost_](history.md#2026-10-12-onward-flight-overwrote-the-early-boost).

The automation acts only when the flight forces a shower earlier than the normal wake time, so
that an afternoon departure does not schedule a midday boost:

```text
shower_time = departure - input_number.flight_lead_time
normal_wake = weekend_wakeup_time if the flight day is Saturday or Sunday, else weekday_wakeup_time
boost_time  = shower_time - 1 hour
act only if shower_time < normal_wake
```

A 07:05 departure gives a 04:05 shower and a 03:05 boost. A 16:00 departure gives a 13:00
shower, which the normal routine covers.

The condition reads the source helpers, not `wake_up_time`. `wake_up_time` is rewritten at 17:00,
and a trigger 12 hours before departure can land either side of that.

### Lead time

`input_number.flight_lead_time`, in hours with a default of 3.0, is the time from shower to
departure: 2 hours 30 minutes to reach Heathrow and 30 minutes to shower and dress. Tune it per
trip on the Settings dashboard rather than in the automation.

### Notification

The `schedule` branch calls `script.annouce` with `speak: false`, which leaves a persistent
notification the evening before ("Flight to Stockholm (BA 770) departs 07:05. Hot water on at
03:05, shower from 04:05.") and says nothing over the speakers. The title carries the event
summary, because `script.annouce` slugifies the title into the `notification_id`, and a fixed
title would let a second flight on the same day replace the first flight's notification.

`automation.morning_hot_water` still boosts at its usual time on a flight morning. That is
deliberate, because the house is still occupied.
