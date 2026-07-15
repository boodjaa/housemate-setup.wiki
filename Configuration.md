# Base Configuration
## Required Modules
### `base`
* `hostname` (String) - The Pi hostname
* `ssh` (true/false) - Enable the SSH server
* `vnc` (true/false) - Enable the VNC server
* `healthcheck` (String) - The healthcheck.io unique ID for the machine. **DO NOT** include the full url, just the string of characters/unique ID.

### `wireguard`
* `endpoint` (String) - The IP address (and PORT!!) of the vpn **server**. Replace IP with URL for dyn-dns, remember to include port (default: 51820)
* `server_pubkey` (String) - The WireGuard server **Public** key, double-triple-check it is entered correctly before continuing!
* `address` (String) - The IP address for the **client** to take, must be unique to other clients.
* `allowed_ips` (String) - The IP address(s) to route VPN traffic through, should only include the server ip (e.g 10.100.0.1/32) or internet connection may break
* `persistent_keepalive` (Number) - Leave default (25)

### `homebridge`
* `client_id` (String) - The bridge name, as "Homebridge [client_id]"
* `port` (Number) - The Homebridge service port, not to be confused with the UI port
* `pin` (String) - Accessory pairing code for HomeKit
* `ui_port` (Number) - The port for the web ui to run at
* `plugins` (Parent):

    **Installing plugins**
    * To install a plugin, write the full plugin name indented under `plugins`, and then `enabled: true` indented under that.
    * For example
    ```
    plugins:
        homebridge-2-0-shelly:
            enabled: true
    ````
    * **Note:** The original `homebridge-shelly` plugin does not work with Homebridge 2.0, instead use `homebridge-2-0-shelly` as a drop-in replacement.

## Optional Modules
* All optional modules must be enabled by writing `enabled: true`
* Omitting an optional module from the config is the same as disabling it through: `enabled: false`.
* There is no need to manually enable dependencies, such as Python311, they are automatically installed if needed.
### `mqtt` (Mosquitto)
* `listener` (Number) - The MQTT server port (default: 1883)
* `allow_anonymous` (true/false) - Allow unauthenticated connections from other machines

### `nodered`
**Note:** Node-RED installation can take a while, up to 15 minutes. Do not worry if it looks stuck.
* `flows` (Path) - Optionally provide a `.json` file to import existing work. Can leave empty for new environment. Will not overwrite if flows.json is already present at `~/.node-red`
* `plugins` (Parent):
    * Syntax is the same as for Homebridge plugins.
    * For example
    ```
    plugins:
        node-red-contrib-homekit-bridged:
            enabled: true
    ````

### `pai`
**Depends:** `python311`. Installed automatically when pai is enabled.

**Note:** The `python311` dependency is built from source, which takes ~30 minutes. Do not worry if it looks stuck.
* `serial_port` (String) - The path to the serial port, find using `dmesg | grep tty` and looking for which `/dev/ttyUSBX` includes: `FTDI USB Serial Device converter` or similar
* `pc_password` (Number) - Panel PC password (e.g 0000)
* `mqtt_host` (String) - IP of mqtt server to publish to (likely 127.0.0.1)
* `interface_password` (String) - set to 'paradox' by default

**Note:** Only auto-configures serial connections. IP150 connections need to be configured manually after install in `/etc/pai/pai.conf`.

### `aqualinkd`
* `panel_type` (String) - Aqualink panel type, such as RS-8 Combo
* `mqtt_address` (String) - IP of mqtt server to publish to (likely 127.0.0.1)

# Plugin-specific Configuration

You can skip this if you intend to restore a Homebridge backup.

### Child Bridges
Simply add `child_bridge: true` under a plugin's config in YAML.
To manually choose the child bridge port: `bridge_port: 12345`

### Mqttthing (Plugin-specific)

`homebridge-mqttthing` has a unique config handler that a flat mapping can't express.

**Configuring Alarm Systems:**

**Supported types and their fields:**

**YAML example:**

```yaml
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

    zone_1:
      name: Zone 1
      type: motionSensor
      motion_detected: alarm/zones/Zone_01/open
```

## Flat-file Configuration
Any plugins that do not have specific configuration schema can have flat YAML config that will be converted to JSON and passed through to the Homebridge config.json during installation

For example, the following YAML config:
```yaml
homebridge-kasa-python:
    enabled: true
    name: KasaPython
    polling_interval: 5
    discovery_polling_interval: 300
    offline_interval: 7
```
Will become:
```json
{
    "name": "KasaPython",
    "pollingInterval": 5,
    "discoveryPollingInterval": 300,
    "offlineInterval": 7,
    "platform": "KasaPython"
}
```
The `platform` line is added automatically and not needed in YAML.

#### Plugins with multiple (manually-configured) devices

Plugins that manage multiple devices under one platform, such as `homebridge-camera-ffmpeg` need to be defined under a YAML list to work with the script. For example:

```yaml
homebridge-camera-ffmpeg:
    enabled: true
    name: Camera FFmpeg
    cameras:
        - name: Garage Camera
          motion: false
          video_config:
              source: "-i rtsp://user:pass@ip/live"
        - name: Driveway Cam
          motion: false
          video_config:
              source: "-i rtsp://user:pass@ip/live"
```
Or...
```yaml
homebridge-samsung-tizen:
    enabled: true
    child_bridge: true
    devices:
        - api_key: "abc123"
          device_id: "xyz"
          name: Living Room TV
          ip: "129.168.0.123"
          inputs:
              - type: input
                name: Live TV
                value: digitalTv
              - type: app
                name: Netflix
                value: "3201907018807"
```
Notice the `-` for each new entry.

## Plugins that don't require extra configuration
Some plugins do not need extra config and just need to be enabled (such as plugins that autodetect accessories), these are:
* Shelly (`homebridge-2-0-shelly`)

## Full Documentation
For full configuration schema: [see here](Homebridge-Plugin-Schema)

***

When finished, move on to [Running the Script](Running-the-Script)