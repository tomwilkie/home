# Heating

This document covers how Home Assistant controls the central heating: the boiler receiver, the
house thermostat, the relay that drives the receiver, and the automation that picks the target
temperature.

## Boiler receiver

The Hive receiver that switches the boiler (an SLR2d) and the Hive wall thermostat in the hallway
(an SLT3d) are paired to Zigbee2MQTT, not to a Hive hub, so Home Assistant controls the heating
and hot water locally with no Hive cloud:

| Device | Entities | Notes |
|---|---|---|
| `Basement - Boiler Receiver` | `climate.basement_boiler_receiver_heat`, `climate.basement_boiler_receiver_water`, `sensor.basement_boiler_receiver_local_temperature_heat`, and the setpoint hold switches and hold duration numbers for each channel | The heating channel's climate entity is the one the [heating relay](#heating-relay) drives. The hot-water channel is described in [_Hot water boost_](wake-routines.md#hot-water-boost). |
| `Hallway - Thermostat` | `sensor.hallway_thermostat_battery` | The wall unit exposes only its battery. It sends the room temperature to the receiver, which reports it on its heating channel. |

- **The wall thermostat is paired to the receiver, not only to Zigbee2MQTT.** Pair it with **Permit join** set to the receiver, so that it controls the receiver directly. Turning the dial on the wall then changes the receiver's setpoint, as it did under Hive.
- **The receiver keeps a weekly schedule of its own, which the setpoint hold overrides.** Zigbee2MQTT sets the hold whenever the heating channel is put in `heat` mode, and the relay sends `heat` on every call, so the schedule never runs. Don't turn `switch.basement_boiler_receiver_temperature_setpoint_hold_heat` off.
- **`sensor.basement_boiler_receiver_local_temperature_water` is disabled.** The hot-water channel has no sensor behind it and the entity only ever read `unknown`.

The move from the Hive hub is recorded in
[_2026-11-28: Hive moved to Zigbee2MQTT_](history.md#2026-11-28-hive-moved-to-zigbee2mqtt).

## House thermostat

`climate.house_thermostat` is a `generic_thermostat` defined in `configuration.yaml` on the Home
Assistant host. Edit it with `ha_config_set_yaml(yaml_path="climate")`, then call
`generic_thermostat.reload`. No restart is needed.

| Setting | Value | Notes |
|---|---|---|
| `heater` | `switch.heating_relay` | See [_Heating relay_](#heating-relay) |
| `target_sensor` | `sensor.basement_boiler_receiver_local_temperature_heat` | The hallway wall thermostat's reading, as the receiver reports it. The entity sits on the receiver's device in the Basement, but the temperature is the hallway's. |
| `min_temp` / `max_temp` | 15 / 23 | `max_temp` must stay below the relay's "on" setpoint |
| `away_temp` | 15 | Matches the relay's "off" setpoint |
| `cold_tolerance` / `hot_tolerance` | 0.3 / 0.1 | Heats below target − 0.3, stops at target + 0.1 |
| `min_cycle_duration` | 30 minutes | Protects the boiler from short cycles |

`away` is the only preset. The comfort and sleep targets are the `input_number` helpers
`input_number.house_comfort_temperature` and `input_number.house_sleep_temperature` (16 to 23 °C
in 0.5 °C steps), which are on the Settings view of the Settings dashboard, because
`generic_thermostat` reads its preset temperatures from YAML at load and has no service to change
them. The thermostat's `preset_mode` reads `none` in comfort and sleep.

Keep the helpers' minimum above `away_temp`. `generic_thermostat` reports the preset whose
temperature matches the target, so a comfort or sleep target of 15 °C would read as `away`.

## Heating relay

`switch.heating_relay` is a template switch in `configuration.yaml`. It does not switch the
boiler directly. It makes one `climate.set_temperature` call on the receiver's heating channel
(`climate.basement_boiler_receiver_heat`) with `hvac_mode: heat` and the setpoint:

| Relay | Receiver setpoint |
|---|---|
| On | 24 °C |
| Off | 15 °C |

- **"On" sits above `max_temp`.** The receiver runs its own control loop against the wall thermostat, so the "on" setpoint is a ceiling on the room. When it was 21 °C, any target above 21 °C was unreachable and the two thermostats disagreed at 21 °C. If you raise `max_temp`, raise the "on" setpoint and the `state` threshold with it.
- **"On" is also the failsafe.** If Home Assistant dies with the relay on, the receiver keeps heating to the "on" setpoint and no further.
- **The relay reports `unavailable` when the receiver does.** Its `availability` template follows `climate.basement_boiler_receiver_heat`. Without it, an outage read as "off", and the thermostat believed it still had control.
- **Keep the heating channel in `heat` mode, not `auto`.** In `auto` the receiver's own schedule would fight Home Assistant.

## Thermostat automation

`automation.set_thermostat_state` sets the thermostat from `input_select.house_state`:

| House state | Action |
|---|---|
| Away | The `away` preset |
| Day | Target from `input_number.house_comfort_temperature` |
| Guest | Target from `input_number.house_comfort_temperature` |
| Night | Target from `input_number.house_sleep_temperature` |

It does nothing while the thermostat is `off`.

- **It acts on transitions only, so a manual change lasts until the next one.** The triggers are a house state change, Home Assistant starting, and a change to either temperature helper. A helper change acts only when its mode is the active one, so moving the sleep slider during the day does nothing until the house state changes to Night. An hourly re-assert used to undo manual changes within the hour, which is why the automation was once disabled.
- **The heating follows house state, not occupancy.** House state keeps its value through a restart, and its Away rule reads the recorder, so neither the 04:00 restart nor a reload of the template entities changes it. An earlier one-hour away rule read `for: 1h` on occupancy, which a reload resets, and the heating came back on in an empty house (see [_2026-12-22: thermostat follows house state_](history.md#2026-12-22-thermostat-follows-house-state)).
- **The heating drops back only after 24 hours empty.** An afternoon or a day out stays at the comfort or sleep target. A return reaches the heating at the next run of `automation.update_house_state`, within 15 minutes.
- **One automation sets the comfort target in an Away house:** [`automation.prepare_house_for_the_cleaner`](notifications.md#automationprepare_house_for_the_cleaner), which heats the house before the cleaner arrives. The target lasts until the next house state change or the 04:00 restart.
- **`mode: restart`.** Every branch reads current state, so the latest run is the right one.

### House state

`automation.update_house_state` sets `input_select.house_state` every 15 minutes, when
`binary_sensor.house_occupancy` changes and when `schedule.house_comfort_mode` changes:

| House state | When |
|---|---|
| Away | `sensor.house_occupancy_last_24h` is below `0.25` hours, that is, 15 minutes |
| Day | Otherwise, while the schedule is `on` |
| Night | Otherwise, while the schedule is `off` |

Nothing sets Guest. Set it by hand to keep the comfort target overnight.

- **Away reads `sensor.house_occupancy_last_24h`, not a state condition with `for: 24h`.** The 04:00 restart resets `last_changed` and the `for:` timer with it (see [_2026-10-30: house state never reached Away_](history.md#2026-10-30-house-state-never-reached-away)). `sensor.house_occupancy_last_24h` is a `history_stats` helper that counts the hours `binary_sensor.house_occupancy` was `on` over the last 24 hours, and it reads the recorder.
- **Away allows up to 15 minutes of occupancy in the 24 hours,** so that one false detection doesn't end it. `binary_sensor.house_occupancy` has a 10-minute off delay, so even a one-minute false detection from a presence sensor counts as about 11 minutes. The cost is that a real visit of under 15 minutes doesn't end Away either (see [_December 2026: Away threshold raised to 15 minutes_](history.md#december-2026-away-threshold-raised-to-15-minutes)).
- **It does nothing while `sensor.house_occupancy_last_24h` is `unknown` or `unavailable`.** The sensor has no value for a moment after a restart. Without the guard, the Away check fails and an empty house is set to Night, which heats it, until the next run.
- **The robot vacuums are filtered out of the occupancy groups,** because a run would otherwise restart the 24 hours: see [_Rooms with a robot vacuum_](lighting-automation.md#rooms-with-a-robot-vacuum).
- **Use house state for "the house has been empty for a while".** It reads the recorder and has the restart guard, where a condition with `for:` on occupancy is reset by every restart and reload. Its readers are this document's thermostat automation, [_Morning hot water_](wake-routines.md#morning-hot-water), [_Evening hot water_](wake-routines.md#evening-hot-water), [_Security lights_](lighting-automation.md#security-lights) and [the cleaner's automation](notifications.md#automationprepare_house_for_the_cleaner). Automations that ask whether someone is home right now, such as `automation.run_vacuums_when_away` and the 21:00 electric blankets, read `binary_sensor.house_occupancy` instead.
