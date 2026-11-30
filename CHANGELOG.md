# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.2] - 2026-11-30

### Fixed

- Stream mode on AXIS OS 13: the device answers a plain GET to the event
  websocket with 404 instead of the digest challenge, so the plugin connected
  without credentials and got 401 on every attempt. The challenge probe is now
  a websocket handshake.

### Changed

- Telegraf 1.40.4.

### Tested with

- AXIS D6310 on AXIS OS 13.0.114, stream and history mode.

## [0.1.1] - 2026-06-10

### Added

- `serial` tag carrying the device serial number, emitted in both stream and
  history modes. It is auto-discovered from the device via `param.cgi` and
  cached, or can be set/overridden with the new `serial` config option. Because
  it is tied to the hardware, it stays stable across device IP changes and is
  the most reliable way to identify a device in InfluxDB.

### Tested with

- Verified concurrently against two AXIS D6310 sensors (AXIS OS 12.9.57), each
  reporting its own distinct serial.

## [0.1.0] - 2026-06-10

Initial release of the `axis_airquality` Telegraf external `execd` input plugin.

### Added

- Stream mode (default): subscribes to the device event websocket for
  real-time measurements at the native ~1 Hz update rate.
- History mode: polls the VAPIX Air Quality monitor REST API (effective ~60s
  resolution, matching the device's history granularity).
- HTTP Digest authentication (MD5, `qop="auth"`).
- Configurable measurement categories: `TEMPERATURE`, `HUMIDITY`, `CO2`,
  `NOX`, `PM1_0`, `PM2_5`, `PM4_0`, `PM10_0`, `VOC`, `AQI`, plus the optional
  derived comfort indices `HEAT_INDEX` and `HUMIDEX`.
- Automatic default-sensor discovery when `sensor_id` is not set.
- `connected` status field and `source` / `sensor_id` / `sensor_type` tags.

### Tested with

- **Device:** AXIS D6310 Air Quality Sensor
- **AXIS OS (firmware):** 12.9.57
- **Telegraf:** v1.39.0
- **Go:** 1.26.x (module targets Go 1.24)

[0.1.1]: https://github.com/Mo3he/telegraf-execd-axis-airquality/releases/tag/v0.1.1
[0.1.0]: https://github.com/Mo3he/telegraf-execd-axis-airquality/releases/tag/v0.1.0
