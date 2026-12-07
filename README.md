# RazerBatteryTray
A few scripts to show the battery state of a Razer device in the tray (Percent / Loading). 
Leverages 
- Openrazer
- Pillow
- pystray

![Screenshot](screenshots/Screenshot_01.png)

![gif](screenshots/gif_razer_battery_tray.gif)

## TimeoutHandler Fork
I created the TimeoutHandler fork of this project to remedy a few issues specific to Openrazer driver timeouts, and desktops using Wayland. These appear to be unrelated issues.

### Openrazer Timeouts
- When charging a wireless device using a power + data USB cable, the Openrazer driver would falsely report a battery level of 0% alongside a `False` charging status due to a timeout error.
- This resulted in the `0` icon being shown whenever the device was charging.
- The fix implemented relies on the fact that at least one valid percent/charge status created through the driver, which was observed to be the case 100% of the time.
- A flag is now set to `True` when the first charging status of `True` is seen.
- The flag then persists as `True` until the timeouts from the driver cease.
- This allows us to use a new generic charging icon to at least transmit some useful information through the status icon.
- These timeouts were only tested using my _Razer Naga V2 Pro Wireless Mouse_, as I do not own another Razer device.
 <p align="center"><img src="icons/bat_charging.png" width="120"></p>
 <div align="center"> Generic Charging Icon </div>

 ### Wayland Init Issues
 - It seems some Wayland systems have a hard time rendering the startup animation since it requires fast updates of the icon image
 - The startup update sequence was updated to have a `0.1` second delay between icon image updates
 - This is the fastest update interval for the icon refresh to display on Ubuntu 24.04
 - In addition, the percentage jump for the startup sequence was updated from 4% to 10% so it completes in a reasonable amount of time

> [!NOTE]
> The timeout issue _only_ occurs when charging a wireless device using a USB power + data cable connected to the same computer running RazerBatteryTray.
> The updates provided in this fork allow RazerBatteryTray to function exactly as expected when charged from another source. i.e., The normal charging icons are displayed.

## Latest update
### Added
- `--list`, `--list-all` (all devices including those without battery) and `--parsable` (be less verbose) options.
- `razer-battery-icon --list --parsable` gives now:
   Razer Naga Pro (Wired/Wireless)

### Fixes
- Fixed crash on device disconnect.
  Added a `--quit-on-disconnect` for people who prefer the old way (e.g. you could restart the script on device connect using udev rules)
  The default is that the script hides the icon into the overflow and sets the battery percentage to 0% and waits for the device to come back ^^

### Improvements:
- Logging support:
  Loglevel can be controlled using an env var like that `LOG_LEVEL=DEBUG` Possible is ERROR, WARNING (default), INFO, DEBUG
-  Tray Icon hover over shows now the device name
-  Added a cache and a sleep detection for devices so the battery does not show 0 when device goes to sleep.


| Discharging Icon | Discharging Icon | Discharging Icon | Charging Icon |
| --- | --- | --- | --- |
![Example Battery Icon](icons/bat_12.png) | ![Example Battery Icon](icons/bat_34.png) | ![Example Battery Icon](icons/bat_84.png) | ![Example Battery Icon while Charging](icons/bat_43_c.png)


**If you like these small script a ⭐ star would be really nice 😉**

## Pre-requisites
So you need to install Openrazer in your system.
Additionally you need Pillow and pystray. 

You can install them with pip:

```
python -m pip install pillow pystray
```

Note:
For some wayland desktops you might need to install appindicator to get the tray icon: [Link to the pystray documentation](https://pystray.readthedocs.io/en/latest/usage.html#supported-backends)

If you have issues with displaying the tray icon search for your desktop environment and appindicator to find out which one you might need.

## Installation
Just copy the scripts to your system and make them executable.

### Manual installation for most linux systems:

```bash
git clone https://github.com/HoroTW/RazerBatteryTray.git
cd RazerBatteryTray
chmod +x razer_battery_tray.py
```

### Using uv
```bash
git clone https://github.com/HoroTW/RazerBatteryTray && cd RazerBatteryTray
# The venv needs to use the same python version as the system one where openrazer is installed
uv venv --python $(which python3) --system-site-packages
uv run razer-battery-tray

# To install it globally we can simply add a symlink (only after first uv run)
ln -fs $(pwd)/.venv/bin/razer-battery-tray ~/.local/bin/razer-battery-tray
```

### NixOS installation
Beside the same setup as above you have to install `openrazer daemon` following
the [official guide](https://openrazer.github.io/#nixos).

If you use `GNOME` with `WAYLAND` you have to also add and **MANUALLY!!** turn on the extension.
```nix
  environment.systemPackages = [
    pkgs.gnomeExtensions.appindicator
  ];
```
In the `Extensions` app the extension is called `AppIndicator and KStatusNotifierItem Support`.

To get the client working, you need some more packages.
For use with a `nix-shell` here is a example `shell.nix`:
```nix
{ pkgs ? import <nixpkgs> {} }:

pkgs.mkShell {
  buildInputs = [
    pkgs.python3Packages.openrazer
    pkgs.python3Packages.pystray
    pkgs.python3Packages.pillow
    pkgs.libappindicator
  ];
}
```

## Usage
Just run the script and it will tell you about devices that you can use.

Then run it with a part of the device name as argument.

```bash
./razer_battery_tray.py

Missing device name as argument
Usage: razer_battery_tray.py <part_of_the_device_name>
Example: razer_battery_tray.py 'Razer Viper Ultimate'

Listing Available Devices:
Razer Viper Ultimate (Wireless) 
    Has Battery: True
Razer Mouse Dock 
    Has Battery: False


./razer_battery_tray.py 'Razer Viper Ultimate'
Found device: Razer Viper Ultimate (Wireless)
Icon set to 85 %
```

Then you just need to autostart it on login with your DE or similar.

## Contributing
Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

Hope you like it :)

~HoroTW
