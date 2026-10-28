## Pre-run checklist
config.yaml

`base`
- [ ] Healthcheck ID correct syntax

`homebridge`
- [ ] Client ID set to bridge name. i.e displays as "Homebridge [ClientID]" in WebUI (optional, recommended)
- [ ] Correct plugins enabled, names are correct

`wireguard`
- [ ] Endpoint set
- [ ] Server public key set. The one in the example config is not valid.
- [ ] Address set

## Running the Script
From within the cloned `housemate-setup` directory, run:
```
sudo ./setup.py config.yaml
```
replacing `config.yaml` with the file name of your config.

To follow the install log, run in a new window:
```
tail -f /var/log/housemate-setup.log
```

Otherwise, the log will be saved there to check later if needed.

## Post-install Steps

Note that the following services are not started automatically by the script:
* `wg-quick@wg0.service`
* `mosquitto.service`

These will run after the next reboot, but otherwise need to be started manually if needed now.


Finally, make sure to copy the WireGuard client **Public key** to the **server** configuration. The key is displayed on the screen and also saved to a `wireguard_public_key.txt` in the working directory.

- E.g `cat ~/housemate-setup/wireguard_public_key.txt`

### WireGuard Server setup

1. Add peer (Button with person and "+")
- Set a display name. I.e same as Client ID for consistency
- Linked user: leave as is
- Private key: leave blank
- Public key: from client (`wireguard_public_key.txt`)
- Preshared key: leave blank
- Endpoint public key: use **Server** public key (same one from config.yaml)
- IP address: Use same address in client config.yaml, remember to append `/32`
- Extra allowed IP addresses: Enter same as field IP address
- Keepalive: 25
- MTU: 1420

Leave the rest blank

### Homebridge note
- to retain cache the backup must be restored using the version of HB used to create the backup.
- wind HB back to the version installed on client instance, then restore backup. thereafter can roll forward.