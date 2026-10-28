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

If node-RED was installed, navigate to the web interface at http://localhost:1880 and install any relevant plugins manually.

Finally, make sure to copy the WireGuard client **Public key** to the **server** configuration. The key is displayed on the screen and also saved to a `wireguard_public_key.txt` in the working directory. <- `cat ~/housemate-setup/wireguard_public_key.txt`