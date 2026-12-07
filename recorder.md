# Recorder and backup size

Home Assistant uploads an automatic backup to Home Assistant Cloud every morning, and the
recorder database is most of that backup. This document covers what goes into a backup, the
rules that keep it small, and how to find and remove what makes it grow.

## Keep the backup under 500 MiB

The upload uses the home's uplink, and a large backup fills it for as long as the upload runs.
While it does, Alloy's pushes to Grafana Cloud time out, so metrics arrive late, logs are
dropped, and the [_Exporter down_](observability.md#exporter-down) alert fires for exporters
that are healthy. The [_Backup too large_](observability.md#backup-too-large) alert fires when
an automatic backup passes 500 MiB. The incident that set the limit is in
[_Backup upload delayed metrics_](history.md#2026-12-07-backup-upload-delayed-metrics).

## What a backup contains

The automatic backup holds the Home Assistant config folder, each app's data, and the `ssl`
folder. The following rules keep each part small:

- **The recorder database is the largest part.** It lives in the config folder as `home-assistant_v2.db`, and [_Recorder exclusions_](#recorder-exclusions) and [_Long-term statistics_](#long-term-statistics) keep it down.
- **An app must run a prebuilt image.** The Supervisor builds an app that has no `image:` in its config, and it saves a locally built image into every backup, because it cannot pull that image on restore. The apps in [tomwilkie/home-assistant-addons](https://github.com/tomwilkie/home-assistant-addons) publish images from CI for that reason. To check an app, run `ha apps info SLUG --raw-json` and read `build`, which must be `false`.
- **The Everything Presence Zone Configurator is still built locally.** It comes from the vendor's repository, and [issue 443](https://github.com/EverythingSmartHome/everything-presence-addons/issues/443) asks for a prebuilt image.
- **Don't leave copies of data in the config folder.** Everything under `/homeassistant` is in every backup. Old integration media and dated copies of the `zigbee2mqtt` folder made up about a third of the backup before they were deleted.

## Recorder exclusions

The `recorder:` block in `configuration.yaml` on the host excludes sensors that change state
often and whose history nobody reads:

```yaml
recorder:
  exclude:
    entity_globs:
      # Presence sensors' target tracking
      - sensor.*_everything_presence_lite_target_*
      # Diagnostics: CPU, memory, uptime, signal and WAN latency
      - sensor.*_cpu_utilization*
      - sensor.*_memory_utilization*
      - sensor.*_cpu_percent
      - sensor.*_memory_percent
      - sensor.*_free_memory
      - sensor.*_uptime*
      - sensor.*_wan_latency
      - sensor.*_wifi_signal_db
      - sensor.*_signal_strength
      - sensor.*_linkquality
      - sensor.*_rssi
      # TfL sensors, whose attributes are large and change on every update
      - sensor.london_tfl_*
      # Bermuda's global device counts
      - sensor.bermuda_global_*
    entities:
      - sensor.weaver
      # Bermuda BLE distance to each phone
      - sensor.rachanas_iphone_distance
      - sensor.toms_iphone_ble_distance
```

- **An excluded entity still works.** Its state updates as before, so automations, dashboards and the Zone Configurator's live view are unaffected. It loses its history graph, its logbook entries and its long-term statistics.
- **Grafana is unaffected.** The Prometheus export reads live states, not the recorder, so the excluded diagnostics are still in Grafana Cloud.
- **Prefer a glob to a list of entities.** A glob covers a device that is added later, and it keeps entity IDs that contain the street address out of this document.
- **A change needs a restart.** Home Assistant reads the block at startup. Run `ha core check` on the host first.
- **Retention is the default 10 days.** The block sets no `purge_keep_days`.

The following stay recorded on purpose:

- **The adaptive lighting switches.** Their attributes are the next largest cost, but their on and off history is how a lighting fault is traced, as described in [lighting-automation.md](lighting-automation.md).
- **The phones' device trackers and Bermuda area and floor sensors.** Their history shows where presence detection went wrong.
- **Room readings,** such as the radiator valves, the AirGradient and the boiler monitor, which are worth graphing in Home Assistant.

### Find the chattiest entities

To rank entities by the rows they hold, query the database on the host. Open it read-only, so
that the query cannot block the recorder:

```sh
ssh root@homeassistant.local 'sqlite3 "file:/homeassistant/home-assistant_v2.db?mode=ro"' <<'EOF'
select m.entity_id, count(*) c from states s join states_meta m using(metadata_id)
  group by 1 order by c desc limit 30;
EOF
```

Attributes are stored once per distinct value, so an entity with few rows can still be large.
The following query ranks entities by the bytes of attributes they hold:

```sql
select m.entity_id, round(sum(length(a.shared_attrs))/1048576.0, 1) mb
  from (select distinct metadata_id, attributes_id from states) s
  join states_meta m using(metadata_id) join state_attributes a using(attributes_id)
  group by 1 order by 2 desc limit 15;
```

To see how the database divides between state history and statistics, group the `dbstat` table
by table name.

### Exclude an entity

1. Add the entity or a glob to the `recorder:` block in `/homeassistant/configuration.yaml`, and update the copy in this document.
2. Run `ha core check`, then restart Home Assistant.
3. Purge the rows that are already stored. `recorder.purge_entities` takes the same globs:

   ```sh
   ./scripts/ha-api /api/services/recorder/purge_entities -X POST \
     -d '{"keep_days": 0, "entity_globs": ["sensor.*_uptime*"]}'
   ```

4. Wait for the row count to stop falling, then repack. Without a repack the file keeps its size, because SQLite reuses the freed pages instead of returning them:

   ```sh
   ./scripts/ha-api /api/services/recorder/purge -X POST -d '{"repack": true}'
   ```

Purge after the restart, not before it. Until the restart, the entity keeps recording.

## Long-term statistics

Home Assistant keeps hourly long-term statistics for ever and has no setting to limit them.
[Discussion 3902](https://github.com/orgs/home-assistant/discussions/3902) asks for one. Two
manual steps keep them down:

- **Trim statistics older than 13 months.** Nothing does this on a schedule, so repeat it when the statistics have grown. It removes the data that the Energy dashboard and multi-year graphs compare against.
- **Clear the statistics of an excluded entity.** An exclusion stops new statistics but keeps the old ones.

To trim, delete in small batches on the host, so that each batch holds the write lock for well
under a second and the recorder is not blocked, then repack as in
[_Exclude an entity_](#exclude-an-entity):

```sh
DB=/homeassistant/home-assistant_v2.db
CUT=$(sqlite3 "file:$DB?mode=ro" "select strftime('%s','now','-13 months');")
while :; do
  n=$(sqlite3 $DB "PRAGMA busy_timeout=30000;
    DELETE FROM statistics WHERE id IN
      (SELECT id FROM statistics WHERE start_ts < $CUT LIMIT 25000);
    SELECT changes();" | tail -1)
  [ "$n" -eq 0 ] && break
  sleep 0.3
done
```

To clear an entity's statistics, call the recorder over the WebSocket API, which removes the
long-term rows, the short-term rows and the metadata together:

```sh
hass-cli raw ws recorder/clear_statistics \
  --json '{"statistic_ids": ["sensor.kitchen_everything_presence_lite_target_1_x"]}'
```

With many IDs the call can answer `clear_statistics timed out` while the recorder carries on.
Count the matching rows in `statistics_meta` to see that it finished.

## Measure a backup

To measure a backup without uploading it, create one through the Supervisor on the host. A
Supervisor backup stays in `/backup` and is not encrypted, so `tar` can list it:

```sh
ha backups new --name "Size test" --raw-json --no-progress
tar -tvf /backup/SLUG.tar
```

Replace `SLUG` with the slug that the first command prints. Each member is one app or folder,
and `homeassistant.tar.gz` is the config folder. Delete the test backup afterwards, because it
is not part of the automatic backup's retention.

The size of the last automatic backup is `sensor.backup_last_successful_automatic_backup_size`.
