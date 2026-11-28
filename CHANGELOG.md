# Changelog

Every published version of the integration. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versioning follows
[SemVer](https://semver.org/): the git tag and the `"version"` field in `manifest.json` are always
identical (see [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md#publishing-a-release)).

## [4.0.2] — 2026-11-28

### Fixed

- **Zones stayed unavailable long after the system was back online.** Availability used the project's
  `is_online`, which is only read every `project_update_frequency` cycles. It now uses the
  `is_online` the sensors carry, read on every cycle.

## [4.0.1] — 2026-11-23

### Fixed

- **The global control showed Off with zones still running.** `hvac_mode` of the project entity
  reported `off` whenever most zones were off (2 of 5 heating showed Off). It is now `off` only
  when every zone is off (or there are none); otherwise it is the project mode. Thanks to
  [@50bbx](https://github.com/50bbx) (#16).

## [4.0.0] — 2026-11-20

### Changed (breaking)

- **Project mode codes follow Koolnova's own table.** The integration read the project `mode` as
  `"1"` cool, `"2"` off, `"4"` heat, `"6"` auto. Koolnova's web app defines `"0"` ventilation,
  `"1"` cooling, `"2"` heating, `"3"` dehumidification, `"4"` radiant floor, `"5"` floor cooling +
  cold air and `"6"` radiant floor + hot air. So a system heating by air (`"2"`) showed as off, and
  Heat on the global control sent radiant floor (`"4"`), which an air-only system answers by turning
  its zones off. Now `"2"`, `"4"` and `"6"` read as `heat`, `"1"` and `"5"` as `cool`, `"3"` as
  `dry` and `"0"` as `fan_only`; Heat sends `"2"` (or the first floor code the system enables). The
  project entity no longer offers `off`/`auto` as a project mode (they sent heating and
  floor + hot air); on/off stays per zone. See [docs/API.md](docs/API.md#project-mode-mode).
- **The project's modes come from the system.** The `TopicModes` configuration, already in the
  `GET /projects/` answer (no extra request), says which modes the installation enables; the
  project entity offers those. The **Project HVAC Modes** option now only hides modes: it offers
  heat, cool, dry and fan only, and cannot add a mode the system doesn't enable. Existing
  installs keep their saved selection (cool and heat unless changed), so dry and fan only appear
  only after selecting them in the options; off/auto saved by older versions are ignored.
- **Zones show the system mode instead of `auto`.** Zone status `"03"` means "on, in the system's
  mode" (what Koolnova's app and wall unit use), and was shown as `auto` ("On"). Apple Home, through
  HA's HomeKit Bridge, turns `auto` into a "Keep between" range that Koolnova can't store, and HA
  showed "On" without saying whether it heats or cools. With `auto` among the zone HVAC modes (the
  default), a zone now offers off plus the system's modes and shows the system mode (`heat`,
  `cool`...) while on. Picking a mode on a zone works like the Koolnova app's zone mode picker:
  the mode the system is already in only turns the zone on; another one switches the whole system
  (one mode for every zone) and turns the zone on. Off and turn on/off send `"02"`/`"03"` without
  changing the system mode. Automations and dashboards that check a zone for `auto` must check
  for `heat`/`cool`/... (or "not `off`") instead. Without `auto` in the zone modes nothing changes.

### Added

- `project_mode_code` (raw Koolnova code) and `system_modes` (modes the installation enables)
  attributes on the project entity. `compressor_mode` can now also be `dry` or `fan_only`.

### Fixed

- **The global mode follows what the system really does after a mode change.** Koolnova answers a
  mode change with the requested mode at once, but the system applies it seconds to minutes later,
  or not at all; the integration only re-read the project every `project_update_frequency` polls
  (5 minutes by default), so the global control could show a mode the system was not in. After a
  change, the polls now read the project instead of the sensors (no extra request) until the
  system reports the requested mode, for up to 5 minutes. If it never does, the real mode is shown
  and a persistent notification says so. While waiting, the project entity's new `pending_mode`
  attribute shows the requested mode, and `koolnova_update_completed` fires with
  `update_type: "projects_only"`. If the project can't be read, that poll reads the sensors as
  usual (with the `/devices/` fallback).

## [3.0.1] — 2026-11-18

### Fixed

- **Minimum Home Assistant version raised to 2026.11.0.** Since 2.1.1 the climate entities use
  `native_current_temperature`, `native_target_temperature` and `_attr_native_temperature_unit`,
  which Home Assistant only reads from 2026.11.0. `hacs.json` still declared 2025.12.0, so HACS
  offered 2.1.1–3.0.0 to older installs, where the climate entities failed to load and no
  `climate.koolnova_*` was created. If you are on Home Assistant 2026.10 or earlier, stay on
  2.1.0 (HACS → Redownload → 2.1.0) or update Home Assistant. Reported by @50bbx (#8).

## [3.0.0] — 2026-11-15

### Changed (breaking)

- **The connectivity entity moves to the `sensor` domain.** It is a `SensorEntity`, but the climate
  platform added it, so Home Assistant registered it as `climate.koolnova_estado_de_conectividad`
  and its `entity.sensor.connectivity_status` translation never applied. It is now added by the
  sensor platform: `sensor.koolnova_<project>_estado_de_conectividad` (the name follows your HA language; it now sits on the same device as the connectivity binary sensor).
  Same attributes, same unique ID. **Update dashboards, templates and automations** that read the
  old `climate.` entity, and delete the old entry (it stays as an unavailable "restored" entity)
  from Settings → Devices & services → Entities.

## [2.1.2] — 2026-11-13

### Fixed

- **Failed commands are reported to Home Assistant.** Setting a temperature, fan speed or mode
  (zone, global or hub) that the API rejected only logged the error and showed a notification:
  the service call looked successful, so scripts and automations carried on as if it had worked.
  It now raises an error that Home Assistant shows in the UI and that stops the automation.
- **Global fan speed and zone mode only change when a zone accepted it.** The project entity
  showed the new value before the API call and kept it when every zone failed.
- **A persistent 401 no longer logs in over and over.** On a 401 the session renewed the token and,
  if the API kept answering 401, renewed it again on every retry (with its own retries on 429), so
  one request could trigger up to fifteen logins — the pattern that gets an IP rate-limited. It now
  renews once per request: five login attempts at most (`AUTH_MAX_ATTEMPTS`), and a single one when
  the API rejects the credentials.
- Zone fan modes are validated before being sent, like the project's.

## [2.1.1] — 2026-11-09

### Fixed

- **Deprecated climate properties renamed for Home Assistant 2026.11.** The project and zone
  entities implemented `current_temperature`/`target_temperature` and set
  `_attr_temperature_unit`, which Home Assistant deprecated in favour of
  `native_current_temperature`/`native_target_temperature` and
  `_attr_native_temperature_unit`. Home Assistant logged a warning for each entity on every start
  and will remove the old names in 2027.11. Behaviour is unchanged: the integration reports
  temperatures in Celsius either way.

## [2.1.0] — 2026-11-02

### Added

- **Per-zone humidity sensors** (thanks to @50bbx). `GET /topics/sensors/` returns a `humidity`
  field (relative humidity, %) for each zone. Every zone that reports a value gets a
  `sensor.koolnova_<room>_humidity` entity (device class `humidity`, state class `measurement`).
  No extra API calls: the value comes from the sensors request the integration already makes. See
  [docs/API.md](docs/API.md).
- **Per-zone CO₂ sensors.** Same mechanism for the `co2` field: `sensor.koolnova_<room>_co2`
  (device class `carbon_dioxide`, ppm), only for zones that report a value.

### Changed

- Humidity and CO₂ entities are created **as soon as a zone starts reporting a value**, not only at
  startup. Previously a probe that began reporting after Home Assistant started needed an
  integration reload to show up. Zones that return `null` still get no entity.

## [2.0.3] — 2026-08-18

### Added

- **Configurable API request timeout.** The per-request HTTP timeout for Koolnova API calls (auth
  and data endpoints alike) was hardcoded at 60 s. It is now a *Configure* option on the
  integration, defaulting to **45 s** — the value recommended by Koolnova support — with a
  configurable range of 5–300 s. The change applies without a full entry reload: the new timeout is
  pushed to the live HTTP session. See [docs/API.md](docs/API.md).

## [2.0.2] — 2026-08-17

### Added

- **`compressor_mode` attribute** on the project entity: the raw cool/heat selection, independent
  of on/off. `hvac_mode`/`state` fold on/off into the report (`off` whenever most zones are off,
  regardless of the last selected mode), which made it impossible for a dashboard to tell "off in
  cool mode" from "off in heat mode" — e.g. to conditionally show/hide a card by mode without it
  also disappearing whenever the project is off. `compressor_mode` always reflects the last
  cool/heat selection.
- **[docs/DASHBOARDS.md](docs/DASHBOARDS.md)**: example Lovelace dashboards — one with plain Home
  Assistant cards, one with [Mushroom](https://github.com/piitaya/lovelace-mushroom) — plus patterns
  for shared per-floor fan hardware and mode-based conditional visibility. Linked from the README.

## [2.0.1] — 2026-08-17

### Added

- **Global on/off for the project entity.** `KoolnovaProjectEntity` (`climate.koolnova_<project>`,
  e.g. "Control Global") now supports `TURN_ON`/`TURN_OFF`: turning on pushes `auto` status to every
  zone, turning off pushes `off` status to every zone — the same per-zone mechanism already used by
  `async_set_preset_mode`. These actions don't write the project's `is_stop` field. (This entry
  first said `is_stop` doesn't drive the hardware. It does, but as a separate "Stop" state that
  blocks turning zones on, not as on/off; see `docs/API.md`.)

### Fixed

- The project entity's `hvac_mode` no longer clamps to `off` whenever the real mode falls outside
  the configured (selectable) `project_hvac_modes`. It now reports `off` based on the aggregated
  zone status (same aggregate as `preset_mode`) and the compressor mode (`cool`/`heat`) otherwise,
  so the on/off toggle in the UI reflects what actually happened instead of always showing off.

## [2.0.0] — 2026-08-16

### Added

- **Hub control on legacy accounts.** A `KoolnovaHubEntity` climate entity is created per physical
  hub with ON/OFF (AUTO/OFF) and the behavior mode (manual / auto / planning). Only present when the
  account actually has a hub (the `/modules/` endpoint answers nothing on newer zone-based systems).
  The reverse-engineered hub endpoints (`/modules/`, `/hub/{id}/state`, `/hub/{id}/mode/…`,
  `/hub/{id}/Manual/…`) are documented in [docs/API.md](docs/API.md).
- **Connectivity binary sensor per project** (`binary_sensor.koolnova_connectivity_status`), a
  proper on/off entity ready for automations alongside the existing connectivity sensor.
- **Per-zone on/off**: a `switch` entity per room (`switch.koolnova_<room>_power`) turns the zone
  on/off directly from the dashboard (OFF = status `02`, ON = AUTO). Zone `climate` entities also
  support `TURN_ON`/`TURN_OFF`, and their HVAC modes are relabelled in the UI as **On/Off** instead
  of Auto/Off (the codes sent to the API are unchanged).
- **Italian translation** (`translations/it.json`).
- **`/devices/` fallback**: when the main `topics` endpoints fail, the coordinator retries through
  `/devices/` so the integration degrades instead of going unavailable.

### Changed

- **Resilient API client.** `rest_request` now retries with exponential backoff on network errors,
  timeouts, rate limiting (429, honouring `Retry-After`) and server errors (5xx); a 401 refreshes
  the session token once and retries; every request gets a 60 s timeout instead of hanging forever.
  The anti-ban protections from earlier releases (minimum 30 s poll interval, cooldown after a
  failed login) are unchanged.
- **Internal:** the `koolnova_update_completed` event now also carries `hubs_count`.

## [1.4.0] — 2026-08-01

### Changed — breaking

- **The connectivity entity's attributes were renamed to snake_case identifiers.** They used to be
  display strings with Spanish text and accents baked in, which forced that language on every
  dashboard and template that read them.

  | Before | Now |
  |---|---|
  | `Señal WiFi` | `wifi_signal` |
  | `Online` | `online` |
  | `Última actualización` | `last_update` |
  | `Última actualización <room>` (one per room) | `rooms_last_update`, a mapping keyed by room name |

  The display text now lives in the translation files, so Home Assistant shows the attributes
  localised in English and Spanish instead of hard-coding either.

  **If you read these attributes**, update your templates:

  ```jinja
  {{ state_attr('<entity>', 'wifi_signal') }}
  {{ state_attr('<entity>', 'last_update') }}
  {{ state_attr('<entity>', 'rooms_last_update')['Kitchen'] }}
  ```

  The per-room attributes were merged into one mapping because dynamically named attributes cannot
  be declared in the translation files, and so could never be localised.

### Added

- Attribute translations for the connectivity entity (`state_attributes` in `strings.json` and
  `translations/{en,es}.json`), declared under both the `climate` and `sensor` domains.
- Tests covering the translation files and the attribute keys, so display strings cannot creep back
  into the keys.

## [1.3.2] — 2026-07-06

### Added
- Brand icon and logo served by the integration itself from
  `custom_components/koolnova/brand/`. Since HA 2026.3 these local images take priority over the
  brands CDN, so the integration shows its logo without depending on `home-assistant/brands` —
  which **no longer accepts custom integrations** (its bot closes the PR automatically, following
  the February 2026 `brands-proxy-api` change).

## [1.3.1] — 2026-07-05

### Fixed
- **Login regression introduced in 1.3.0.** 1.3.0 sent the user identifier in the `username` field
  of the `/auth/v2/login/` payload; the API answers `400 "Unable to log in with provided
  credentials"` for `username` and `200` for `email`. Reverted to `email`.

  The original `404` in issue #4 was never caused by the field name but by the missing
  browser-like headers — which 1.3.0 did add correctly and are kept here.

## [1.3.0] — 2026-07-04

### Fixed
- **Broken authentication (issue #4).** Since May 2026 the API answers `404` on `/auth/v2/login/`
  to requests that do not look like they come from a browser. The client now sends a modern Chrome
  `User-Agent` plus the `sec-ch-ua*` / `sec-fetch-*` headers.
- `hacs.json` contained keys that are not allowed, which made the `hacsjson` check fail; the
  validation workflow passes again (`brands` is skipped since this is a custom repository).

### Security
- Ban protection: Koolnova bans your IP automatically if polled more often than once every 30 s
  (confirmed by their support). The minimum and default interval are now 30 s, and the coordinator
  clamps configurations created before that limit existed.
- Ban protection: 5-minute cooldown after a failed login before retrying; repeated failed logins
  also trigger an IP ban.
- Debug logs no longer include the login payload (it contained the password) or the token.

### Removed
- Dead code inherited from the original project (pool and hub methods, ~110 lines) and the implicit
  `dateutil` dependency.

### Unchanged
- Default HVAC modes stay as they were.

## [1.2.6] — 2026-07-04

### Security
- Removed the `tests/` directory and purged it from git history: it contained API exploration
  scripts with plaintext credentials. Commit history was rewritten.

### Added
- HACS/hassfest validation workflow (`.github/workflows/validate.yml`).
- `CLAUDE.md` with the repository working rules.

### Fixed
- Broken link to the troubleshooting documentation in the README.

## [1.2.0]

### Fixed
- **404 errors on every API call.** The local module was named `koolnovaapi` and collided with the
  `koolnova-api` PyPI package. It was renamed to `koolnova_api` (underscore), vendored inside the
  repository, given an `__init__.py`, and is now always imported relatively. The integration no
  longer has external dependencies.

## [1.1.0]

### Added
- Global project control alongside per-zone control.

### Fixed
- Errors when updating sensors.
- Optimised HVAC mappings and coordinator polling.

## [1.0.0]

Initial release: projects and zones as `climate` entities, with temperature and mode control.

[2.0.0]: https://github.com/luisgsluis/homeassistant-koolnova/releases/tag/v2.0.0
[1.4.0]: https://github.com/luisgsluis/homeassistant-koolnova/releases/tag/v1.4.0
[1.3.2]: https://github.com/luisgsluis/homeassistant-koolnova/releases/tag/v1.3.2
[1.3.1]: https://github.com/luisgsluis/homeassistant-koolnova/releases/tag/v1.3.1
[1.3.0]: https://github.com/luisgsluis/homeassistant-koolnova/releases/tag/v1.3.0
[1.2.6]: https://github.com/luisgsluis/homeassistant-koolnova/releases/tag/v1.2.6
[1.2.0]: https://github.com/luisgsluis/homeassistant-koolnova/commits/main
[1.1.0]: https://github.com/luisgsluis/homeassistant-koolnova/commits/main
[1.0.0]: https://github.com/luisgsluis/homeassistant-koolnova/commits/main
