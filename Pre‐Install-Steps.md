## Prepare Pi
Image latest Raspberry Pi OS.

Using [Raspberry Pi Imager](https://www.raspberrypi.com/software/),
1. Choose **Raspberry Pi OS (64-bit)**
2. Leave hostname blank, script will overwrite this later.
3. Set localisation options, should autofill.
4. Set up **admin** account. Script is hard coded to expect the username `admin`.
5. If going wireless, set up Wi-Fi network, skip this if going wired.
6. **Important!!** Make sure to enable SSH. Use password authentication for easier setup.
7. Disable Raspberry Pi Connect
8. **Write!**

Once the image has been written, power on the Pi. Find its IP address on the network.

9. Connect via SSH: `ssh admin@192.168.x.x`
10. Proceed to [Obtaining the Script](Pre‐Install-Steps#obtaining-script)

For a headless install, see [Headless Install](Headless-Install)

## Obtaining Script
Download the script
- `git clone https://github.com/boodjaa/housemate-setup.git`

Enter script directory
- `cd housemate-setup`

Create a config
- Use the template: `cp config.example.yaml config.yaml`
- Or use your own
- See [Configuring Script](Configuration) for config guide