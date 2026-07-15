## Base Configuration
### Required Modules
#### Base
* `hostname` (String) - The Pi hostname
* `ssh` (true/false) - Enable the SSH server
* `vnc` (true/false) - Enable the VNC server
* `healthcheck` (String) - The healthcheck.io unique ID for the machine. **DO NOT** include the full url, just the string of characters/unique ID.

#### Wireguard
* `endpoint` (String) - The IP address (and PORT!!) of the vpn **server**. Replace IP with URL for dyn-dns, remember to include port (default: 51820)
* `server_pubkey` (String) - The WireGuard server **Public** key, double-triple-check it is entered correctly before continuing!
* `address` (String) - The IP address for the **client** to take, must be unique to other clients.
* `allowed_ips` (String) - The IP address(s) to route VPN traffic through, should only include the server ip (e.g 10.100.0.1/32) or internet connection may break
* `persistent_keepalive` (Number) - Leave default (25)

#### Homebridge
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

## Plugin-specific Configuration

### Flat-file Configuration
Any plugins that do not have specific configuration schema can have a 

### Plugins that don't require extra configuration
Some plugins do not need extra config and just need to be enabled, these are:
* Shelly (`homebridge-2-0-shelly`)