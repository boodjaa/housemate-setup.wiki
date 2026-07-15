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

## Flat-file Configuration
Any plugins that do not have specific configuration schema can have flat YAML config that will be converted to JSON during installation

For example, the following YAML config:
```yaml

```
Will become:
```json

```

## Plugins that don't require extra configuration
Some plugins do not need extra config and just need to be enabled (such as plugins that autodetect accessories), these are:
* Shelly (`homebridge-2-0-shelly`)

***

When finished, move on to [Running the Script](Running-the-Script)