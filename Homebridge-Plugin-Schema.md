This document is AI generated.

# Homebridge Plugin Configuration

Plugins are configured under the `homebridge.plugins` key in `config.yaml`. Every plugin entry has at minimum:

```yaml
homebridge:
  plugins:
    homebridge-some-plugin:
      enabled: true
```

Setting `enabled: false` (or omitting the plugin entirely) means it will not be installed or configured.

---

## How configuration works

There are three categories of plugin, depending on how complex their homebridge config is:

**1. Custom schema plugins** — mqttthing and Denon TV. These need special handling that a flat mapping can't express: mqttthing dispatches on accessory type, Denon TV applies per-device hardcoded defaults. Their YAML structure is documented in detail below.

**2. Pass-through plugins** — everything else that's registered. You write the config fields in `snake_case` YAML and they are automatically converted to `camelCase` in the output JSON. Nested objects and lists are converted recursively. You only need to specify the fields that differ from the plugin's own defaults.

**3. Install-only plugins** — any plugin listed under `plugins:` that isn't in the registry. It gets installed via `hb-service add <name>` but contributes nothing to `config.json`. Use this for plugins that auto-configure themselves via the homebridge UI (e.g. `homebridge-dummy`, `homebridge-z2m`).

### The snake_case rule

For pass-through plugins, field names in the YAML follow `snake_case` and are converted to `camelCase` in the JSON output:

```yaml
polling_interval: 10       →   "pollingInterval": 10
add_custom_characteristics: false  →  "addCustomCharacteristics": false
```

If a plugin happens to use all-lowercase field names with no word separation (e.g. Camera FFmpeg's `tlsmqtt`, `localhttp`), write them exactly as they appear in the plugin's documentation — a key with no underscores passes through unchanged.

---

## Child bridges

Any plugin can be given its own homebridge child bridge by adding `child_bridge: true`. A unique bridge username is generated automatically. Set `bridge_username` to pin it to a stable value after pairing with HomeKit — if it changes, HomeKit treats it as a brand-new bridge.

```yaml
homebridge-some-plugin:
  enabled: true
  child_bridge: true                  # adds _bridge block to this plugin's config
  bridge_username: "AA:BB:CC:DD:EE:FF" # optional — stable identity after pairing
  bridge_port: 51234                  # optional
  bridge_name: "My Plugin Bridge"     # optional
  bridge_pin: "123-45-678"           # optional — only some plugins use this
```

These `bridge_*` keys are framework-level settings and never appear in the rendered plugin config themselves.

---

## Category 1 — Custom schema plugins

### homebridge-mqttthing

Generates one accessory entry per item defined under `accessories`. Each accessory requires a `type` which determines which MQTT topic fields are available. The `host` is shared across all accessories and automatically gets the `mqtt://` scheme prepended if not present.

**Supported types and their fields:**

#### `securitySystem`

| YAML field | Required | Description |
|---|---|---|
| `name` | ✓ | Accessory display name |
| `current_state` | ✓ | Topic: read current partition state |
| `get_target` | ✓ | Topic: read target arm state |
| `set_target` | ✓ | Topic: set arm state |
| `target_values` | ✓ | Ordered list of arm mode strings the broker publishes |
| `current_values` | ✓ | Ordered list including triggered state |
| `restrict_state` | | Integer list of allowed target states (0=home, 1=away, 2=night, 3=off) |

#### `motionSensor`

| YAML field | Required | Description |
|---|---|---|
| `name` | ✓ | Accessory display name |
| `motion_detected` | ✓ | Topic: broker publishes `True`/`False` |

#### `contactSensor`

| YAML field | Required | Description |
|---|---|---|
| `name` | ✓ | Accessory display name |
| `contact_sensor_state` | ✓ | Topic: broker publishes `True`/`False` |

#### `switch`

| YAML field | Required | Description |
|---|---|---|
| `name` | ✓ | Accessory display name |
| `get_on` | ✓ | Topic: read switch state |
| `set_on` | ✓ | Topic: set switch state |

#### `lightbulb`

| YAML field | Required | Description |
|---|---|---|
| `name` | ✓ | Accessory display name |
| `get_on` | ✓ | Topic: read on/off state |
| `set_on` | ✓ | Topic: set on/off state |
| `get_brightness` | | Topic: read brightness (0–100) |
| `set_brightness` | | Topic: set brightness (0–100) |

**YAML example:**

```yaml
homebridge-mqttthing:
  enabled: true
  host: 127.0.0.1:1883            # host[:port], mqtt:// scheme added automatically

  accessories:
    paradox_alarm:
      name: Paradox Alarm
      type: securitySystem
      current_state: paradox/states/partitions/Area_1/current_state
      get_target: paradox/states/partitions/Area_1/target_state
      set_target: paradox/control/partitions/Area_1
      target_values:
        - armed_home
        - armed_away
        - armed_night
        - disarmed
      current_values:
        - armed_home
        - armed_away
        - armed_night
        - disarmed
        - triggered
      restrict_state:
        - 0
        - 1
        - 2
        - 3

    front_door:
      name: Front Door
      type: contactSensor
      contact_sensor_state: alarm/zones/Zone_01/open

    zone_1:
      name: Zone 1
      type: motionSensor
      motion_detected: alarm/zones/Zone_02/open

    garden_lights:
      name: Garden Lights
      type: switch
      get_on: lights/garden/state
      set_on: lights/garden/set
```

---

### homebridge-denon-tv

Generates a `DenonTv` platform entry. Devices are defined as a named dict (not a list) so each device can be identified by a readable key. Several fields are hardcoded to sensible appliance defaults and never need to appear in the YAML: `port` (8080), `refresh_interval` (5 seconds), `inputs`, `surrounds`, logging, `mqtt`, and `rest_ful`.

**Per-device fields:**

| YAML field | Required | Default | Description |
|---|---|---|---|
| `name` | ✓ | — | Device display name |
| `host` | ✓ | — | IP address of the receiver |
| `zone_control` | | `0` | Zone control mode |
| `generation` | | `1` | Receiver generation |
| `info_button_command` | | omitted | Command sent when info button pressed |
| `power` | | omitted | Power config block, e.g. `{zone: 4}` |
| `volume` | | omitted | Volume config block |
| `buttons` | | omitted | List of main zone button objects |
| `buttons_z2` | | omitted | Zone 2 buttons |
| `buttons_z3` | | omitted | Zone 3 buttons |

Button objects take `display_type`, `name` (optional), `reference`, and `name_prefix`.

Set `child_bridge: true` at the plugin level (not per-device) to add a shared child bridge for the whole platform.

**YAML example:**

```yaml
homebridge-denon-tv:
  enabled: true
  name: Denon TV               # optional, defaults to "Denon TV"
  child_bridge: true           # optional
  bridge_username: "0E:FA:D4:DE:D6:8F"  # optional — pin after HomeKit pairing

  devices:
    main_room_amp:
      name: Main Room Amp
      host: 192.168.0.93
      zone_control: 0          # optional
      generation: 1            # optional
      info_button_command: "MNMEN ON"  # optional

      power:                   # optional
        zone: 4

      volume:                  # optional
        display_type: 1
        zone: 4
        name: Amp Vol
        name_prefix: false
        max: 60

      buttons:                 # optional
        - display_type: 2
          name: DolbyS
          reference: "0MSMOVIE1"
          name_prefix: false
        - display_type: 2
          name: MultiChStereo
          reference: "0MSMOVIE5"
          name_prefix: false

      buttons_z2:              # optional
        - display_type: 0
          reference: "1ON"
          name_prefix: false
```

---

## Category 2 — Pass-through plugins

These all use the declarative `PluginSchema` system. Write fields in `snake_case`; they are camelCased automatically. Only specify what you actually want to set — everything else uses the plugin's own built-in defaults.

### Plugins with no mandatory fields beyond `enabled`

These plugins either auto-discover devices or are fully configured through the homebridge UI. Just mark them enabled and optionally add a child bridge.

**homebridge-shelly**

The `admin.enabled` field is hardcoded to `true` — the Shelly admin interface must be on for the plugin to function.

```yaml
homebridge-shelly:
  enabled: true
  name: Shelly                 # optional
  child_bridge: true           # optional
```

**homebridge-kasa-python**

```yaml
homebridge-kasa-python:
  enabled: true
  name: KasaPython             # optional
  polling_interval: 5          # optional
  discovery_polling_interval: 300  # optional
  offline_interval: 7          # optional
```

**homebridge-appletv-enhanced**

```yaml
homebridge-appletv-enhanced:
  enabled: true
  name: Apple TV Enhanced      # optional
  log_level: 3                 # optional
  child_bridge: true           # optional
```

**homebridge-landroid** (Robomow / Worx)

```yaml
homebridge-landroid:
  enabled: true
  email: user@example.com
  pwd: yourpassword
  cloud: worx                  # or "landxcape", "kress" etc.
  rain_sensor: true            # optional
  home_sensor: true            # optional
  child_bridge: true           # optional
```

---

### Plugins with list-based device or camera collections

These plugins manage multiple devices or cameras. Define the collection as a standard YAML list. Field names within each item are also snake_cased and converted automatically.

**homebridge-camera-ffmpeg**

```yaml
homebridge-camera-ffmpeg:
  enabled: true
  name: Camera FFmpeg          # optional
  child_bridge: true           # optional
  # Note: tlsmqtt and localhttp are all-lowercase in this plugin's API,
  # so write them without underscores to pass through unchanged.
  tlsmqtt: false               # optional
  localhttp: false             # optional

  cameras:
    - name: Garage Camera
      manufacturer: ACME       # optional
      serial_number: "110735"  # optional — snake_case → serialNumber
      motion: false            # optional
      doorbell: false          # optional
      video_config:            # → videoConfig
        source: "-i rtsp://user:pass@192.168.0.176/live"
        max_streams: 2         # optional → maxStreams
        vcodec: copy           # optional
        audio: false           # optional
```

**homebridge-samsung-tizen**

```yaml
homebridge-samsung-tizen:
  enabled: true
  child_bridge: true           # optional — no fixed port, set bridge_port if needed
  bridge_port: 55001           # optional

  devices:
    - api_key: "abc123"        # → apiKey
      device_id: "xyz"         # → deviceId
      name: Living Room TV
      ip: 192.168.0.173
      mac: "AA:BB:CC:DD:EE:FF"
      delay: 700               # optional
      inputs:                  # optional
        - type: input
          name: Live TV
          value: digitalTv
        - type: app
          name: Netflix
          value: "3201907018807"
```

**homebridge-hisense-tv**

```yaml
homebridge-hisense-tv:
  enabled: true
  child_bridge: true           # optional
  macaddress: "AA:BB:CC:DD:EE:FF"  # optional top-level MAC

  devices:
    - id: HiSense
      name: TV
      ipaddress: 192.168.0.197   # → ipaddress (no underscores, passes through)
      macaddress: "AA:BB:CC:DD:EE:FF"
      show_apps: false           # → showApps
      tv_type: default           # → tvType
      polling_interval: 4        # → pollingInterval
      ssl_mode: disabled         # → sslMode
```

**homebridge-network-presence**

```yaml
homebridge-network-presence:
  enabled: true
  child_bridge: true           # optional
  interval: 10                 # optional — ping interval in seconds
  threshold: 15                # optional — minutes offline before away
  anyone_sensor: false         # optional → anyoneSensor

  devices:
    - name: Main Room Chromecast
      mac: "AA:BB:CC:DD:EE:FF"
      ip: 192.168.0.101
      threshold: 15            # optional per-device override
    - name: Bedroom Phone
      mac: "11:22:33:44:55:66"
      ip: 192.168.0.105
```

**homebridge-plex**

```yaml
homebridge-plex:
  enabled: true
  child_bridge: true           # optional

  sensors:
    - name: Movie Streaming
      types:
        - movie
    - name: TV Streaming
      types:
        - episode
    - name: Music Streaming
      types:
        - track
```

---

### Plugins with flat top-level config (no device lists)

These plugins take their entire configuration as flat key/value pairs. All fields snake_case → camelCase.

**homebridge-tplink-smarthome**

```yaml
homebridge-tplink-smarthome:
  enabled: true
  name: TplinkSmarthome        # optional
  child_bridge: true           # optional
  add_custom_characteristics: false   # optional → addCustomCharacteristics
  switch_models:               # optional → switchModels
    - KP115
    - HS110
  broadcast: "255.255.255.255" # optional
  polling_interval: 10         # optional → pollingInterval
  device_types:                # optional → deviceTypes
    - plug
    - bulb
  timeout: 15                  # optional
  wait_time_update: 100        # optional → waitTimeUpdate
```

**homebridge-tapo** (TP-Link Tapo)

```yaml
homebridge-tapo:
  enabled: true
  name: TPLink Tapo Platform   # optional
  email: user@example.com
  password: yourpassword
  child_bridge: true           # optional
```

**homebridge-weather-plus**

```yaml
homebridge-weather-plus:
  enabled: true
  name: WeatherPlus            # optional
  service: OpenWeatherMap
  key: your_api_key
  location_geo:                # → locationGeo
    - -37.840935
    - 144.946457
  forecast:                    # optional
    - 1
  compatibility: both          # optional
  condition_category: detailed # optional → conditionCategory
  name_now: Weather Now        # optional → nameNow
  name_forecast: Forecast      # optional → nameForecast
  now: true                    # optional
  units: metric                # optional
  hidden:                      # optional
    - AirPressure
    - DewPoint
  child_bridge: true           # optional
```

**homebridge-connexoon** (Somfy)

```yaml
homebridge-connexoon:
  enabled: true
  name: My Connexoon Hub
  username: user@example.com
  password: yourpassword
  service: ConnexoonRTS        # or "TaHoma"
  polling_period: 39           # optional → pollingPeriod
  child_bridge: true           # optional

  # devices is a dict (name → config) not a list — keys become JSON object keys
  devices:
    Main Room Blind Centre:
      commands:
        - close
        - my
        - open
```

**homebridge-tahoma** (Somfy TaHoma local API)

```yaml
homebridge-tahoma:
  enabled: true
  name: TaHoma                 # optional
  service: local
  host: "http://192.168.0.154"
  user: "your-pin"
  password: yourpassword
  expose_scenarios: false      # optional → exposeScenarios
  child_bridge: true           # optional
  devices_config:              # optional → devicesConfig
    - blind_mode: false        # → blindMode
      reverse: false
      low_speed: false         # → lowSpeed
```

**homebridge-broadlink-rm**

```yaml
homebridge-broadlink-rm:
  enabled: true
  name: Broadlink RM           # optional
  hide_welcome_message: true   # optional → hideWelcomeMessage
  child_bridge: true           # optional

  hosts:
    - address: 192.168.0.10
      mac: "AA:BB:CC:DD:EE:FF"
      is_rf_supported: true    # → isRFSupported
      is_rm4: true             # → isRM4
    - address: 192.168.0.130
      mac: "11:22:33:44:55:66"
      is_rf_supported: true
      is_rm4: true

  # accessories here are internal to BroadlinkRM, not homebridge accessories
  accessories:
    - name: Amplifier
      host: 192.168.0.10
      type: switch
      enable_auto_off: false   # → enableAutoOff
      data:
        on:
          - data: "2600..."
            pause: 0.8
          - data: "2600..."
            pause: 0.8
        off: "2600..."
    - name: Channel 9
      host: 192.168.0.130
      type: switch
      enable_auto_off: true    # → enableAutoOff
      on_duration: 5           # → onDuration
      data:
        on:
          - data: "2600..."
            pause: 0.3
        off: "2600..."
```

**homebridge-google-smarthome**

```yaml
homebridge-google-smarthome:
  enabled: true
  name: Google Smart Home      # optional
  token: your_token
  two_factor_auth_pin: "1234"  # optional → twoFactorAuthPin
  child_bridge: true           # optional
  bridge_pin: "108-19-202"    # optional — HomeKit pin for this specific bridge
```

**homebridge-google-nest-sdm**

```yaml
homebridge-google-nest-sdm:
  enabled: true
  client_id: "your_client_id"       # → clientId
  client_secret: "your_secret"      # → clientSecret
  project_id: "your_project_id"     # → projectId
  refresh_token: "your_token"       # → refreshToken
  subscription_id: "projects/..."   # → subscriptionId
  show_fan: false                   # optional → showFan
  fan_duration: 900                 # optional → fanDuration
  child_bridge: true                # optional
```

**homebridge-daikin-local** *(accessory, not platform)*

```yaml
homebridge-daikin-local:
  enabled: true
  name: Daikin Aircon
  api_route: "https://192.168.0.141"   # → apiroute
  temperature_unit: C                   # → temperature_unit
  uuid: "your_uuid"
  open_ssl3: true                       # → OpenSSL3
  swing_mode: "1"                       # → swingMode
  disable_fan: false                    # → disableFan
  default_mode: "3"                     # → defaultMode
  min_temperature: 18                   # → minTemperature
  max_temperature: 28                   # → maxTemperature
  enable_temperature_sensor: true       # → enableTemperatureSensor
  enable_fan_speed_in_settings: true    # → enableFanSpeedInSettings
  child_bridge: true                    # optional
```

---

## Category 3 — Install-only plugins

Any plugin name listed under `plugins:` that isn't in the framework's plugin registry will still be installed via `hb-service add`, but nothing is written to `config.json` for it. This covers plugins that are fully self-configuring through the homebridge UI, or plugins you haven't yet added a schema for.

```yaml
homebridge-z2m:
  enabled: true
  # No other fields needed — installed only, configured via homebridge UI

homebridge-dummy:
  enabled: true
```

---

## Adding a new plugin

### If the plugin is simple (flat config or has list collections)

Add a single line to `PLATFORM_TRANSFORMERS` or `ACCESSORY_TRANSFORMERS` in `modules/homebridge_plugins.py`:

```python
PLATFORM_TRANSFORMERS: dict[str, PluginSchema | Callable] = {
    # ... existing entries ...
    "homebridge-my-new-plugin": PluginSchema("MyPluginPlatformKey"),
}
```

The `"homebridge-my-new-plugin"` key is the npm package name exactly as it appears in the YAML. `"MyPluginPlatformKey"` is the value homebridge expects in the `"platform"` field — check the plugin's README for this.

If the plugin always needs certain fields set regardless of what the user puts in the YAML (like Shelly's `admin.enabled`), add a `hardcoded` dict:

```python
"homebridge-my-plugin": PluginSchema(
    "MyPluginKey",
    hardcoded={"someField": True, "nested": {"key": "value"}},
),
```

If the plugin's YAML collection is a dict (keyed by name) but the JSON output needs a list, add `dict_to_list`:

```python
"homebridge-my-plugin": PluginSchema(
    "MyPluginKey",
    dict_to_list=["devices"],   # YAML dict → JSON list for the "devices" key
),
```

For accessory plugins (output goes under `"accessories"` not `"platforms"`), use `ACCESSORY_TRANSFORMERS` instead.

### If the plugin needs custom logic

Write a transformer function that accepts a `plugin_cfg` dict and returns `list[dict]`, then register it in the appropriate dict.

```python
def transform_my_plugin(plugin_cfg: dict) -> list[dict]:
    out = {
        "platform": "MyPlatform",
        "name": plugin_cfg.get("name", "My Plugin"),
        "apiKey": plugin_cfg["api_key"],   # required field example
        "timeout": plugin_cfg.get("timeout", 30),  # optional with default
    }
    # Add a child bridge if the user asked for one
    bridge = _build_child_bridge(plugin_cfg)
    if bridge is not None:
        out["_bridge"] = bridge
    return [out]

PLATFORM_TRANSFORMERS: dict[str, PluginSchema | Callable] = {
    # ... existing entries ...
    "homebridge-my-plugin": transform_my_plugin,
}
```

For plugins with per-item collections (like Denon TV's devices), iterate the collection inside the function. For plugins with type dispatch (like mqttthing), define a type schema dict and resolve it in the function. See the existing implementations of `transform_mqttthing_accessories` and `transform_denon_tv_platform` in `modules/homebridge_plugins.py` as templates.

---

## Full example config

```yaml
homebridge:
  client_id: Pool Hub
  port: 8581
  ui_port: 8080
  pin: "031-45-154"

  plugins:

    # ---- accessories -------------------------------------------------------

    homebridge-mqttthing:
      enabled: true
      host: 127.0.0.1:1883
      accessories:
        paradox_alarm:
          name: Paradox Alarm
          type: securitySystem
          current_state: paradox/states/partitions/Area_1/current_state
          get_target: paradox/states/partitions/Area_1/target_state
          set_target: paradox/control/partitions/Area_1
          target_values: [armed_home, armed_away, armed_night, disarmed]
          current_values: [armed_home, armed_away, armed_night, disarmed, triggered]
          restrict_state: [0, 1, 2, 3]
        zone_1:
          name: Zone 1
          type: motionSensor
          motion_detected: paradox/states/zones/Zone_01/open
        zone_2:
          name: Zone 2
          type: motionSensor
          motion_detected: paradox/states/zones/Zone_02/open
        front_door:
          name: Front Door
          type: contactSensor
          contact_sensor_state: alarm/zones/Zone_03/open

    homebridge-daikin-local:
      enabled: true
      name: Daikin Aircon
      api_route: "https://192.168.0.141"
      temperature_unit: C
      uuid: "your-uuid-here"
      open_ssl3: true
      swing_mode: "1"
      disable_fan: false
      default_mode: "3"
      min_temperature: 18
      max_temperature: 28
      enable_temperature_sensor: true
      enable_fan_speed_in_settings: true
      child_bridge: true
      bridge_username: "0E:DA:1K:1N:00:01"

    # ---- platforms ---------------------------------------------------------

    homebridge-shelly:
      enabled: true
      name: Shelly
      child_bridge: true
      bridge_username: "0E:SH:EL:LY:00:01"

    homebridge-denon-tv:
      enabled: true
      name: Denon TV
      child_bridge: true
      bridge_username: "0E:DE:NO:NT:VV:01"
      devices:
        main_room_amp:
          name: Main Room Amp
          host: 192.168.0.93
          info_button_command: "MNMEN ON"
          power:
            zone: 4
          volume:
            display_type: 1
            zone: 4
            name: Amp Vol
            name_prefix: false
            max: 60
          buttons:
            - display_type: 2
              name: DolbyS
              reference: "0MSMOVIE1"
              name_prefix: false
          buttons_z2:
            - display_type: 0
              reference: "1ON"
              name_prefix: false

    homebridge-broadlink-rm:
      enabled: true
      name: Broadlink RM
      hide_welcome_message: true
      hosts:
        - address: 192.168.0.10
          mac: "AA:BB:CC:DD:EE:FF"
          is_rf_supported: true
          is_rm4: true
      accessories:
        - name: Amplifier
          host: 192.168.0.10
          type: switch
          enable_auto_off: false
          data:
            on: "2600680000..."
            off: "2600680000..."

    homebridge-camera-ffmpeg:
      enabled: true
      name: Camera FFmpeg
      child_bridge: true
      bridge_username: "0E:CA:FF:MP:EG:01"
      cameras:
        - name: Garage Camera
          manufacturer: ACME
          serial_number: "110735"
          motion: false
          video_config:
            source: "-i rtsp://user:pass@192.168.0.176/live"
            max_streams: 2
            vcodec: copy
            audio: false

    homebridge-samsung-tizen:
      enabled: true
      child_bridge: true
      bridge_username: "0E:SA:MS:UN:GT:01"
      devices:
        - api_key: "your_api_key"
          device_id: "your_device_id"
          name: Living Room TV
          ip: 192.168.0.173
          mac: "AA:BB:CC:DD:EE:FF"
          delay: 700
          inputs:
            - type: input
              name: Live TV
              value: digitalTv
            - type: app
              name: Netflix
              value: "3201907018807"

    homebridge-hisense-tv:
      enabled: true
      child_bridge: true
      bridge_username: "0E:HI:SE:NS:ET:01"
      devices:
        - id: HiSense
          name: Bedroom TV
          ipaddress: 192.168.0.197
          macaddress: "AA:BB:CC:DD:EE:FF"
          tv_type: default
          polling_interval: 4
          ssl_mode: disabled

    homebridge-network-presence:
      enabled: true
      child_bridge: true
      bridge_username: "0E:NE:TW:PR:ES:01"
      interval: 10
      threshold: 15
      devices:
        - name: Main Room Chromecast
          mac: "AA:BB:CC:DD:EE:FF"
          ip: 192.168.0.101
        - name: Bedroom Phone
          mac: "11:22:33:44:55:66"
          ip: 192.168.0.105

    homebridge-tplink-smarthome:
      enabled: true
      name: TplinkSmarthome
      child_bridge: true
      bridge_username: "0E:TP:LI:NK:00:01"
      switch_models: [KP115, HS110]
      polling_interval: 10
      device_types: [plug, bulb]

    homebridge-plex:
      enabled: true
      child_bridge: true
      bridge_username: "0E:PL:EX:00:00:01"
      sensors:
        - name: Movie Streaming
          types: [movie]
        - name: TV Streaming
          types: [episode]
        - name: Music Streaming
          types: [track]

    homebridge-weather-plus:
      enabled: true
      name: WeatherPlus
      child_bridge: true
      bridge_username: "0E:WE:AT:HE:RP:01"
      service: OpenWeatherMap
      key: your_openweathermap_api_key
      location_geo: [-37.840935, 144.946457]
      now: true
      units: metric
      hidden: [AirPressure, DewPoint]

    homebridge-google-nest-sdm:
      enabled: true
      child_bridge: true
      bridge_username: "0E:NE:ST:SD:M0:01"
      client_id: "your_client_id"
      client_secret: "your_client_secret"
      project_id: "your_project_id"
      refresh_token: "your_refresh_token"
      subscription_id: "projects/your-project/subscriptions/your-sub"

    homebridge-google-smarthome:
      enabled: true
      name: Google Smart Home
      child_bridge: true
      bridge_username: "0E:GS:MH:00:00:01"
      bridge_pin: "108-19-202"
      token: your_token

    homebridge-connexoon:
      enabled: true
      name: My Connexoon Hub
      child_bridge: true
      bridge_username: "0E:CO:NX:00:00:01"
      username: user@example.com
      password: yourpassword
      service: ConnexoonRTS
      polling_period: 39
      devices:
        Main Room Blind:
          commands: [close, my, open]

    homebridge-tahoma:
      enabled: true
      service: local
      host: "http://192.168.0.154"
      user: "0000-0000-0000"
      password: yourpassword
      child_bridge: true
      bridge_username: "0E:TA:HO:MA:00:01"

    homebridge-tapo:
      enabled: true
      name: TPLink Tapo
      email: user@example.com
      password: yourpassword
      child_bridge: true
      bridge_username: "0E:TA:PO:00:00:01"

    homebridge-kasa-python:
      enabled: true
      name: KasaPython
      polling_interval: 5
      # No child bridge needed — KasaPython manages its own bridge internally

    homebridge-appletv-enhanced:
      enabled: true
      name: Apple TV Enhanced
      child_bridge: true
      bridge_username: "0E:AP:PL:ET:VV:01"
      log_level: 3

    # ---- install-only (no config.json contribution) -----------------------

    homebridge-z2m:
      enabled: true   # installed, configured via homebridge UI
```
