# ESPHome devices

This document covers the custom ESPHome devices whose configs live in `esphome/`: where each
config lives, how secrets and encryption work, how to build and flash a device, and the rules
behind each config.

## Devices

The following table lists the custom devices:

| Device | Folder | Source | Hardware |
|---|---|---|---|
| Master Bedroom - Clock | `esphome/clock` | Submodule of [tomwilkie/clock](https://github.com/tomwilkie/clock) | M5Stack Dial (ESP32-S3) |
| Hallway - Doorbell | `esphome/doorbell` | Submodule of [tomwilkie/doorbell](https://github.com/tomwilkie/doorbell) | Seeed XIAO ESP32S3 and a MAX98357 amplifier in a Reolink chime case |
| Kitchen - Boiler Monitor | `esphome/boiler-monitor` | This repo | ESP32 dev board, TCS34725 colour sensor and two DS18B20 probes |
| Basement - Alarm Panel | `esphome/alarm-panel` | This repo | Konnected Alarm Panel Pro v1.9 (ESP32) on Ethernet, wired to the house alarm's sensors and siren |

The Voice Assistants and the Everything Presence Lites also run ESPHome, but on vendor firmware.
Each has an on-device update entity, and `automation.update_esphome_devices` installs their
updates at 05:30, as described in [_Timing_](maintenance.md#timing). That automation does not
reach the custom devices, which have no update entity. Their logs reach Loki through Home Assistant's log
subscription rather than syslog, as described in
[_ESPHome device logs_](observability.md#esphome-device-logs).

## Layout

- **The clock and the doorbell are git submodules tracking `main`.** Their repos are public, so each stands alone. To change one, commit and push inside the submodule first, then commit the new submodule commit in this repo. Renovate opens a pull request here when either repo's `main` moves past the recorded commit.
- **Clone with `git clone --recurse-submodules`,** or run `git submodule update --init` in an existing clone. Without it the two folders are empty.
- **The clock's face lives in its own `face.yaml`.** `clock.yaml` includes it for the device, and `preview.yaml` includes the same file for a host build in an SDL window. Edit the face only in `face.yaml`, so the preview always draws what the clock draws.
- **The boiler monitor and the alarm panel live directly in this repo,** because neither has a project of its own.
- **Each folder has its own `debug.yaml`, `debug-wifi.yaml` and `debug-ethernet.yaml`, and the copies must stay identical.** Every config includes `debug.yaml` as the `core` package. It supplies the diagnostic entities that the restart sweep and health checks read (uptime, internal temperature, free memory, online status, reboot reason, version and the reboot button), and it sends the device log to Loki, as described in [_ESPHome device logs_](observability.md#esphome-device-logs). Copy any change to every device folder.
- **`debug.yaml` includes one of the two network files,** chosen by the `network` substitution, which defaults to `wifi`. `debug-wifi.yaml` supplies the Wi-Fi signal, IP address, SSID and MAC address. `debug-ethernet.yaml` supplies the IP address, DNS address, MAC address, link speed and duplex mode. A wired device sets `network: ethernet` in its own substitutions, because the Wi-Fi sensors don't compile without the `wifi` component.

## Secrets

- **Credentials live in a git-ignored `secrets.yaml` in each folder.** ESPHome reads `!secret` from the folder of the config being built. The repos are public, so a key or password must never appear in a config.
- **The key names differ per device:** `api_encryption_key` on the clock, `home_assistant_api_key` on the doorbell, `boiler_api_encryption_key` on the boiler monitor and `alarm_api_encryption_key` on the alarm panel. Each Wi-Fi device's file also holds `wifi_ssid` and `wifi_password`.
- **The alarm panel's file also holds the alarm codes,** as `alarm_code_1` and `alarm_code_2`. Quote each code, so that YAML keeps a leading zero. `automation.disarm_house_alarm_for_the_cleaner` holds a copy of one code, so update it when the codes change, as described in [_House alarm_](notifications.md#house-alarm).
- **The files exist only on the machine that flashes the devices,** so keep a copy elsewhere. A lost API key means a new key, a reflash and re-authentication in Home Assistant.
- **A git worktree has no `secrets.yaml`,** because git does not copy ignored files into a new worktree. To build or flash from a worktree, copy the file from the main checkout into the same folder of the worktree, for example `cp "$(git worktree list | head -1 | cut -d' ' -f1)/esphome/doorbell/secrets.yaml" esphome/doorbell/`. A placeholder file is enough for a compile, as in CI, but not for a flash.

## Encryption

- **The API is encrypted with a key per device.** Home Assistant's ESPHome config entry holds the same key. To change a key, set it in `secrets.yaml` and flash, then answer the re-authentication prompt under **Settings**, **Devices & services**. The prompt is a config flow with a `noise_psk` field, so `POST /api/config/config_entries/flow/FLOW_ID` with `{"noise_psk": "..."}` answers it without the UI. Find `FLOW_ID` with `hass-cli raw ws config_entries/flow/progress`.
- **OTA uploads are encrypted and need no password.** The `ota:` block carries a bare `encryption:`, which inherits the API key.
- **To move a device to encrypted OTA, flash it twice.** The uploader refuses to send firmware in plaintext to a device that doesn't offer encryption, and firmware built without an API key, such as a build from the Konnected app, doesn't offer it. The first flash adds `encryption: allow_plaintext_upload: true`, and keeps `password:` if the running firmware has one. The second removes both. Leaving `allow_plaintext_upload` in place lets anyone on the network strip the encryption offer and downgrade an upload.
- **Don't add `web_server`.** Its `/update` endpoint accepts firmware in plaintext, which bypasses OTA encryption, and nothing uses its pages.

## Build and flash

Install ESPHome and the formatter with Homebrew:

```sh
brew install esphome yamlfmt
```

To flash a device over Wi-Fi, run the following from its folder:

```sh
esphome run DEVICE.yaml --device ADDRESS --no-logs
```

Replace `DEVICE` with the folder name and `ADDRESS` with the device's address from its
`sensor.*_ip_address` entity. Without `--device`, ESPHome finds the device by mDNS through the
gateway's reflector.

- **Nothing in Home Assistant builds or flashes these devices.** The ESPHome Device Builder add-on is not installed, because its copies of the configs went stale and installing one would have broken the device, as recorded in [_Configs moved out of the ESPHome dashboard_](history.md#2026-11-01-configs-moved-out-of-the-esphome-dashboard). Don't reinstall it to flash these devices.
- **To check a change to the clock face before flashing, run the preview.** `esphome run preview.yaml` in `esphome/clock` opens the face in a window, and the clock's readme gives the commands that save screenshots instead. It needs SDL2 (`brew install sdl2`).
- **After a flash, check two entities.** The device's online binary sensor must be `on`, and its version sensor must show the new ESPHome version and config hash.

## Config rules

- **All devices build on esp-idf,** which is ESPHome's default for the ESP32.
- **Format with `yamlfmt .` before committing.** Each folder has a `.yamlfmt` that keeps single blank lines and skips git-ignored files.
- **The clock's display uses `mipi_spi` with model `GC9A01A` and the model's default transform.** The default mirrors the x axis, which is what this panel needs. A `transform:` block with `mirror_x: false` draws the face mirrored left to right.
- **The clock's display runs SPI at `data_rate: 40MHz`.** The `mipi_spi` default of 10 MHz is too slow to redraw the second hand smoothly. Don't raise it to 80 MHz without testing on the device: the display is wired to GPIO5 and GPIO6, which aren't the ESP32-S3's dedicated SPI pins.
- **The clock's second hand is an LVGL `line` widget, not a meter indicator.** Meter indicators round their angle to whole degrees, which makes a second hand lurch. It sits after the meter and before the centre cap and the alarm circle, which draw on top of it.
- **Every device config must define a time source,** because the `syslog` component in `debug.yaml` needs one for its timestamps. `debug.yaml` cannot define it: ESPHome rejects a second SNTP block with a different ID, and the clock already has one. Use `sntp` with chrony at `192.168.0.12` as the server. ESPHome's SNTP component ignores the NTP server that DHCP offers, so the address is in the config.
- **The clock uses ESPHome's default light Wi-Fi power save.** `power_save_mode: none` raised its chip temperature from about 45 °C to about 58 °C, so it stays off unless the API disconnects in [#7](https://github.com/tomwilkie/home/issues/7) return, as recorded in [_Clock API disconnects_](history.md#2026-11-01-clock-api-disconnects).
- **The alarm panel sets `network: ethernet`,** which selects the Ethernet diagnostics in `debug.yaml`.
- **The alarm panel's Ethernet chip is `RTL8201`, with Konnected's `phy_registers` fix.** Konnected's v1.8 and v1.9 boards use that chip, and the fix is for boards of batch 2406. Earlier boards use `LAN8720`. With the wrong chip or without the fix the panel may not come up on the network, and recovery is a flash over USB.
- **The alarm panel's config is the only copy.** The Konnected app built the original firmware and keeps no YAML, so the config was rebuilt from the device's own config dump and Konnected's packages in [`konnected-io/konnected-esphome`](https://github.com/konnected-io/konnected-esphome). Don't reinstall firmware from the Konnected app, which would replace this build.
- **Each alarm zone is an ESPHome sub-device in its own area,** declared under `esphome:` `devices:` and assigned with `device_id` on the zone's binary sensor. Home Assistant then creates one device per sensor in the sensor's room, linked to the panel, with an area-first entity ID such as `binary_sensor.kitchen_alarm_motion_sensor_motion`. As one device, every zone sat in Basement under the panel's name.
- **A sub-device's `relation` is `via`,** because each sensor is its own hardware wired to the panel. The other value, `child`, marks a sub-device as part of its parent. ESPHome requires one of the two.
- **The `areas:` names must match Home Assistant's area names exactly.** Home Assistant creates an area for a name it doesn't know.
- **A sub-device's name in the config has no area prefix** (`Alarm Motion Sensor`). The `{Area} - {Device}` name is set on the device in Home Assistant, as for the other custom devices, which keeps the area out of the generated entity ID.
- **Moving an entity to another sub-device changes its unique ID,** so Home Assistant creates a new entity and removes the old one. Update the occupancy groups afterwards, as described in [_After you rename an entity_](naming-conventions.md#after-you-rename-an-entity).
- **The alarm panel's zones keep Konnected's pin map and defaults:** `INPUT_PULLUP`, not inverted, and a 200 ms `delayed_on_off` debounce. The following table lists what is wired to each terminal:

  | Terminal | Pin | Device in Home Assistant | Entity |
  |---|---|---|---|
  | Zone 1 | GPIO4 | Kitchen - Alarm Motion Sensor | `binary_sensor.kitchen_alarm_motion_sensor_motion` |
  | Zone 2 | GPIO2 | Living Room - Alarm Motion Sensor (Dining Room) | `binary_sensor.living_room_alarm_motion_sensor_dining_room_motion` |
  | Zone 3 | GPIO15 | Living Room - Alarm Motion Sensor | `binary_sensor.living_room_alarm_motion_sensor_motion` |
  | Zone 4 | GPIO13 | Garage - Alarm Motion Sensor | `binary_sensor.garage_alarm_motion_sensor_motion` |
  | Zone 5 | GPIO18 | Front Door - Alarm Door Sensor | `binary_sensor.front_door_alarm_door_sensor_door` |
  | Alarm 1 | GPIO12 | Basement - Alarm Panel | `switch.basement_alarm_panel_outside_siren` |

- **Every zone is a delayed sensor of the `House Alarm` panel** (`alarm_control_panel.basement_alarm_panel_house_alarm`). Arming allows 30 seconds to leave (`arming_away_time`), a tripped zone gives 30 seconds to disarm before the siren sounds (`pending_time`), and the siren stops after five minutes (`trigger_time`), when the panel returns to armed. The Front Door needs the exit delay: without it, leaving the house after arming starts the countdown to the siren. The alarm's notifications and its scheduled disarm are in [_House alarm_](notifications.md#house-alarm).
- **Boiler On needs blue above 50 and red below 30.** The burner raises the blue channel from about 44 to about 67 and leaves red near 24, while daylight from the cupboard door raises red and saturates the clear channel. Don't add `delayed_on` or `delayed_off`: the short burner cycles are real and worth seeing.

## CI

Each repo runs a workflow on push and on pull requests with the following two jobs:

- **`format`** runs `yamlfmt -lint`.
- **`build`** compiles the config with `esphome/build-action`, which uses the most recent ESPHome release at run time, and placeholder secrets.

In this repo, `.github/workflows/esphome.yml` runs both jobs for the boiler monitor and for the
alarm panel, and runs only when `esphome/boiler-monitor/`, `esphome/alarm-panel/` or the workflow
changes. To add a device that lives in this repo, add its folder to both `paths` lists and to both
`matrix.device` lists, and add placeholders for its secrets. The folder and its config must share
a name.

## Known gaps

- **No ESPHome version is pinned.** CI tests the most recent release only when something is pushed, so a release that breaks a config shows up at the next push or flash.
- **The clock and doorbell repos have no Renovate,** so the action versions in their workflows stay as pinned until edited by hand.
