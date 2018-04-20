How-to guide for setting up a Nvidia TX2 for computer vision and robotics.

## Initial Setup

* **Plug in peripherals** You don't really need a mouse, but you need to plug a keyboard into the USB port for initial setup. My USB monitor did not work when -- you need an HDMI monitor.
* **Plug everything in, turn on the power**
* The first boot will print installation instructions and put you in a terminal. **Follow the on screen instructions** `cd NVIDIA-INSTALLER`, `sudo ./installer.sh` (password is `nvidia`). When it's done, `sudo reboot now`.
* **Setup your wifi** using the GUI.
* **Update** `sudo apt update`, `sudo apt-get upgrade`.
* **Change `nvidia` user's password** for security purposes
* **Create a user for yourself** `sudo adduser brian` Add yourself to the sudoers group `usermod -aG sudo brian` Log out and back in again. 
* **Turn off wifi power saving**, it makes ssh connections slow and unstable. `sudo iw dev wlan0 set power_save off` does it, but it gets reset when the wifi reconnects (eg, on boot). [To make it permanent](https://unix.stackexchange.com/questions/269661/how-to-turn-off-wireless-power-management-permanently), `sudo nano /etc/NetworkManager/conf.d/default-wifi-powersave-on.conf` and change the line to `wifi.powersave = 2`.
* Set up public key auth. Make sure you can ssh to/from laptop. 
* Assign a static ip to the tx2 via the router
* Edit `/etc/hostname` on the tx2 to give it a better name. Takes effect on reboot
* Edit `/etc/hosts` on laptop to give the tx2's IP address a human readable name
* Install jetson jetpack using the [instructions here](https://www.youtube.com/watch?v=D7lkth34rgM)